# Aayush Mishra

Computer Science undergrad at Jamia Hamdard, New Delhi (B.Tech '27), focused on Linux systems, defensive security tooling, and security automation. I build monitoring and detection software that catches threats in real time rather than in post-incident logs.

## Systems & Security Engineering

Built an end-to-end File Integrity Monitoring and ransomware containment stack across Linux/WSL2:

- Replaced periodic cron-based integrity scans with continuous Linux `inotify` observation, a 0.5-second quiet window to coalesce atomic editor writes (`vim`, `sed -i`), and persistent SQLite `SHA-256` baselines.
- Engineered multi-signal behavioral escalation (`DECOY`, `SPEED`, `ENTROPY`, `SUSTAINED`, `SLOW_SUSPICION`) paired with opt-in `PROTECT` containment (delayed-promotion clean snapshots, best-effort `/proc` process termination, and `/` / `$HOME` safety guards).
- Verified the stack across 300 backend tests (72 Sentinel + 228 Rewind) and 115 headless Chromium UI checks enforcing WCAG contrast across Dark, Light, and High-Contrast offline themes.

## Projects

**Sentinel** - [Repository](https://github.com/AayushhMishraa/Sentinel) · [Feature Walkthrough](https://github.com/AayushhMishraa/Sentinel#visual-walkthrough--feature-showcase)

Real-time Linux file integrity monitor that catches unauthorized tampering and active ransomware bursts as they happen, without waiting on cron scans. Tracks multi-directory SQLite baselines (`SHA-256`, permissions, ownership, Shannon entropy), computes unified line diffs with secret redaction, buffers events locally during outages, and drives a Flask operations console with Approve/Reject baseline triage and 30-day PDF audit reports.

**Rewind** - [Repository](https://github.com/AayushhMishraa/rewind)

Ransomware circuit breaker built for Linux directories that freezes offending process trees mid-attack and rolls damaged files back from clean snapshots. Combines burst-velocity and entropy heuristics with canary decoys, best-effort `/proc` process isolation (`SIGSTOP`/`SIGKILL`), and safety guards preventing root or home directory rollbacks.

**SignalForge** - [Repository](https://github.com/AayushhMishraa/SignalForge) · [Feature Walkthrough](https://github.com/AayushhMishraa/SignalForge#visual-walkthrough--feature-showcase)

Chrome Manifest V3 anti-phishing extension that intercepts deceptive URLs before the page executes using a 25-rule static heuristic engine, VirusTotal v3 lookups, RDAP domain-age scoring, and tailored AI threat explanations via Groq. Flags Punycode/homoglyph spoofing, Levenshtein typosquatting, and obfuscated URLs directly inside `chrome.webNavigation`.

## Stack

Python, JavaScript, C, SQL, Flask, FastAPI, SQLite, Linux (inotify, procfs), HTML/CSS, Tailwind CSS, Pytest, Playwright, Scikit-learn, NumPy, Pandas, Wireshark, Git

## Contact

[devxaayush@gmail.com](mailto:devxaayush@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aayushmishra-dev)
