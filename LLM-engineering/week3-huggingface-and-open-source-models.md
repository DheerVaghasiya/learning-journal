# Week 3 — Open Source Week: Hugging Face, Colab, Tokenizers & Model Internals

Week 2 was about calling frontier models through APIs — OpenAI, Claude, Gemini — without ever touching the actual weights. **Week 3 is "Open Source Week"**: it flips that. This week is about going *underneath* the API and working with the actual open weight models — downloading them, running them on a GPU, poking at their tokenizers, and eventually looking inside the architecture itself.

**A sidenote worth internalizing early — Training vs. Inference:** Data Science work splits into two very different activities. **Training** is giving a model data so it updates its internal weights and gets better at a task (training a model that's already been trained once is called *fine-tuning*). **Inference** is running an *already-trained* model to produce outputs on new inputs — also called "execution" or "running a model." Every OpenAI/Claude/Gemini API call from Weeks 1–2 was inference. The Hugging Face `pipeline()` API is inference-only too — training/fine-tuning needs the lower-level APIs this week builds toward, which get used properly in Weeks 6–7.

---

## Day 1 — Welcome to Google Colab

### Colab survival guide

Colab gives a remote notebook-style window onto a machine, and code runs "locally" on that machine.

**Benefits:** free access to T4 GPUs, easy to share/collaborate on code, everyone runs identical code (no environment differences).

**Downsides:** since it's free, Google can kick you off the runtime at any point — most often when no code is actively running — and can silently downgrade you from a T4 to CPU-only. When that happens you restart everything from the top. `pip install`s have to be redone every session. There's also some network latency compared to coding locally.

**Survival rules:**
1. Always start with the dropdown next to Connect → "Connect to a hosted runtime: T4."
2. From that same dropdown, "View Resources" to confirm you actually have a GPU and to monitor memory.
3. If things go wrong: Runtime → Disconnect and delete runtime, reconnect, rerun from the top.
4. Always run the pip installs — ignore dependency warnings.
5. `Runtime >> Restart session` restarts the Python kernel but keeps pip packages and disk. `Runtime >> Disconnect and delete session` wipes everything.

### Logging in to Hugging Face from Colab

```python
from huggingface_hub import login
from google.colab import userdata

hf_token = userdata.get('HF_TOKEN')
login(hf_token, add_to_git_credential=True)
```

The token comes from Hugging Face → Settings → Access Tokens → create with **Write** permission (not "fine-grained"), then stored in Colab's key icon panel as a secret named `HF_TOKEN` — never typed directly into a cell.

### GPU power in action — three tiers of image generation, on a T4

**1. SDXL-Turbo — the "fast" turbo pipeline, 4 steps, no guidance:**

```python
from diffusers import AutoPipelineForText2Image
import torch

pipe = AutoPipelineForText2Image.from_pretrained("stabilityai/sdxl-turbo", torch_dtype=torch.float16, variant="fp16")
pipe.to("cuda")
prompt = "A class of students learning AI engineering in a vibrant pop-art style"
image = pipe(prompt=prompt, num_inference_steps=4, guidance_scale=0.0).images[0]
```

**2. Full SDXL base — slower, higher quality, 30 steps, no guidance-scale override needed:**

```python
from diffusers import DiffusionPipeline
import torch

pipe = DiffusionPipeline.from_pretrained("stabilityai/stable-diffusion-xl-base-1.0", torch_dtype=torch.float16, use_safetensors=True, variant="fp16")
pipe.to("cuda")
image = pipe(prompt=prompt, num_inference_steps=30).images[0]
```

**3. SDXL base + refiner ensemble — a two-model relay:** the base model runs the *first* 80% of denoising steps and hands off a "latent" (not yet a final image) to a specialist refiner model that finishes the last 20%:

```python
base = DiffusionPipeline.from_pretrained("stabilityai/stable-diffusion-xl-base-1.0", torch_dtype=torch.float16, variant="fp16", use_safetensors=True)
base.to("cuda")
refiner = DiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-xl-refiner-1.0",
    text_encoder_2=base.text_encoder_2, vae=base.vae,
    torch_dtype=torch.float16, use_safetensors=True, variant="fp16"
)
refiner.to("cuda")

n_steps = 40
high_noise_frac = 0.8  # 80% of steps run on the base model, 20% on the refiner

image = base(prompt=prompt, num_inference_steps=n_steps, denoising_end=high_noise_frac, output_type="latent").images
image = refiner(prompt=prompt, num_inference_steps=n_steps, denoising_start=high_noise_frac, image=image).images[0]
```

Between each of these, the notebook restarts the Python kernel (`IPython.Application.instance().kernel.do_shutdown(True)`) to free GPU memory before loading the next pipeline — a T4's 15GB fills up fast with multiple large diffusion models loaded at once.

### Audio, via pipelines: text-to-speech

```python
from transformers import pipeline
from datasets import load_dataset
import torch
from IPython.display import Audio

synthesiser = pipeline("text-to-speech", "microsoft/speecht5_tts", device='cuda')
embeddings_dataset = load_dataset("matthijs/cmu-arctic-xvectors", split="validation", trust_remote_code=True)
speaker_embedding = torch.tensor(embeddings_dataset[7306]["xvector"]).unsqueeze(0)
speech = synthesiser("Hi to an artificial intelligence engineer, on the way to mastery!", forward_params={"speaker_embeddings": speaker_embedding})

Audio(speech["audio"], rate=speech["sampling_rate"])
```

SpeechT5 needs a **speaker embedding** — a fixed vector describing *whose voice* to synthesize in, pulled from a dataset of pre-computed speaker "x-vectors" — since a single TTS model can imitate many different voices depending on which embedding you feed it.

### Stepping up to an A100: FLUX.1-schnell + real cost tracking

The last section explicitly needs a paid A100 (40GB), not the free T4. It also requires visiting the gated `black-forest-labs/FLUX.1-schnell` model page and accepting the terms before your token can download it.

```python
import torch
from diffusers import FluxPipeline
from datetime import datetime

start = datetime.now()

pipe = FluxPipeline.from_pretrained("black-forest-labs/FLUX.1-schnell", torch_dtype=torch.bfloat16).to("cuda")
generator = torch.Generator(device="cuda").manual_seed(0)
prompt = "A class of data scientists learning AI engineering in a vibrant high-energy pop-art style"

image = pipe(prompt, guidance_scale=0.0, num_inference_steps=4, max_sequence_length=256, generator=generator).images[0]

stop = datetime.now()
```

And a genuinely useful habit — **estimating what that just cost you**, since Colab Pro/paid compute is billed by "compute units":

```python
seconds = (stop - start).total_seconds()
units_per_hour = 5.37          # A100 rate as of Oct 2025, for reference
estimated_units = (units_per_hour / 3600) * seconds
estimated_cost = estimated_units * (9.99 / 100)   # $9.99 buys 100 compute units
print(f"This took {seconds:.1f} seconds and cost an estimated ${estimated_cost:.3f}")
```

The catch flagged explicitly in the notebook: **you pay for the whole time the kernel is active, not just while it's actually computing** — so a paid A100 kernel left idle still burns money, and shutting it down promptly matters.

---

## Day 2 — Welcome to Pipelines

**The two API levels, explained cleanly for the first time this week:** the `transformers` library gives a **high-level API called pipelines** for typical inference tasks (this notebook), and a lower-level API (Days 3–4) where you work with tokenizers and models directly. Pipelines boil down to exactly two steps:

```python
my_pipeline = pipeline("the_task_I_want_to_do")
result = my_pipeline(my_input)
```

If you don't specify a model, Hugging Face silently picks a sensible default for that task. `device="cuda"` targets the T4's GPU (`device="mps"` on a Mac).

### The tour of tasks actually run this session

```python
# Sentiment analysis — default model
my_simple_sentiment_analyzer = pipeline("sentiment-analysis", device="cuda")
my_simple_sentiment_analyzer("I'm super excited to be on the way to LLM mastery!")

# Sentiment analysis — a named, "better" model with finer-grained (1-5 star) output
better_sentiment = pipeline("sentiment-analysis", model="nlptown/bert-base-multilingual-uncased-sentiment", device="cuda")
better_sentiment("I should be more excited to be on the way to LLM mastery!!")

# Named Entity Recognition
ner = pipeline("ner", device="cuda")
ner("AI Engineers are learning about the amazing pipelines from HuggingFace in Google Colab from Ed Donner")

# Question Answering with context
question_answerer = pipeline("question-answering", device="cuda")
question_answerer(question="What are Hugging Face pipelines?",
                   context="Pipelines are a high level API for inference of LLMs with common tasks")

# Summarization
summarizer = pipeline("summarization", device="cuda")
summary = summarizer(text, max_length=50, min_length=25, do_sample=False)

# Translation (English → French, default model)
translator = pipeline("translation_en_to_fr", device="cuda")

# Translation (English → Spanish, a specifically named model)
translator = pipeline("translation_en_to_es", model="Helsinki-NLP/opus-mt-en-es", device="cuda")

# Zero-shot classification — classify into labels the model was never trained on
classifier = pipeline("zero-shot-classification", device="cuda")
classifier("Hugging Face's Transformers library is amazing!", candidate_labels=["technology", "sports", "politics"])

# Text generation
generator = pipeline("text-generation", device="cuda")
generator("If there's one thing I want you to remember about using HuggingFace pipelines, it's")

# Image generation — pipelines work for diffusion models too, not just transformers
image_pipe = pipeline is not used here — AutoPipelineForText2Image / DiffusionPipeline are the diffusers-library equivalent of a pipeline

# Text-to-speech
synthesiser = pipeline("text-to-speech", "microsoft/speecht5_tts", device='cuda')
```

Two things worth flagging: **zero-shot classification** is the standout task here — you supply your own candidate labels at call-time (`["technology", "sports", "politics"]`) rather than being locked into whatever labels the model was fine-tuned on, which makes it useful for arbitrary one-off classification tasks. And named-model translation (`Helsinki-NLP/opus-mt-en-es`) shows the general pattern: a bare task string gets you a default, but passing `model=` lets you pick a specific one when you need a specific language pair or quality tier.

**Where to find every available pipeline task:** the full list for `transformers` pipelines lives at `https://huggingface.co/docs/transformers/main_classes/pipelines`, and the equivalent list for diffusion-model tasks (image/video generation) is at `https://huggingface.co/docs/diffusers/en/api/pipelines/overview`.

---

## Day 3 — Tokenizers

### Introducing the tokenizer, on Llama 3.1

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained('meta-llama/Meta-Llama-3.1-8B', trust_remote_code=True)

text = "I am excited to show Tokenizers in action to my LLM engineers"
tokens = tokenizer.encode(text)

character_count = len(text)
word_count = len(text.split(' '))
token_count = len(tokens)
print(f"There are {character_count} characters, {word_count} words and {token_count} tokens")

tokenizer.decode(tokens)          # back to one string
tokenizer.batch_decode(tokens)    # each token ID decoded individually — shows the actual fragments
tokenizer.get_added_vocab()       # the extra "special" vocabulary added on top of the base
len(tokenizer.vocab)              # total vocabulary size
```

Comparing character/word/token counts side by side is the cleanest way to feel, concretely, that a token is *neither* a character nor a word — it's its own unit, roughly ¾ of a word on average for English, and the only unit the model itself actually experiences.

### The Instruct variant and `apply_chat_template`

```python
tokenizer = AutoTokenizer.from_pretrained('meta-llama/Meta-Llama-3.1-8B-Instruct', trust_remote_code=True)

messages = [
    {"role": "system", "content": "You are a helpful assistant"},
    {"role": "user", "content": "Tell a light-hearted joke for a room of Data Scientists"}
]

prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
print(prompt)
```

### The "Aha" moment

For the first 2.5 weeks of the course, `messages = [{"role": ..., "content": ...}]` looked like it was somehow being fed straight into the model. It isn't — an LLM is a statistical model that takes a sequence of numbers and predicts a probability distribution over the next number. You cannot pass raw Python dictionaries into that. What actually happens, now that tokenizers are in the picture:

1. The `messages` list gets converted into a single sequence of words **with special tags** marking where System/User/Assistant sections begin and end.
2. Those words get broken into fragments — **tokens**.
3. Each token gets replaced with its **Token ID** — and *that* integer sequence is the actual input to the model.

> The input to an LLM is a sequence of Token IDs. The output is a probability distribution over the next Token ID.

That's the whole trick — everything from Week 1 onward that looked like "sending a conversation" was always this pipeline running invisibly behind an API.

### Comparing four tokenizers

```python
PHI4 = "microsoft/Phi-4-mini-instruct"
DEEPSEEK = "deepseek-ai/DeepSeek-V3.1"
QWEN_CODER = "Qwen/Qwen2.5-Coder-7B-Instruct"

phi4_tokenizer = AutoTokenizer.from_pretrained(PHI4)
deepseek_tokenizer = AutoTokenizer.from_pretrained(DEEPSEEK)
qwen_tokenizer = AutoTokenizer.from_pretrained(QWEN_CODER)

text = "I am curiously excited to show Hugging Face Tokenizers in action to my LLM engineers"
print(tokenizer.encode(text))          # Llama
print(phi4_tokenizer.encode(text))     # Phi-4
print(deepseek_tokenizer.encode(text)) # DeepSeek

# and the chat template differs per family too:
print(tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True))     # Llama
print(phi4_tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)) # Phi
print(deepseek_tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)) # DeepSeek
```

The point being made by running all three `apply_chat_template` calls side by side: the special-token structure genuinely is different per model family — Llama, Phi, and DeepSeek don't just use different words, they wrap the same conversation in visibly different tag structures, which is exactly why hand-writing a prompt format for one model and sending it to another silently degrades quality.

### Watching a code-aware tokenizer work, token by token

```python
qwen_tokenizer = AutoTokenizer.from_pretrained(QWEN_CODER)
code = """
def hello_world(person):
  print("Hello", person)
"""
tokens = qwen_tokenizer.encode(code)
for token in tokens:
    print(f"{token}={qwen_tokenizer.decode(token)}")
