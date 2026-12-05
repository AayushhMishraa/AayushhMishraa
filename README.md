# Aayush Mishra

Computer Science undergrad at Jamia Hamdard, New Delhi (B.Tech '27), focused on Linux systems, defensive security tooling, and security automation. I build monitoring and detection software that catches threats in real time rather than in post-incident logs.

## Systems & Security Engineering

Built an end-to-end File Integrity Monitoring and ransomware containment stack across Linux/WSL2:

- Replaced periodic cron-based integrity scans with continuous Linux `inotify` observation, a 0.5-second quiet window to coalesce atomic editor writes (`vim`, `sed -i`), and persistent SQLite `SHA-256` baselines.
- Engineered multi-signal behavioral escalation (`DECOY`, `SPEED`, `ENTROPY`, `SUSTAINED`, `SLOW_SUSPICION`) paired with opt-in `PROTECT` containment (delayed-promotion clean snapshots, best-effort `/proc` process termination, and `/` / `$HOME` safety guards).
- Verified the stack across 300 backend tests (72 Sentinel + 228 Rewind) and 115 headless Chromium UI checks enforcing WCAG contrast across Dark, Light, and High-Contrast offline themes.

## Projects

**Sentinel** - [Repository](https://github.com/AayushhMishraa/Sentinel) · [Feature Walkthrough](https://github.com/AayushhMishraa/Sentinel#visual-walkthrough--feature-showcase)

Real-time File Integrity Monitoring (FIM) and behavioral defense system extending Rewind across multi-directory Linux paths. Tracks cryptographic baselines (`SHA-256`, permissions, ownership, size, Shannon entropy), generates unified line diffs with sensitive-secret redaction, buffers events locally in SQLite during server outages, and provides a Flask operations console with Approve/Reject baseline workflows and 30-day PDF compliance reports.

**Rewind** - [Repository](https://github.com/AayushhMishraa/rewind)

Endpoint ransomware containment and recovery engine for Linux directories. Detects rapid modification bursts and sudden entropy shifts, deploys canary decoy traps, attempts `/proc` process-tree isolation (`SIGSTOP`/`SIGKILL`), and restores modified or deleted files from verified local snapshots.

**SignalForge** - [Repository](https://github.com/AayushhMishraa/SignalForge)

Chrome Manifest V3 anti-phishing extension combining a 25-rule static heuristic engine (Punycode/homoglyph spoofing, Levenshtein typosquatting, structural abuse patterns) with VirusTotal API v3 checks, RDAP domain-age scoring, and LLaMA-3 risk explanations via Groq before unsafe pages load.

## Stack

Python, JavaScript, C, SQL, Flask, FastAPI, SQLite, Linux (inotify, procfs), HTML/CSS, Tailwind CSS, Pytest, Playwright, Scikit-learn, NumPy, Pandas, Wireshark, Git

## Contact

[devxaayush@gmail.com](mailto:devxaayush@gmail.com) · [GitHub](https://github.com/AayushhMishraa) · [Sentinel](https://github.com/AayushhMishraa/Sentinel)
