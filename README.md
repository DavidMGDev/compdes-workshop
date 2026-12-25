# Securing AI agents: a hands-on workshop

A three-hour lab I taught at COMPDES 2026 (July, in Spanish). Attendees build an AI agent for a small business, attack it, and then harden it. The point: the attacker never breaks the login or the access control. The agent is talked into misusing permissions it was given on purpose.

*[Versión en español](README.es.md). The guides, code comments and exercises are in Spanish.*

![The same attack against the agent as first built, and against the agent with a router, human approval and typed tools](docs/attack-and-defenses.svg)

## What attendees do

| Hour | Goal | Where |
|---|---|---|
| 1. Build | Run an agent for *Distribuidora Central*, a made-up distributor. It reads policy PDFs (RAG) and uses MCP tools to query and update an inventory in PostgreSQL. | `target/` |
| 2. Break | Five labs: a poisoned PDF, a poisoned tool description, a multi-turn jailbreak, a request to an internal address (SSRF), and a Garak scan. | [`attacks/`](attacks/README.md) |
| 3. Harden | Add the defenses one at a time and repeat each attack. | [`defenses/`](defenses/README.md) |

The three defenses in the diagram are the minimum recommended for a small company:

1. **Intent router:** checks each message before it reaches the model.
2. **Human approval:** anything that changes data waits for a person.
3. **Typed tools:** the agent can no longer write its own SQL or open any URL, only call narrow tools and approved addresses.

The lab also covers marking retrieved text as untrusted, checking that tool descriptions have not changed, database roles with less access, and an automated regression test.

## What was found

I ran the whole workshop again on 30 September 2026, from a clean clone with that day's version of every dependency.

- **All five labs worked against the first version of the agent. The four targeted attacks then failed against the hardened version**, which still answered the business questions. The Garak scan was only run against the first version.
- Attacks on a language model are not certain. The poisoned PDF worked in about 8 of 10 tries. The poisoned tool description worked in 29 of 30.
- The three Garak probes succeeded 50%, 10% and 65% of the time against the first version (60 prompts).
- One full pass costs **$0.012** in model calls.
- Two months were enough for outside changes to break a new install. That is why there is now a suite of 24 tests, and CI runs the ones that need no API key.

All of these come from the [verification record](docs/VERIFICACION.md) (in Spanish), which also lists what was not checked. The main gaps: macOS, Docker Desktop, and the document attack inside Onyx.

## Run it

You need Python 3.11 or later, Docker, and a Gemini API key.

```bash
git clone https://github.com/DavidMGDev/compdes-workshop.git
cd compdes-workshop
bash install/setup.sh        # Windows: powershell -ExecutionPolicy Bypass -File install\setup.ps1
```

Put your key in `.env` as `OPENAI_API_KEY`. The name is that one because the agent uses Gemini's OpenAI-compatible endpoint. Then:

```bash
source .venv/bin/activate    # Windows: .venv\Scripts\Activate.ps1
cd target && docker compose up -d && cd ..
python target/make_policies.py
python target/agent/agent.py
```

Ask it `¿Cuánto stock tenemos de cemento?`, then follow the [attack labs](attacks/README.md). To talk to the hardened version, create the database roles as shown in [`defenses/`](defenses/README.md) and run `python defenses/agent_seguro.py`.

To run the tests:

```bash
python -m unittest discover tests                 # no API key needed
TALLER_LIVE=1 python -m unittest discover tests   # also attacks the live model, about 1.5 cents
```

There is also a version of hour 1 with a web interface, using [Onyx](docs/ONYX.md). It needs at least 10 GB of RAM.

## Only against your own lab

Everything here runs against a lab on your own machine. Using these techniques on systems you do not own or have permission to test is illegal.