```

Printing each token ID next to its decoded fragment, one per line, is the single clearest way to *see* subword tokenization happening — you watch `def`, whitespace/indentation, `hello_world`, `(`, `person`, `)`, `:` each land as their own token (or not), which is exactly why a coding-specialized tokenizer like Qwen Coder's needs measurably fewer tokens for the same snippet than a general-purpose one.

---

## Day 4 — Models: the Low-Level API and What's Inside a Transformer

### The five models compared this session

```python
LLAMA = "meta-llama/Llama-3.2-1B-Instruct"
PHI = "microsoft/Phi-4-mini-instruct"
GEMMA = "google/gemma-3-270m-it"
QWEN = "Qwen/Qwen3-4B-Instruct-2507"
DEEPSEEK = "deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B"
```

Worth noting: this line-up deliberately favors *small* variants (Llama 3.2 **1B**, Gemma **270M**, DeepSeek's distilled **1.5B**) rather than the 8B+ models from earlier days — small enough that several of them can be loaded, run, and torn down one after another in a single free T4 session without running out of memory.

### Quantization config, defined once and reused

```python
quant_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_use_double_quant=True,
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_quant_type="nf4"
)
```

### Tokenizing, loading, and generating — the manual way, once, before wrapping it in a function

```python
messages = [{"role": "user", "content": "Tell a joke for a room of Data Scientists"}]

