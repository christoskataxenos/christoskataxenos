# Christos Kataxenos

**Software Development · Systems Engineering · Automation · Applied AI**

I build software to solve practical problems. Most of my projects start with something I find unnecessarily complicated, repetitive, inefficient, or simply missing.

My work spans systems engineering, software development, infrastructure automation, cybersecurity, data processing and applied artificial intelligence. I enjoy working across different layers of technology, from low-level programming and system architecture to desktop applications and modern web platforms.

I have a particular interest in understanding how things work under the hood. That curiosity has led me to experiment with interpreters, hardware emulation, distributed workflows, security analysis, machine learning datasets and developer tooling.

## Development philosophy

- **Practicality** — Build software that addresses a real need.
- **Simplicity** — Keep complexity proportional to the problem.
- **Maintainability** — Write code that another developer can understand, modify and extend.
- **Privacy** — Prefer local processing and user control over data whenever possible.
- **Accessibility** — Make technical tools approachable for a wider audience.
- **Responsible AI** — Use AI to accelerate development while retaining human judgment, verification and accountability.

## Technologies I work with

| Domain | Technologies |
|---|---|
| Languages | Python, Go, C, JavaScript, TypeScript, SQL |
| Frontend | React, Next.js, SvelteKit, Tailwind CSS |
| Backend | FastAPI, Node.js, REST APIs |
| Infrastructure | Linux, Docker, Virtualization, Networking |
| Databases | PostgreSQL, SQLite, MySQL |
| Data & AI | OpenCV, LLM integrations, NLP, Data Processing |
| Engineering | Git, Automated Testing, Debugging, Code Review |

## Beyond the code

I also maintain a technical blog where I document development experiences, engineering decisions, security incidents, failed experiments and lessons learned along the way.

I believe that documenting failures is just as valuable as sharing successful projects.

[Website](https://christoskataxenos.com) · [Technical blog](https://christoskataxenos.com/blog) · [LinkedIn](https://www.linkedin.com/in/christos-kataxenos-4b9588267/) · [Email](mailto:christosk8926@gmail.com)

---

## Featured Projects

### [EAP Online Compiler](https://github.com/christoskataxenos/Eap-online-compiler)

I built a browser interpreter for Greek pseudocode after getting tired of switching between conflicting development setups for pseudocode and C. Today, students can step through a program, inspect variables and draw structure charts, data flow diagrams and UML class diagrams. The tools also work offline after the first visit.

A classmate spotted a difference between the textbook’s `ΕΠΙΛΕΞΕ` syntax and the interpreter. I added support for the textbook form and a regression test that checks which branch runs. The test suite also checks that the parser accepts 66 course examples.

**JavaScript · CodeMirror · SVG · Mermaid.js**  
[Try the compiler](https://christoskataxenos.com/Eap-online-compiler/index.html?theme=light) · [How it started](https://christoskataxenos.com/blog/human-vs-compiler) · [Contribute](https://github.com/christoskataxenos/Eap-online-compiler/blob/HEAD/CONTRIBUTING.md)

### [Daedalus](https://github.com/christoskataxenos/daedalus)

Daedalus brings security findings and technical SEO reports into one dashboard. A Go backend coordinates two tools and embeds the SvelteKit interface so the dashboard can ship as a single executable.

- **[Dikastis](https://github.com/christoskataxenos/dikastis)** collects findings from Checkov, Gitleaks, Semgrep and Trivy for review.
- **[Arachne](https://github.com/christoskataxenos/arachne)** renders JavaScript-heavy pages in headless Chrome and checks them for technical SEO issues.

**Go · SvelteKit · SQLite**

### [Pharos](https://github.com/christoskataxenos/Pharos-News-Feed)

When several feeds carry the same story under slightly different headlines, exact title matching misses the overlap. Pharos compares incoming headlines with recent ones using fuzzy matching. It also scores articles for clickbait, promotional language and missing summaries before they reach the reader.

**Python · FastAPI · SQLAlchemy · RapidFuzz**

## Other Projects

### Automation & developer tools

- **[AetherFlow](https://github.com/christoskataxenos/aetherflow-orchestrator)** — Runs dependent tasks in parallel when possible and streams execution logs to a visual dashboard.
- **[DevToolsInstall](https://github.com/christoskataxenos/DevToolsInstall)** — Installs groups of development tools on Windows using WinGet.
- **[Papatzis Spotter](https://github.com/christoskataxenos/papatzis-spotter)** — Analyzes source code locally and flags repetitive patterns for review.

### Media & data

- **[Video to ML Suite](https://github.com/christoskataxenos/video-to-ml-suite)** — Extracts video frames with OpenCV to build computer vision datasets.
- **[Prompt Engineering](https://christoskataxenos.com/prompt-engineering)** — Turns reporting notes into structured prompts for Greek-language journalism.

### Desktop & command-line apps

- **[RandeBoo](https://github.com/christoskataxenos/Randeboo-Booking-Manager)** — I worked with my teammates in **Team 1** at the Hellenic Open University (ΠΛΗΠΡΟ) to build this Python desktop app for managing appointments.
- **[PULSE](https://github.com/christoskataxenos/habit-tracker-webapp)** — Tracks daily activities and focus sessions on Windows and Linux.
- **[WorkingHourLog](https://github.com/christoskataxenos/WorkingHourLog)** — Logs hours, mileage, pickups and deliveries from the command line.

### Simulators & emulators

- **[Raspberry Pi Emulator](https://github.com/christoskataxenos/rpi-emulator)** — Simulates GPIO circuits with LEDs and sensors for Python and C/C++ experiments.
- **[RAID Simulator](https://github.com/christoskataxenos/raid-in-c)** — Models RAID 1, 1E, 4 and 5 in C.
