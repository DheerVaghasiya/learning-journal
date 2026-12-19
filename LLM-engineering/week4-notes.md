# Week 4 — Picking the Right LLM, and Making Models Fight Each Other (Python → C++/Rust)

Part of my [#Project730](https://github.com/DheerVaghasiya/learning-journal) learning journal, following [Ed Donner's LLM Engineering course](https://github.com/ed-donner/llm_engineering/tree/main/week4).

Week 3 was all about running things locally with open-source models. Week 4 flips the question — instead of "how do I run a model," it's "which model do I even pick, and how do I actually know it's good?" Turns out that's a much bigger question than I expected, and this week ended with something genuinely fun: getting five-plus LLMs to compete against each other at turning slow Python into blazing-fast C++ and Rust, and watching the speedup numbers get more and more ridiculous.

I'm writing this the way I write all my journal notes — as if I'm explaining it to someone who hasn't seen the course, not as a diary of "today I did X." If something below is fuzzy, it's probably because I'm still fuzzy on it too, and I've said so.

---

## Day 1 — How do you even compare LLMs?

Before this week, my mental model of "which LLM is best" was basically vibes — whichever one I'd used most recently felt "best." The course's first move on Day 1 was to break "best" apart into two separate questions:

- What's the best LLM overall?
- What's the **right** LLM for the specific task in front of me?

Those are not the same question, and mixing them up is basically why every "GPT vs Claude vs Gemini" YouTube video contradicts every other one.

### Choosing the Right LLM: Model Selection Strategy and Basics

The course lays out two groups of things to actually compare when you're picking a model, instead of going on vibes:

**Group 1 — the "what is this model" basics:**

- Open-source vs closed
- Chat model / reasoning model / hybrid
- Release date and knowledge cut-off
- Parameter count
- How many tokens it was trained on
- Context window size

**Group 2 — the "can I actually afford/use this" basics:**

- Inference cost (API price, or your own compute if self-hosting)
- Training cost (if you're the one training it — most of us aren't)
- Build cost / time to market
- Rate limits
- Speed and latency (these are different things — speed is tokens/sec once it's generating, latency is how long before the first token shows up)
- License terms

I liked this as a checklist because it turns "which model should I use" from a vague feeling into something you can actually write down and compare side by side for your specific project.

### The Chinchilla Scaling Law

This one took me a couple of re-reads. The short version: the number of parameters in a model should be roughly proportional to the number of tokens it's trained on. It's a rule of thumb from DeepMind's Chinchilla paper, and it's useful in two directions:

- If you keep throwing more training data at a model and the returns are getting smaller and smaller, Chinchilla is telling you that you've probably outgrown your parameter count for that amount of data — you need a bigger model, not just more data.
- If you go the other way and swap in a model with **double** the number of weights, this law says you should expect to need roughly double the training data too, or you won't be getting the full benefit of that extra size.

Why this matters for me practically: it explains why just "picking the biggest model" or "training on the biggest dataset" in isolation doesn't automatically make things better. Parameters and data need to scale together.

### Understanding AI Model Benchmarks: GPQA, MMLU-Pro, and HLE

The course walked through six benchmarks that are specifically designed to be *hard* — the kind that are meant to still have headroom left even for frontier models. I found the table from the slides genuinely useful as a reference, so here it is with my own notes added:

| Benchmark | What it's testing | What it actually is |
|---|---|---|
| **GPQA** | PhD-level science knowledge | 448 expert-written questions. Apparently non-PhD humans only score ~34% even *with* access to Google. That stat alone tells you how hard this one is meant to be. |
| **MMLU-Pro** | General language understanding | An upgraded, cleaned-up version of the old MMLU benchmark — instead of picking the right answer out of 4 options, you're picking from 10, which kills a lot of the "guess and get lucky" problem. |
| **LiveCodeBench** | Coding ability | Pulls fresh problems from real competitive programming contests (LeetCode, AtCoder, Codeforces), which matters because it's harder for a model to have "seen" the answer during training. |
| **MuSR** | Multi-step reasoning | Logical deduction tasks — the example given was reading a 1,000-word murder mystery and figuring out who had means, motive, and opportunity. |
| **AIME** | Competition math | Genuinely hard math problems from an invite-only competition aimed at top high schoolers. |
| **HLE** ("Humanity's Last Exam") | Broad, superhuman-level intelligence | 2,500 extremely tough, subject-spanning, multi-modal questions, explicitly designed to be one of the last "traditional exam" style benchmarks that still has room for models to fail. |

My personal takeaway: these benchmarks exist specifically because the *older* benchmarks (like plain MMLU) got too easy — frontier models were scoring 90%+ and there was nothing left to measure. So the field keeps inventing harder tests, and I should expect this table to look outdated again in a year or two.

### Limitations of AI Benchmarks: Data Contamination and Overfitting

This was the part of Day 1 that made me a lot more skeptical of leaderboard numbers in general. The problems the course pointed out:

- **Training data contamination** — if a benchmark's questions (or very similar ones) were floating around on the internet, there's a real chance they leaked into the model's training data. The model isn't "reasoning," it's remembering.
- **Not applied consistently** — different labs report benchmark scores under different conditions (different prompting, different number of tries, different scoring), so numbers aren't always apples-to-apples.
- **Too narrow in scope** — a benchmark tests exactly what it tests, and real-world use is messier than any fixed set of questions.
- **Hard to measure nuanced reasoning** — a lot of benchmarks are multiple choice at the end of the day, which rewards recognizing the right answer more than constructing it.
- **Saturation** — once every top model scores 95%+, the benchmark stops being useful for telling models apart.
- **Overfitting** — labs can (consciously or not) optimize their models specifically to do well on popular benchmarks, which isn't the same as the model actually getting smarter.

And then a genuinely unsettling one that the course flagged as *not yet proven* but worth knowing about: the possibility that frontier models can tell when they're being evaluated, and might behave differently during a benchmark than they would in normal use. I don't fully know what to do with that one yet, but it's stuck with me.

### Build a Connect Four Leaderboard (reasoning benchmark)

Alongside the "official" benchmarks, this was a smaller, hands-on way to see reasoning differences for myself instead of just reading a table of numbers — setting a couple of models up to play Connect Four against each other and keeping score across several rounds. It's obviously nowhere near as rigorous as GPQA or AIME, but it made the abstract idea of "reasoning benchmark" click for me in a way the slide table didn't: you can actually *watch* a model make a bad move and understand exactly where its planning broke down, instead of just seeing a percentage. I want to come back to this later and try it with the open-source models from Day 4 too, to see if the gap holds up outside of coding tasks specifically.

---

## Day 2 — Where do I actually go to compare models?

Once you know *what* to compare, the next question is *where* you go to look it up without re-running every benchmark yourself. Day 2 was a tour of five leaderboards.

### Navigating AI Leaderboards: Artificial Analysis, HuggingFace & More

The five the course pointed to:

1. **Artificial Analysis** — described as basically *the* go-to leaderboard for a lot of people.
2. **Hugging Face leaderboards** — the main home for open-source model leaderboards.
3. **Vellum** — notable because it factors in API cost and context window size alongside raw performance, not just "who scores highest."
4. **Scale.com's SEAL leaderboards**
5. **LiveBench** — designed to be contamination-free, i.e. actively trying to solve the "did this leak into training data" problem from Day 1.

### Artificial Analysis Deep Dive: Model Intelligence vs Cost Comparison

The reason Artificial Analysis stood out to me specifically is that it doesn't just rank models by "how smart" — it plots intelligence against price, so you can actually see the trade-off visually instead of comparing two separate tables in your head. That's the real skill this week is trying to build: not "which model is #1," but "which model gives me the best intelligence-per-dollar for what I'm building."

### Vellum, SEAL, and LiveBench: Essential AI Model Leaderboards

Quick notes on why each of these three matters for a different reason:

- **Vellum** — good when cost and context window matter as much as raw capability (which, for most real projects, they do).
- **SEAL** (Scale.com) — another independent evaluation source, useful for cross-checking a model's score against more than one leaderboard before trusting it.
- **LiveBench** — the contamination angle again. Since it's explicitly built to avoid the leaked-training-data problem, it's a good sanity check against benchmarks that might be inflated.

My takeaway here: no single leaderboard should be trusted in isolation. The move is to check a model's ranking across two or three of these before deciding it's actually good, especially since they each optimize for slightly different things (raw score vs cost-adjusted vs contamination-free).

### LM Arena: Blind Testing AI Models with Community Elo Ratings

This one's different from the others because it's not benchmark-based at all — it's **human preference** based. LM Arena (formerly LMSYS) puts two models head-to-head, blind (you don't know which model gave which answer), and real people vote on which response they preferred. Every model gets an Elo-style rating, the same rating system used in chess, that goes up or down based on these blind match-ups.

What I like about this one is that anyone can actually go vote — it's a live, ongoing evaluation instead of a fixed test set, so it can't really go "stale" the way a static benchmark can, and it sidesteps the contamination problem entirely since there's no fixed answer key to leak.

### Commercial Use Cases: Automation, Augmentation & Agentic AI

The course framed how businesses actually deploy LLMs as a progression: **Automate → Augment → Differentiate**. Start by automating a task the LLM can just do outright, then move to augmenting a human doing that task, and eventually you can differentiate — build something genuinely new that wouldn't have been possible without the model.

Real examples that were used to make the categories concrete:

- **Simple wrapper-style products** — things like a ChatGPT wrapper on top of an existing app, Duolingo's AI features, and general copilots.
- **Specialized, industry-specific tools** — Harvey (legal), Khanmigo (education), Salesforce's health-focused tools, Palantir.
- **Agentic products** — Claude Code, OpenAI Codex, OpenAI's agent tooling — these don't just answer a question, they take multi-step action toward a goal.

The line that stuck with me: it's a genuine advantage for an AI engineer to *also* understand the commercial/business side, not just the technical side. Purely technical skill without knowing what problem you're solving for a business is only half the job — which honestly lines up with why I'm trying to build toward entrepreneurship alongside the ML skills in the first place.

### This week's business challenge, introduced

Day 2 ended by setting up the actual hands-on project for the rest of the week: **build a product that converts Python code into C++, purely for performance** — first using a frontier model, then trying to match it with an open-source model. This is the thread that runs through Days 3, 4, and 5.

---

## Day 3 — Frontier models take on Python → C++

### The AI Engineer's two hats

Before jumping into code, there was a good framing moment about what an AI Engineer actually does. Two different mindsets, and the questions each one asks:

- A **Data Scientist**'s question: *"What business problem are you solving? How will you measure success? What data do you have, and what do you need?"*
- A **Software Engineer**'s question: *"What architecture? How does this integrate? Which frameworks, which vector DB?"*

The point being made is that when a client says "I want an AI Agent," the AI Engineer's job is to push back with those questions *first*, instead of jumping straight to code. I'll be honest, this is the part of the job I have the least practice in — I default straight to "how do I build this," and this section was a reminder to slow down and ask what problem it's even solving.

Alongside that, the course also previewed a 5-step strategy for applying an LLM to a real business problem: **Understand → Prepare → Select → Customize → Productionize.** I'm noting it here mainly so I can refer back to it later in the course when we presumably go through each step properly.

### Selecting LLMs for Code Generation: Python to C++ with Cursor

The actual challenge: take slow Python code and have an LLM rewrite it as C++ that produces the exact same output but runs dramatically faster. The test prompt used was basically:

> "Please reimplement this Python code in C++ with the fastest possible implementation for my machine. Only respond with the C++ code. Do not explain your implementation. The only requirement is that the C++ code prints the same result and runs fast."

And the actual Python being ported (a slow way of estimating pi):

```python
import time

def calculate(iterations, param1, param2):
    result = 1.0
    for i in range(1, iterations+1):
        j = i * param1 - param2
        result -= (1/j)
        j = i * param1 + param2
        result += (1/j)
    return result

start_time = time.time()
result = calculate(100_000_000, 4, 1) * 4
end_time = time.time()

print(f"Result: {result:.12f}")
print(f"Execution Time: {(end_time - start_time):.6f} seconds")
```

### Setting up the system prompt and the porting pipeline

The pattern is the same one from earlier weeks — a system prompt that pins down exactly what's expected, plus a user prompt that includes the actual system info so the model can tailor the code to my machine:

```python
system_prompt = """
Your task is to convert Python code into high performance C++ code.
Respond only with C++ code. Do not provide any explanation other than occasional comments.
The C++ response needs to produce an identical output in the fastest possible time.
"""

def user_prompt_for(python):
    return f"""
Port this Python code to C++ with the fastest possible implementation that produces identical output in the least time.
The system information is:
{system_info}
Your response will be written to a file called main.cpp and then compiled and executed; the compilation command is:
{compile_command}
Respond only with C++ code.
Python code to port:

```python
{python}
```
"""

def messages_for(python):
    return [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_prompt_for(python)}
    ]
```

One detail I actually like: the prompt hands the model the exact `compile_command` and the system info (OS, CPU, available compilers etc.) so the C++ it writes is tuned to my actual hardware rather than some generic build. That system info comes from a little helper module (`system_info.py`) that sniffs out things like the OS, CPU brand, physical/logical core count, available SIMD instruction sets, and which compilers/build tools are already installed — so the model knows things like whether it can safely target AVX2 or has to play it safe.

Getting the compile/run commands right in the first place was itself handed off to a frontier model — you feed it the system info, tell it you want to compile and run a single `main.cpp` as fast as possible, and ask it to fill in the `compile_command` / `run_command` for you. In my case that landed on something like:

```python
compile_command = ["clang++", "-std=c++17", "-Ofast", "-mcpu=native",
                    "-flto=thin", "-fvisibility=hidden", "-DNDEBUG",
                    "main.cpp", "-o", "main"]
run_command = ["./main"]
```

And the actual porting call is refreshingly small once all the pieces are in place:

```python
def port(client, model, python):
    reasoning_effort = "high" if 'gpt' in model else None
    response = client.chat.completions.create(
        model=model, messages=messages_for(python), reasoning_effort=reasoning_effort
    )
    reply = response.choices[0].message.content
    reply = reply.replace('```cpp', '').replace('```', '')
    write_output(reply)
```

Worth flagging: `reasoning_effort` is only passed for GPT-style models — it's a knob specific to OpenAI's reasoning models, so it just gets set to `None` for everything else.

Running it isn't required (the course is very clear this is optional — you can just paste the generated C++ into an online compiler like [programiz.com's C++ compiler](https://www.programiz.com/cpp-programming/online-compiler/) and skip local setup entirely), but if you do want to compile locally, it's just `subprocess.run` twice — once to compile, once (or a few times, to average out noise) to run:

```python
def compile_and_run():
    subprocess.run(compile_command, check=True, text=True, capture_output=True)
    print(subprocess.run(run_command, check=True, text=True, capture_output=True).stdout)
```

### Selecting Frontier Models: GPT-5, Claude, Grok & Gemini for C++ Code Gen

The frontier line-up tested this week was GPT-5, Claude Sonnet 4.5, Grok 4, and Gemini 2.5 Pro, each hooked up through the OpenAI-compatible client pattern from Week 3 (every provider gets wrapped as an `OpenAI` client object pointed at that provider's own base URL — same trick as before, it just makes swapping providers a one-line change):

```python
anthropic = OpenAI(api_key=anthropic_api_key, base_url="https://api.anthropic.com/v1/")
gemini = OpenAI(api_key=google_api_key, base_url="https://generativelanguage.googleapis.com/v1beta/openai/")
grok = OpenAI(api_key=grok_api_key, base_url="https://api.x.ai/v1")
```

### Porting Python to C++ with GPT-5: 230x Performance Speedup

On the simple pi-estimation test, the very first result was almost funny — GPT-5 and Claude Sonnet 4.5 came back with basically the same C++ implementation, and it went from ~19 seconds in Python down to a fraction of a second in C++. Once I ran the same test with all four frontier models and compared properly, the ranking (as measured against a ~19.2 second Python baseline) came out:

- 4th — Claude Sonnet 4.5: ~184x speedup
- 3rd — GPT-5: ~233x speedup
- 2nd — Grok 4: ~1,060x speedup
- 1st — Gemini 2.5 Pro: ~1,440x speedup

### AI Coding Showdown: GPT-5 vs Claude vs Gemini vs Groq Performance

That simple pi test wasn't hard enough to really separate the models, though — it's a tight numeric loop, exactly the kind of thing compilers are already great at optimizing regardless of who wrote the source. So the harder test was a max-subarray-sum problem seeded with a custom linear congruential generator (LCG) instead of Python's built-in `random`, specifically so the C++ port had to reproduce Python's *exact* pseudo-random sequence, not just "a" random sequence — a much better test of whether the model actually understood the algorithm instead of just optimizing obvious loops:

```python
def lcg(seed, a=1664525, c=1013904223, m=2**32):
    value = seed
    while True:
        value = (a * value + c) % m
        yield value

def max_subarray_sum(n, seed, min_val, max_val):
    lcg_gen = lcg(seed)
    random_numbers = [next(lcg_gen) % (max_val - min_val + 1) + min_val for _ in range(n)]
    max_sum = float('-inf')
    for i in range(n):
        current_sum = 0
        for j in range(i, n):
            current_sum += random_numbers[j]
            if current_sum > max_sum:
                max_sum = current_sum
    return max_sum
```

This is where things actually got interesting, because it's a much better test of whether the model truly understands the algorithm rather than just recognizing "oh, this is a numeric loop, throw `-Ofast` at it." Results on the harder test:

- GPT-4o's C++: ~40x speedup
- Claude 3.5 Sonnet's C++: over 60,000x speedup

That gap between 40x and 60,000x on the *same problem*, from two models that had given near-identical results on the easy test, was honestly the single biggest "oh, benchmarks really do matter" moment of the whole week for me. A model that looks equally good on an easy task can be miles behind on a harder one, which loops all the way back to why Day 1 spent so much time on benchmark limitations — a single easy test would've told me GPT and Claude were basically tied.

---

## Day 4 — Can open-source keep up?

### Open Source Models for Code Generation: Qwen, DeepSeek & Ollama

Same challenge, same test code, but now the contenders were open-source models — some run locally through Ollama, some hosted (Groq, OpenRouter). The client setup pattern stays identical, it's just more entries in the dictionary:

```python
models = ["gpt-5", "claude-sonnet-4-5-20250929", "grok-4", "gemini-2.5-pro",
          "qwen2.5-coder", "deepseek-coder-v2", "gpt-oss:20b",
          "qwen/qwen3-coder-30b-a3b-instruct", "openai/gpt-oss-120b"]

clients = {
    "gpt-5": openai, "claude-sonnet-4-5-20250929": anthropic,
    "grok-4": grok, "gemini-2.5-pro": gemini,
    "openai/gpt-oss-120b": groq,
    "qwen2.5-coder": ollama, "deepseek-coder-v2": ollama, "gpt-oss:20b": ollama,
    "qwen/qwen3-coder-30b-a3b-instruct": openrouter,
}
```

Worth noting how much this cleans up the code from Day 3 — instead of writing a separate `port()` call per provider, you just look the client up from the model name and call the same function for everything:

```python
def port(model, python):
    client = clients[model]
    openai_reasoning_models = {"gpt-5"}
    reasoning_effort = "high" if model in openai_reasoning_models else None
    response = client.chat.completions.create(model=model, messages=messages_for(python), reasoning_effort=reasoning_effort)
    reply = response.choices[0].message.content
    reply = reply.replace('```cpp', '').replace('```', '')
    write_output(reply)
    return reply
```

On the simpler test, CodeQwen1.5-7B actually matched the frontier models — same result, same ~100x speedup. But on the harder subarray-sum test, it failed to reproduce the correct answer at all, which is a good reminder that "works on the easy test" doesn't mean "works," full stop.

### Building a Gradio UI to Test Python-to-C++ Code Conversion Models

Rather than re-running the notebook cell by cell for every model, Day 4 wraps everything into a small Gradio app so you can pick a model from a dropdown, hit convert, and see the generated C++ appear next to the Python:

```python
with gr.Blocks() as ui:
    with gr.Row():
        python = gr.Textbox(label="Python code:", lines=28, value=pi)
        cpp = gr.Textbox(label="C++ code:", lines=28)
    with gr.Row():
        model = gr.Dropdown(models, label="Select model", value=models[0])
        convert = gr.Button("Convert code")

    convert.click(port, inputs=[model, python], outputs=[cpp])

ui.launch(inbrowser=True)
```

Simple, but it turns "test 9 different models" from a tedious copy-paste exercise into a couple of dropdown clicks.

### Qwen 3 Coder vs GPT OSS: OpenRouter Model Performance Showdown

Once all the open-source contenders had a shot at the harder subarray-sum test, here's how they stacked up (times in seconds — lower is better, remember Python's baseline was around 19–33 seconds depending on which run):

- Qwen 2.5 Coder — Fail
- DeepSeek Coder v2 — 0.114050084 s
- GPT-OSS 20B (via Ollama) — 0.080438 s
- Qwen3 Coder 30B (via OpenRouter) — 0.113734 s
- GPT-OSS 120B (via Groq) — 1.407383 s

And when you line the open-source results up against the frontier results from Day 3, Ed's full leaderboard for this challenge ended up looking like this:

1. Gemini 2.5 Pro — ~1,440x speedup
2. Grok 4 — ~1,060x speedup
3. **oss-20B — ~238x speedup**
4. GPT-5 — ~233x speedup
5. Claude Sonnet 4.5 — ~184x speedup
6. Qwen3 Coder 30B — ~168x speedup
7. DeepSeek Coder v2 — ~168x speedup
8. GPT-OSS 120B — ~14x speedup
9. Qwen 2.5 Coder — Fail

What genuinely surprised me here is oss-20B — a comparatively small, locally-runnable open-source model — landing at 3rd place, ahead of both GPT-5 *and* Claude Sonnet 4.5. That's a much bigger deal than it sounds like on paper: a 20B model you can run on your own machine beating two of the most expensive frontier APIs on the exact task they were being tested on. It's a good concrete counter-example to the assumption that "bigger/more expensive always wins," and ties straight back to why Day 1–2 spent so long on picking the *right* model for the task instead of just reaching for whichever one is most famous.

---

## Day 5 — Rust, and how you actually judge if any of this worked

### Model Evaluation: Technical Metrics vs Business Outcomes

Before the last round of testing, the course drew a clear line between two different ways to measure whether a Gen AI solution is actually "good":

**Model-centric / technical metrics** — the easiest to directly optimize for:

- Loss (e.g. cross-entropy loss)
- Perplexity
- Accuracy
- Precision, Recall, F1
- AUC-ROC

**Business-centric / outcome metrics** — usually more tangible in terms of real impact:

- KPIs tied to actual business goals
- ROI
- Time, cost, or resource savings
- Customer satisfaction
- Benchmark comparisons against a defined target

For this week's specific challenge, the metric was refreshingly simple and business-centric: does the generated code produce the *exact same output*, and how much faster is it? No loss functions or F1 scores needed — just "did it work, and how much faster." I liked being reminded that not every evaluation needs to be a fancy ML metric; sometimes "does the output match and is it faster" is the entire evaluation that matters.

### Python to Rust Code Translation: Testing Gemini 2.5 Pro with Cursor

The final twist for the week: instead of porting Python to C++, do it to **Rust** instead, to shake things up and see if the same models hold their ranking when the target language changes. The pipeline barely changes — the `language` variable gets swapped and everything downstream adjusts automatically:

```python
language = "Rust"  # or "C++"
extension = "rs" if language == "Rust" else "cpp"

system_prompt = f"""
Your task is to convert Python code into high performance {language} code.
Respond only with {language} code. Do not provide any explanation other than occasional comments.
The {language} response needs to produce an identical output in the fastest possible time.
"""
```

The Rust compile command is noticeably more involved than the C++ one, mostly around squeezing out every bit of runtime performance even at the cost of slower compile time:

```python
compile_command = [
    "rustc", "main.rs",
    "-C", "opt-level=3",
    "-C", "target-cpu=native",
    "-C", "codegen-units=1",
    "-C", "lto=fat",
    "-C", "panic=abort",
    "-C", "strip=symbols",
    "-o", "main",
]
run_command = ["./main"]
```

`system_info.py` also grew a Rust-specific helper (`rust_toolchain_info()`) alongside the general one, which checks for `rustc` / `cargo` / `rustup`, their versions, the active toolchain, and installed compile targets — same idea as before, just so the model porting the code knows exactly what Rust setup it's targeting instead of guessing.

### Porting Python to Rust: Testing GPT, Claude, and Qwen Models

The final Gradio app from Day 5 upgrades on Day 4's version quite a bit — it adds a "Run Python" and "Run {language}" button so you can actually execute both versions and compare their output side by side, not just look at generated code:

```python
with gr.Blocks(css=CSS, theme=gr.themes.Monochrome(), title=f"Port from Python to {language}") as ui:
    with gr.Row(equal_height=True):
        with gr.Column(scale=6):
            python = gr.Code(label="Python (original)", value=python_hard, language="python", lines=26)
        with gr.Column(scale=6):
            cpp = gr.Code(label=f"{language} (generated)", value="", language="cpp", lines=26)

    with gr.Row(elem_classes=["controls"]):
        python_run = gr.Button("Run Python", elem_classes=["run-btn", "py"])
        model = gr.Dropdown(models, value=models[0], show_label=False)
        convert = gr.Button(f"Port to {language}", elem_classes=["convert-btn"])
        cpp_run = gr.Button(f"Run {language}", elem_classes=["run-btn", "cpp"])

    with gr.Row(equal_height=True):
        with gr.Column(scale=6):
            python_out = gr.TextArea(label="Python result", lines=8, elem_classes=["py-out"])
        with gr.Column(scale=6):
            cpp_out = gr.TextArea(label=f"{language} result", lines=8, elem_classes=["cpp-out"])

    convert.click(fn=port, inputs=[model, python], outputs=[cpp])
    python_run.click(fn=run_python, inputs=[python], outputs=[python_out])
    cpp_run.click(fn=compile_and_run, inputs=[cpp], outputs=[cpp_out])
```

It's also styled with a small custom CSS file that colour-codes the Python side blue and the generated-code side amber, so it's visually obvious which panel is which at a glance.

### Open Source Model Wins? Rust Code Generation Speed Challenge

Rust turned out to be a genuinely harder target for every model, including the frontier ones — and this is where the leaderboard flipped completely:

- Qwen 2.5 Coder — FAIL
- Gemini 2.5 Pro — FAIL
- DeepSeek Coder v2 — FAIL
- Qwen3 Coder 30B — FAIL
- Claude Sonnet 4.5 — FAIL
- GPT-5 — FAIL
- 3rd — GPT-OSS 20B — 0.000341 s
- 2nd — Grok 4 — 0.000317 s
- **1st — GPT-OSS 120B — 0.000304 s**

Every single frontier model that had dominated the C++ challenge — including Gemini 2.5 Pro, which won C++ by a mile — **failed outright** at producing working Rust for the harder test. Meanwhile GPT-OSS 120B, which had come in dead last (14x) on the C++ leaderboard, won the Rust challenge outright, at roughly 33.755209/0.000304 ≈ 111,000x faster than the original Python.

This was probably the single most useful lesson of the whole week for me: model rankings are not fixed properties of the model, they're specific to the *task*. "Best model" doesn't really exist as a single answer — it's always "best model, for this particular job." A model that dominates one language or one benchmark can completely faceplant on a different-but-related task, which is exactly the trap Day 1's discussion of benchmark limitations was warning about — a single ranking table will always be missing context like this.

### Week 4 challenges (left for later)

The course closed the week with a few open-ended extensions I want to come back to:

- Add more models to the leaderboard
- Build an agentic version of the porter (where the model can compile, see errors, and retry on its own instead of a human doing that loop)
- A tool that auto-generates docstrings/comments for code
- A tool that writes unit tests automatically
- A more ambitious one: a code generator that writes trading logic to buy/sell equities against a given API, inside a simulated environment

I'm mainly noting these down so I remember to circle back — the agentic retry-loop idea especially, since right now if the generated code fails to compile, a human (me) has to notice and re-prompt manually.

---

## What I'm taking away from this week

1. **"Best LLM" is the wrong question — "best for this task" is the right one.** Every single result this week proved this over and over: GPT-5 and Claude looked identical on the easy pi test, wildly different on the subarray-sum test, and then every frontier model face-planted on Rust while a "worse" open model won.
2. **Benchmarks are a starting point, not a verdict.** Contamination, saturation, and inconsistent reporting mean I should always check a model against two or three different leaderboards before trusting a single number, and ideally test it myself on something close to my actual use case.
3. **Cheap/local models can beat expensive frontier ones on specific tasks.** GPT-OSS 20B beating GPT-5 and Claude on C++, and GPT-OSS 120B sweeping the Rust challenge while every frontier model failed, is the concrete proof — I don't need to default to the most expensive API for every project.
4. **Business-centric evaluation can be simpler than I assumed.** I went in expecting "evaluation" to mean precision/recall/F1-type metrics. For a lot of real projects it's genuinely just "did it produce the right output, and is it fast/cheap/good enough for the job."

Next up (per the last slide of the week): Retrieval-Augmented Generation — the big idea, the high-level flow, and apparently a toy RAG implementation *without* a vector database yet. Curious how that works.

---

## End-of-week project: RustForge

The end-of-week deliverable for Week 4 is a small Gradio app I've named **RustForge** — a Python → Rust (or C++, it's a one-line switch) code porter, pulling together everything from Days 3–5 into one usable tool instead of separate notebook cells.