tokenizer = AutoTokenizer.from_pretrained(LLAMA)
tokenizer.pad_token = tokenizer.eos_token
inputs = tokenizer.apply_chat_template(messages, return_tensors="pt").to("cuda")

model = AutoModelForCausalLM.from_pretrained(LLAMA, device_map="auto", quantization_config=quant_config)

memory = model.get_memory_footprint() / 1e6
print(f"Memory footprint: {memory:,.1f} MB")
```

`tokenizer.pad_token = tokenizer.eos_token` is a small but necessary fix — many base tokenizers don't define a padding token at all, and generation code expects one to exist, so it's set equal to the end-of-sequence token as a safe default. `get_memory_footprint()` is a direct, concrete way to *see* the quantization payoff — printing this before/after adding `quantization_config` shows the actual megabyte drop, not just the theoretical one.

### Looking inside: `print(model)`

Running `model` on its own in a cell prints the full PyTorch module tree. What to look for, per the notebook's own guide:

- **Embedding** — turns tokens into 4,096-dimensional vectors (more on this in Week 5).
- **Decoder layers** — Llama 3.2 1B has **16** of these (compare to **32** for the larger Llama 3.1 8B from Day 3) — each one containing three sub-layer types: **(a) self-attention**, **(b) MLP (multi-layer perceptron)**, and **(c) batch/RMS-norm layers**.
- **LM Head** — the final layer producing the output.
- The printout also directly confirms the model has been **quantized to 4 bits**.

The notebook is explicit that going deeper than this printout isn't required — "the job of an AI engineer is to select, optimize, fine-tune and apply LLMs rather than to code a transformer in PyTorch" — but points to the actual open-source implementation for anyone curious: the [Hugging Face `transformers` repo](https://github.com/huggingface/transformers), specifically [`modeling_llama4.py`](https://github.com/huggingface/transformers/blob/main/src/transformers/models/llama4/modeling_llama4.py).

### First generation attempt — and why it looks wrong

```python
outputs = model.generate(inputs, max_new_tokens=80)
outputs[0]              # a tensor of token IDs — not readable on its own
tokenizer.decode(outputs[0])   # decode it back to text — now it makes sense
```

This deliberately shows the raw tensor first ("well that doesn't make much sense!") before decoding it, to reinforce Day 3's "Aha moment": the model's actual output is token IDs, full stop — text is only ever a decoding step layered on top.

### Cleaning up GPU memory between models

```python
del model, inputs, tokenizer, outputs
gc.collect()
torch.cuda.empty_cache()
```

Necessary because each of the five models gets loaded in turn in the same session — without explicitly deleting the previous model and clearing the CUDA cache, a free T4's 15GB fills up fast. (Note from the course: the "Show Resources" GPU-memory display might not visibly drop right away even after this runs, but the memory does become available for the next model.)

### Wrapping it all into one reusable function — streaming + generation prompts

```python
def generate(model, messages, quant=True, max_new_tokens=80):
    tokenizer = AutoTokenizer.from_pretrained(model)
    tokenizer.pad_token = tokenizer.eos_token
    input_ids = tokenizer.apply_chat_template(messages, return_tensors="pt", add_generation_prompt=True).to("cuda")
    attention_mask = torch.ones_like(input_ids, dtype=torch.long, device="cuda")
    streamer = TextStreamer(tokenizer)
    if quant:
        model = AutoModelForCausalLM.from_pretrained(model, quantization_config=quant_config).to("cuda")
    else:
        model = AutoModelForCausalLM.from_pretrained(model).to("cuda")
    outputs = model.generate(input_ids=input_ids, attention_mask=attention_mask, max_new_tokens=max_new_tokens, streamer=streamer)

