# Emergency Dispatcher

A voice assistant that takes emergency calls when it's too noisy to hear properly. It cleans up the sound, asks the next question, and keeps a running list of what's known, so a human can take over.

Built at Big Berlin Hacks in April 2026, where it **won the Pioneer (Fastino Labs) side track**.

https://github.com/user-attachments/assets/f2ee3c60-c74e-4e77-944c-5098a3172fef

> This is a demo. Dispatches and arrival times are simulated, and it must not be used for real emergencies.

## How it works

1. **ai-coustics** removes background noise from the caller's audio.
2. **Gradium** runs the live conversation, while **Deepgram** double-checks what was said.
3. The app tracks the facts that matter: where, what happened, how many people, and whether anyone is trapped, bleeding or not breathing.
4. A screen shows the operator the transcript, a map and the handoff notes.

## What I learned

One large model sounded the most natural, but it struggled to keep facts straight: it lost corrections to an address, or asked the same thing twice. A longer prompt didn't fix that.

So I split the work: one model talks, and a smaller one keeps the facts. That idea became the [grounding playbook](https://github.com/Reaper2403/slm-llm-grounding-playbook).

## What doesn't work yet

- Talking is still smoother with one model than with two.
- Confirming an exact location isn't reliable enough.
- The human takeover button is only for show.

## Run it

You need Python 3.13 and keys for Gradium, ai-coustics, Deepgram and an OpenAI-compatible model.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env    # then add your keys
PYTHONPATH=src uvicorn emergency_dispatcher.server:app --host 127.0.0.1 --port 8001
```

Open `http://127.0.0.1:8001/demo`. To run the tests:

```bash
PYTHONPATH=src pytest -q
```

## Find your way around

- [`src/emergency_dispatcher`](src/emergency_dispatcher): the server, voice loop and fact tracking
- [`frontend`](frontend): the operator's screen
- [`scripts`](scripts): making training data for the small model
- [`tests`](tests)
