# LLMOps Assignment 1: PromptOps

A small PromptOps application that loads a lightweight Hugging Face causal language model, generates software-issue prompts, and compares three prompt styles.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The default model is `sshleifer/tiny-gpt2`, configured in `src/model.py`. Model files are downloaded by Hugging Face on the first real inference run. Loading is lazy so tests and prompt development do not require a download.

## Run Tests

```bash
make test
```

## Required Workflow

From the repository root, run:

```bash
make install
make lint
make test
make check
```

The expected workflow is:

```bash
make install
make check
```

Run `make check` before submitting. All tests and Ruff linting checks must pass.

Some source and test functions intentionally contain `# TODO: STUDENT IMPLEMENT`.
The related tests are active and should fail until students complete the TODOs.
The model tests use mocked components, so unit tests do not download or execute
the Hugging Face model.

## Run an Analysis

```bash
python -c 'from src.app import analyze_issue; print(analyze_issue("The application returns HTTP 503 errors under heavy traffic.", "v2"))'
```

The same application can be started with:

```bash
make run
```

Run the examples with `v1`, `v2`, and `v3` to compare the generated responses.

## Prompt Evaluation

All three prompt versions were run on the three issues in `data/examples.json`
with the default model `sshleifer/tiny-gpt2` (greedy decoding,
`max_new_tokens=80`).

Prompt V1:
Observation: The direct one-line instruction ("Explain how to fix this software
issue: ...") produced the word "factors" repeated 80 times for all three issues.
The output contained no diagnosis or fix.

Prompt V2:
Observation: Adding a senior-engineer role and asking for likely causes, checks,
and a safe fix did not change the output. The model again repeated "factors" 80
times for every issue.

Prompt V3:
Observation: Requiring the sections Summary, Likely Causes, Investigation Steps,
and Recommended Fix also produced only repeated "factors". None of the requested
sections appeared.

Conclusion: With `sshleifer/tiny-gpt2`, no prompt version produced a more useful
response than the others: all nine runs gave the same degenerate output. This
model is a very small test checkpoint (about 2.5 MB of weights) that is not
trained to follow instructions, and greedy decoding falls into a repetition loop
whatever the prompt says. In this experiment the model, not the prompt, was the
limiting factor.

Judged on design alone, V3 is the prompt I would expect to work best with a
capable instruction-tuned model, because its required sections make responses
consistent and easy to compare across incidents. V2 would come next, since it
asks for causes and checks, and V1 leaves the most to the model. Confirming this
would require rerunning the same comparison with a larger model.