generate(PHI, messages)
generate(GEMMA, messages, quant=False)                          # Gemma 270M is small enough to skip quantization
generate(QWEN, messages)
generate(DEEPSEEK, messages, quant=False, max_new_tokens=500)   # a reasoning model — needs far more tokens to "think" before answering
```

Two additions matter here versus the earlier manual version: **`add_generation_prompt=True`** on the chat template — without it, the model may just predict how the *user's* message continues rather than actually generating an assistant reply to it. And **`TextStreamer(tokenizer)`** — swapping `outputs = model.generate(inputs, max_new_tokens=80)` for `streamer = TextStreamer(tokenizer)` plus `model.generate(..., streamer=streamer)` is the entire code change needed to make tokens print live as they're generated, instead of waiting for the full response and decoding it all at once. DeepSeek's much larger `max_new_tokens=500` reflects that it's a *reasoning* model — it spends many tokens working through its reasoning before producing a final answer, so a short token budget would cut it off mid-thought.

---

## Day 5 — Meeting Minutes Product: Combining Frontier + Open Source

**The goal, stated plainly:** take an audio recording of a meeting and generate the minutes, including action items. You can use the provided Denver City Council extract or record your own audio.

### Setup: Drive, tokens, and the audio file

```python
!pip install -q --upgrade bitsandbytes accelerate transformers==4.57.6

