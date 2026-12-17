# Safe AI Log Investigator

Privacy-first AI log analysis for incident response: sanitize, aggregate, then analyze with a **local** LLM so no sensitive data leaves the machine.

## Why this project exists

During on-call troubleshooting, the quickest move is to paste
logs into an AI chat, but logs contain emails, IPs and tokens. I wanted a workflow that gets
AI help without leaking data.

That can be risky because logs may contain:

- emails
- IP addresses
- tokens
- internal hostnames
- request IDs
- customer identifiers

This project demonstrates a safer workflow:

```text
Raw Logs
   ↓
Sanitizer
   ↓
Pattern Extractor
   ↓
Token Estimator
   ↓
Local AI Investigator
   ↓
Human Validation
```

## Requirements

- Python 3.10+
- Optional: Ollama for local AI analysis

Install Ollama separately, then run:

```bash
ollama pull mistral
```

## Run the full demo

```bash
python generate_logs.py
python sanitizer.py
python pattern_extractor.py
python token_estimator.py
python ai_investigator.py
```

Or on Linux/macOS/Git Bash:

```bash
bash run_demo.sh
```

## Important

This is a teaching demo with fake logs.

Do not upload real production logs to external AI tools unless your company has approved it.

## link
https://youtu.be/uCfRCH0kdoY