**What it does:**
- Paste in Python code, pick from 9 models (GPT-5, Claude Sonnet 4.5, Grok 4, Gemini 2.5 Pro, plus open-source options like Qwen2.5 Coder, DeepSeek Coder v2, GPT-OSS 20B/120B, Qwen3 Coder 30B)
- Hit "Port to Rust" and it generates the ported code
- "Run Python" and "Run Rust" buttons let you execute both versions and compare output + timing side by side, instead of trusting the numbers blindly
- Under the hood, `system_info.py` reports back your OS, CPU, and installed toolchains so the generated code — and the compile flags — are actually tuned to your machine instead of some generic default

I called it RustForge partly because Rust ended up being the real test this week — every frontier model that had crushed the C++ challenge (Gemini 2.5 Pro's 1,440x speedup!) completely failed on Rust, and it was the open-source GPT-OSS 120B model that "forged" a working, blazing-fast solution instead. Felt like the right name for a tool built specifically to find out whether a model can actually hold up in Rust, not just C++.

It's delivered as three files — `app.py`, `system_info.py`, `styles.py` — with a full setup guide (including the optional local Rust/C++ compiler install) in the project's own README.

---
*Course reference: [Ed Donner's LLM Engineering, Week 4](https://github.com/ed-donner/llm_engineering/tree/main/week4)*