import os, requests
from IPython.display import Markdown, display, update_display
from openai import OpenAI
from google.colab import drive
from huggingface_hub import login
from google.colab import userdata
from transformers import AutoTokenizer, AutoModelForCausalLM, TextStreamer, BitsAndBytesConfig
import torch

LLAMA = "meta-llama/Llama-3.2-3B-Instruct"

# Connect this Colab to Google Drive so the audio file can be read from there
drive.mount("/content/drive")
audio_filename = "/content/drive/MyDrive/llms/denver_extract.mp3"

hf_token = userdata.get('HF_TOKEN')
login(hf_token, add_to_git_credential=True)

audio_file = open(audio_filename, "rb")
```

### Step 1: Transcribe audio — two options, run and compared side by side

**Option 1 — open source, via a Hugging Face pipeline (Whisper, run locally on the T4):**

```python
from transformers import pipeline

pipe = pipeline(
    "automatic-speech-recognition",
    model="openai/whisper-medium.en",
    dtype=torch.float16,
    device='cuda',
    return_timestamps=True
)

result = pipe(audio_filename)
transcription = result["text"]
open_source_transcription = transcription
```

**Option 2 — frontier, via the OpenAI API:**

```python
AUDIO_MODEL = "gpt-4o-mini-transcribe"

