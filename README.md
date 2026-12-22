<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Adith Shetty. Distributed systems, developer tools, LLM infrastructure.">
</picture>

I'm an Information Technology undergraduate at Dwarkadas J. Sanghvi College of Engineering, Mumbai (class of 2027), and was a Software Engineering Intern at **Google** in summer 2026. I mostly write C++ and Python. I also compete on Codeforces and chair **DJS CodeStars**, my college's competitive programming club.

[LinkedIn](https://www.linkedin.com/in/adith-shetty-7b286728b/) · [Codeforces](https://codeforces.com/profile/Adith1000) · [CodeChef](https://www.codechef.com/users/adith1000)

## Projects

### [hxast](https://github.com/Adith1000/hxast): a syntax-tree index that keeps up with your commits

<a href="https://github.com/Adith1000/hxast"><img src="assets/hxast.png" width="100%" alt="The hxast web UI showing a Python file's syntax tree next to its source, with one function selected in both"></a>

Indexes a git repository as syntax trees and, on each commit, parses only the files that changed. You can browse it in a web UI, ask a bot that cites `path:line`, or connect Claude Code through its MCP server.

- Covers 7 languages, and follows imports and scoping to link callers to callees
- Picks code for the bot from the syntax trees: on the 30-question test set, every needed fact was included, in about 280 tokens per question
- Runs its indexing jobs on Helios, the engine below

`C++20` `tree-sitter` `ZeroMQ` `MCP` `Docker`

### [Helios](https://github.com/Adith1000/Helios-DAG-Engine): a distributed workflow engine

<a href="https://github.com/Adith1000/Helios-DAG-Engine"><img src="assets/helios.svg" width="100%" alt="The sample Helios workflow: six tasks, with audio generation running alongside the search, image and video steps before a final render"></a>

Runs graphs of dependent tasks across a cluster of workers, highest priority first.

- Finished a 10,000-task graph at 470+ tasks per second on a simulated local cluster
- Detects dead workers by heartbeat and reassigns their tasks within 5 seconds
- Breaks dependency cycles before a run starts, and serves live Prometheus metrics

`C++20` `ZeroMQ` `Prometheus` `Docker`

### [Talos](https://github.com/Adith1000/Talos-Engine): draw a CI/CD pipeline, get a GitHub Actions workflow

<a href="https://github.com/Adith1000/Talos-Engine"><img src="assets/talos.png" width="100%" alt="The Talos canvas with workflow, job, action and test suite nodes wired together, and a panel for editing test cases"></a>

Drag steps onto a canvas and wire them up. Talos compiles the graph to YAML and pushes the workflow to your repository.

- Generates starter tests for Playwright, Cypress, Jest and Vitest
- Encrypts repository secrets before sending them to GitHub, and never writes them to disk

`Python` `FastAPI` `React` `Docker` `GitHub Actions`

### [JobFinder](https://github.com/Adith1000/JobFinder): a multi-agent job-search assistant

Finds openings, ranks them, and drafts a tailored resume and cover letter for the best ones. It never applies or sends anything.

- Checks every generated line against a source profile, and flags what it can't verify
- Cut review cost from $1.62 to $0.42 by merging five reviewer calls into one, after an A/B test showed quality held

`Python` `Claude Agent SDK` `FastAPI` `SQLite` `LaTeX`

### Earlier work

| Project | What it is | Built with |
| :-- | :-- | :-- |
| [Quiz App](https://github.com/Adith1000/Quiz_App) | Turns an uploaded PDF into a quiz | Flask, Tesseract, Supabase, Groq |
| [Interview Bot](https://github.com/Adith1000/Interview-Bot) | Mock interviews and group discussions with AI feedback; a team hackathon project | Flask, Gemini, scikit-learn |
| [Learning exercises](https://github.com/Adith1000/DJS_Arya_Adithfiles) | My first Python, data and web exercises | Jupyter, JavaScript |

## Competitive programming

- **Codeforces Expert**, max rating 1796
- **ICPC 2026**: qualified for the Amritapuri and Chennai regionals, ranked 390 of 4,100+ teams in India's online round
- **CodeUncode 2026**: led the 50-person team behind this Mumbai and Pune league, and set problems for 1,200+ participants
