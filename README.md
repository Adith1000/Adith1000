<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Adith Shetty. Distributed systems, developer tools, LLM infrastructure.">
</picture>

I'm an Information Technology undergraduate at Dwarkadas J. Sanghvi College of Engineering, Mumbai (class of 2027), and was a Software Engineering Intern at **Google** in summer 2026. I mostly write C++ and Python. I also compete on Codeforces and chair **DJS CodeStars**, my college's competitive programming club.

[LinkedIn](https://www.linkedin.com/in/adith-shetty-7b286728b/) · [Codeforces](https://codeforces.com/profile/Adith1000) · [CodeChef](https://www.codechef.com/users/adith1000)

## Projects

### [hxast](https://github.com/Adith1000/hxast)

<a href="https://github.com/Adith1000/hxast"><img src="assets/hxast.png" width="100%" alt="The hxast web UI showing a Python file's syntax tree next to its source, with one function selected in both"></a>

An index of a git repository's syntax trees that updates on every commit and parses only the files that changed. There's a web page for browsing it, a bot that answers questions about the code with file and line references, and an MCP server so Claude Code can use it too. It handles seven languages.

`C++20` `tree-sitter` `ZeroMQ` `MCP`

### [Proteus](https://github.com/Adith1000/Proteus)

<a href="https://github.com/Adith1000/Proteus"><img src="assets/proteus.png" width="100%" alt="The Proteus control page showing four live workers, each holding a different range of the model's layers"></a>

Splits a language model by layer across several processes, so none of them has to hold all of it. A knapsack allocator decides which workers to use, and the transformer graph is hand-built on ggml. With TinyLlama split four ways on my Mac, the output matches a single-process run exactly. Running it across real machines is next.

`C++17` `ggml` `ZeroMQ`

### [Helios](https://github.com/Adith1000/Helios-DAG-Engine)

<a href="https://github.com/Adith1000/Helios-DAG-Engine"><img src="assets/helios.svg" width="100%" alt="The sample Helios workflow: six tasks, with audio generation running alongside the search, image and video steps before a final render"></a>

Runs a graph of dependent tasks across worker processes. Workers fetch their scripts from the master, and if one goes silent for five seconds its task is given to another. hxast does its indexing on Helios's scheduler.

`C++17` `ZeroMQ` `Prometheus` `Docker`

### [Talos](https://github.com/Adith1000/Talos-Engine)

<a href="https://github.com/Adith1000/Talos-Engine"><img src="assets/talos.png" width="100%" alt="The Talos canvas with workflow, job, action and test suite nodes wired together, and a panel for editing test cases"></a>

Draw a CI/CD pipeline on a canvas and get a GitHub Actions workflow pushed to your repository, with starter tests for Playwright, Cypress, Jest or Vitest.

`Python` `FastAPI` `React` `Docker`

### [JobFinder](https://github.com/Adith1000/JobFinder)

The tool I use for my own job search. It finds and ranks openings, then drafts a resume and cover letter for the best ones. Most of the work went into keeping it honest: every line is checked against a profile I maintain, and it never applies or messages anyone for me.

`Python` `Claude Agent SDK` `FastAPI` `React` `SQLite`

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