openai_api_key = userdata.get('OPENAI_API_KEY')
openai = OpenAI(api_key=openai_api_key)
transcription = openai.audio.transcriptions.create(model=AUDIO_MODEL, file=audio_file, response_format="text")
```

```python
display(Markdown(open_source_transcription))
print("\n\n")
display(Markdown(transcription))
```

Running both back to back and displaying them one after the other is a deliberate quality comparison — an open-source Whisper checkpoint running for free on your own T4, side by side against OpenAI's paid transcription model, so you can judge for yourself whether the open-source option is "good enough" for this task before committing to a pipeline design.

### Step 2: Analyze & Report — the open source model writes the minutes

```python
system_message = """
You produce minutes of meetings from transcripts, with summary, key discussion points,
takeaways and action items with owners, in markdown format without code blocks.
"""

user_prompt = f"""
Below is an extract transcript of a Denver council meeting.
Please write minutes in markdown without code blocks, including:
- a summary with attendees, location and date
- discussion points
- takeaways
- action items with owners

Transcription:
{transcription}
"""

messages = [
    {"role": "system", "content": system_message},
    {"role": "user", "content": user_prompt}
]

quant_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_use_double_quant=True,
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_quant_type="nf4"
)

tokenizer = AutoTokenizer.from_pretrained(LLAMA)
tokenizer.pad_token = tokenizer.eos_token
inputs = tokenizer.apply_chat_template(messages, return_tensors="pt").to("cuda")
streamer = TextStreamer(tokenizer)
model = AutoModelForCausalLM.from_pretrained(LLAMA, device_map="auto", quantization_config=quant_config)
outputs = model.generate(inputs, max_new_tokens=2000, streamer=streamer)

response = tokenizer.decode(outputs[0])
display(Markdown(response))
```

This is the whole "combine frontier and open source" pitch made concrete: the transcription (Step 1) can come from either a frontier API or an open source model running locally, and the structuring/writing step (Step 2) runs entirely on the open-source **Llama 3.2 3B**, quantized to 4-bit, streaming its answer back live via `TextStreamer` — a complete, non-trivial product built without a single paid LLM call required for the actual minutes-writing.

**A student extension worth knowing about:** Emad S.'s variation swaps `TextStreamer` for `TextIteratorStreamer`, which streams into a **Gradio UI** instead of the notebook cell, using a background thread so the UI stays responsive while generation runs — the natural next step if you want this packaged as an actual app rather than a notebook demo. That's exactly the pattern the Week 3 wrap-up challenge (below) leans on.

---

## Week 3 Summary

| Day | Focus | Key skill unlocked |
|---|---|---|
| 1 | Google Colab + GPU tiers | Colab survival guide; HF login via secrets; SDXL-Turbo/base/refiner + FLUX on T4 and A100; real-time cost tracking |
| 2 | Pipelines (high-level API) | 2-line inference across sentiment, NER, Q&A, summarization, translation, zero-shot classification, generation, TTS |
| 3 | Tokenizers (low-level API, part 1) | encode/decode/batch_decode/vocab; chat templates; the "Aha moment"; compare 4 tokenizer families |
| 4 | Models + internals (low-level API, part 2) | Manual + wrapped generate(); quantization + memory footprint; print(model) architecture; TextStreamer |
| 5 | Combining Frontier + Open Source | Whisper (open source) vs. OpenAI transcription; Llama 3.2 3B writes streamed minutes in Markdown |

**Course reference:** [ed-donner/llm_engineering — week3](https://github.com/ed-donner/llm_engineering/tree/main/week3)

---

## Week 3 Challenge — SynthLlama (Synthetic Business Data Generator)

*(See `synthllama/synthllama.py` in the Projects folder for the full, runnable version — full code also included below. 100% free to run: no paid APIs, no billing, open-source models only.)*

**The brief, from the wrap-up slide:**
- Write models that can generate datasets.
- Use a variety of models and prompts for diverse outputs.
- Create a Gradio UI for your product.
- Applies to almost any business area — usable in a day job or a home project.

**How this solution answers each requirement:**

- **"Write models that can generate datasets"** → a `generate_dataset()` function that prompts an LLM to produce a CSV matching a chosen business schema.
- **"Use a variety of models"** → the UI lets you pick between three **open-source models** — Llama 3.2 3B Instruct, Phi-4-mini-instruct, and Qwen2.5 3B Instruct — all run locally via `transformers`, quantized the same way as Day 4/5. No frontier/paid API involved anywhere — Phi-4 and Qwen are fully ungated too, so it's possible to run the whole thing without even a Hugging Face sign-up step.
- **"...and prompts for diverse outputs"** → a **style knob** (Formal / Casual / Edge-case-heavy) rewrites the prompt per generation, and sampling (`temperature=0.9, do_sample=True`) is used rather than greedy decoding, so repeated generations for the same business type don't collapse into near-identical rows.
- **"Create a Gradio UI"** → a full `gr.Blocks()` app with business-type dropdown, model selection, row-count slider, style selector, live CSV preview as a dataframe, and a downloadable `.csv` file.

Full code for the project — `synthllama/synthllama.py`:

```python
"""
SynthLlama — Week 3 Challenge: Synthetic Business Data Generator
------------------------------------------------------------------
100% free to run — no paid APIs, no API keys required for money.
Every model here is an open-source model pulled from Hugging Face and
run locally (or on a free Colab T4 GPU), quantized to 4-bit so it fits
comfortably in 15GB of GPU memory.

Setup:
    pip install -r requirements.txt
    python synthllama.py
"""

