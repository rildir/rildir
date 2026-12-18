Hi, I'm Recep. Frontend developer from Turkey, and lately I build with language models too.

I've been writing Angular and TypeScript at work for more than three years, mostly ERP and reporting screens that people use all day. After work I build my own tools. The AI ones run on a laptop, and I measure them before I say they work.

Angular, TypeScript, JavaScript, Python, FastAPI, SQL, Ollama, Docker, GitHub Actions

### Aurora Asistan

Ask a company's records and its written rules a question in plain words (it works in Turkish, the clip is translated). The answer comes back with the SQL query or the quoted sentence it stands on, so you can check it. Everything runs on your own computer with small local models.

- The model never writes SQL. It picks a plan from a fixed list, and code checks the plan and builds the query.
- 46 of 47 data questions answered right, and 140 of 141 questions sent down the right path. I wrote the question sets myself, and the README lists what it still gets wrong.
- Python, FastAPI, SQLite, Ollama or any OpenAI-compatible server. Over 220 tests, strict mypy, CI, and it starts with one Docker command.

![Aurora Asistan answering a question about sales with the query behind it](https://raw.githubusercontent.com/rildir/aurora-asistan/main/docs/media/aurora-demo.gif?v=4)

[Code and measurements](https://github.com/rildir/aurora-asistan)

### Ecelon Station

A local control room for Claude Code. Each project gets its own team of agents and you can watch them work in a small 3D office. The part I care about most is that it compares the code with the spec document. If the doc says something is done, a different agent has to prove it with real code or a test.

![Ecelon Station](https://raw.githubusercontent.com/rildir/ecelon-station/main/docs/media/hero.gif)

    npx github:rildir/ecelon-station --demo

[Code](https://github.com/rildir/ecelon-station)

### PageEraser

A Chrome extension for removing the parts of a page you don't want, like cookie bars and popups. Click an element and it's gone, and it stays gone next time. It also has a few tools I use at work, like a layout x-ray and a design overlay for pixel checks. Plain JavaScript on Manifest V3, no account, no tracking.

[Chrome Web Store](https://chromewebstore.google.com/detail/maiancbfenacpjnekhdeakfbacoalkid) · [Code](https://github.com/rildir/PageEraser)

### CAPYTAN

A 2D roguelike I'm making with a friend in Godot. You play as a capybara with an orange on her head, in a hotel full of ghosts, drawn like an old 1930s cartoon. It runs in the browser, on phones too, and a Steam demo is next.

[Play it in the browser](https://rildir.github.io/capytan/)

### Say hi

[LinkedIn](https://www.linkedin.com/in/recep-ildir) · [ecelon.dev](https://ecelon.dev)