import io
import gradio as gr
import pandas as pd
import torch

BUSINESS_SCHEMAS = {
    "Retail store transactions": "transaction_id, date, product_name, category, quantity, unit_price, total, payment_method, store_location",
    "SaaS customer accounts": "customer_id, company_name, plan_tier, signup_date, monthly_revenue, seats, churn_risk_score, industry",
    "Restaurant orders": "order_id, date, table_number, item_name, quantity, price, order_type, server_name",
    "Healthcare appointments": "appointment_id, patient_id_anon, date, department, doctor_name, appointment_type, duration_minutes, status",
    "HR employee records": "employee_id, department, job_title, hire_date, salary_band, location, manager_name, performance_rating",
    "E-commerce reviews": "review_id, product_name, rating_1_to_5, review_text, verified_purchase, review_date, helpful_votes",
}

STYLE_PROMPTS = {
    "Formal / clean": "Keep the data clean, professional, and realistic — the kind you'd see in a well-maintained enterprise database.",
    "Casual / messy": "Introduce some realistic messiness: occasional typos in free-text fields, inconsistent casing, a few missing/blank optional values.",
    "Edge-case heavy": "Deliberately include edge cases: unusually large or small values, boundary dates, duplicate-looking rows, and unusual but plausible entries.",
}

# Open-source models only — every one free to download and run.
# "gated" (Llama) just needs a free HF account that's accepted the model's
# terms of use — no payment involved anywhere.
OPEN_SOURCE_MODELS = {
    "Llama 3.2 3B Instruct (Meta, gated — free to request access)": "meta-llama/Llama-3.2-3B-Instruct",
    "Phi-4-mini-instruct (Microsoft, ungated)": "microsoft/Phi-4-mini-instruct",
    "Qwen2.5 3B Instruct (Alibaba, ungated)": "Qwen/Qwen2.5-3B-Instruct",
}

_MODEL_CACHE = {}

def _load_model(model_id: str):
    from transformers import AutoTokenizer, AutoModelForCausalLM, BitsAndBytesConfig

    if model_id in _MODEL_CACHE:
        return _MODEL_CACHE[model_id]

    tokenizer = AutoTokenizer.from_pretrained(model_id)
    tokenizer.pad_token = tokenizer.eos_token

    if torch.cuda.is_available():
        # Same 4-bit recipe as Week 3 Day 4/5: nf4 + double quant + bfloat16 compute
        quant_config = BitsAndBytesConfig(
            load_in_4bit=True,
            bnb_4bit_use_double_quant=True,
            bnb_4bit_compute_dtype=torch.bfloat16,
            bnb_4bit_quant_type="nf4",
        )
        model = AutoModelForCausalLM.from_pretrained(model_id, device_map="auto", quantization_config=quant_config)
    else:
        # No GPU — bitsandbytes 4-bit needs CUDA, so fall back to full precision on CPU.
        # Slower, but still completely free.
        model = AutoModelForCausalLM.from_pretrained(model_id)

    _MODEL_CACHE[model_id] = (tokenizer, model)
    return tokenizer, model


def generate_with_model(model_id: str, prompt: str, max_new_tokens: int = 1500) -> str:
    tokenizer, model = _load_model(model_id)
    device = model.device

    messages = [{"role": "user", "content": prompt}]
    input_ids = tokenizer.apply_chat_template(messages, return_tensors="pt", add_generation_prompt=True).to(device)
    attention_mask = torch.ones_like(input_ids, dtype=torch.long, device=device)

    outputs = model.generate(
        input_ids=input_ids,
        attention_mask=attention_mask,
        max_new_tokens=max_new_tokens,
        temperature=0.9,
        do_sample=True,
        pad_token_id=tokenizer.pad_token_id,
    )
    generated = outputs[0][input_ids.shape[-1]:]
    return tokenizer.decode(generated, skip_special_tokens=True)


def build_prompt(business_type: str, num_rows: int, style: str, extra_instructions: str) -> str:
    schema = BUSINESS_SCHEMAS[business_type]
    style_note = STYLE_PROMPTS[style]
    extra = f"\nAdditional instructions: {extra_instructions.strip()}" if extra_instructions.strip() else ""
    return (
        f"You are a synthetic dataset generator. Produce exactly {num_rows} rows of realistic "
        f"synthetic data for: {business_type}.\n"
        f"Use exactly these columns, in this order: {schema}.\n"
        f"{style_note}{extra}\n"
        f"Output ONLY a valid CSV — a header row followed by {num_rows} data rows. "
        f"No markdown code fences, no commentary, no explanation, just the raw CSV text."
    )


def clean_csv_text(raw_text: str) -> str:
    text = raw_text.strip()
    if text.startswith("```"):
        lines = [l for l in text.split("\n") if not l.strip().startswith("```")]
        text = "\n".join(lines)
    return text.strip()


def generate_dataset(business_type, model_label, num_rows, style, extra_instructions):
    num_rows = int(num_rows)
    model_id = OPEN_SOURCE_MODELS[model_label]
    prompt = build_prompt(business_type, num_rows, style, extra_instructions)

    raw = generate_with_model(model_id, prompt)
    csv_text = clean_csv_text(raw)

    try:
        df = pd.read_csv(io.StringIO(csv_text))
    except Exception as e:
        return pd.DataFrame({"error": [f"Could not parse CSV: {e}"], "raw_output": [csv_text[:2000]]}), None

    out_path = "synthetic_dataset.csv"
    df.to_csv(out_path, index=False)
    return df, out_path


with gr.Blocks(title="SynthLlama — Free Synthetic Data Generator") as demo:
    gr.Markdown("# 🦙 SynthLlama")
    gr.Markdown(
        "**Free, open-source synthetic business data generator** — Week 3 challenge project.\n\n"
        "No paid APIs, no API keys that cost money. Every model here runs from Hugging Face, for free."
    )

    with gr.Row():
        business_type = gr.Dropdown(choices=list(BUSINESS_SCHEMAS.keys()), value="Retail store transactions", label="Business type")
        num_rows = gr.Slider(minimum=5, maximum=100, value=20, step=5, label="Number of rows")

    model_label = gr.Dropdown(choices=list(OPEN_SOURCE_MODELS.keys()), value=list(OPEN_SOURCE_MODELS.keys())[0], label="Model (open source, free)")
    style = gr.Radio(choices=list(STYLE_PROMPTS.keys()), value="Formal / clean", label="Data style")
    extra_instructions = gr.Textbox(label="Extra instructions (optional)", placeholder="e.g. bias towards weekend transactions, include some refunds...")

    generate_btn = gr.Button("Generate dataset", variant="primary")
    output_table = gr.Dataframe(label="Preview")
    output_file = gr.File(label="Download CSV")

    generate_btn.click(
        fn=generate_dataset,
        inputs=[business_type, model_label, num_rows, style, extra_instructions],
        outputs=[output_table, output_file],
    )

if __name__ == "__main__":
    demo.launch()
```

**Notes on running it:**

- Needs a GPU for best speed (a free Colab T4 is plenty for all three models, 4-bit quantized) but automatically falls back to CPU if none is available — either way, **zero cost**.
- For Llama specifically: a free Hugging Face account that's accepted the model's terms on its page (Day 1/3/4's login pattern). Phi-4-mini and Qwen2.5 need no sign-up at all.
- `_MODEL_CACHE` keeps a loaded model resident in memory across repeated generations in the same session, instead of reloading (and re-quantizing) it from scratch every click.
- The style knob and sampling (`temperature=0.9, do_sample=True`) together are what stop back-to-back generations from producing near-duplicate rows — greedy decoding (the default in most of Week 3's earlier examples) would produce the *same* dataset every time for a fixed prompt.
