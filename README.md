Hi, I'm Recep. I'm a frontend developer in Bursa, Turkey.

At work I write Angular and TypeScript, mostly ERP screens. I've been doing that for a bit over three years. In the evenings I build my own things, and this year most of them ended up with a language model somewhere inside.

Day to day I use Angular, TypeScript and plain JavaScript. For the AI projects it's Python, FastAPI, SQL and Docker.

### Aurora Asistan

You type a question about a company in Turkish, something like "which store sold the most this month", and it answers from the database. Under the answer it shows the SQL it ran. I didn't want a number on the screen that nobody could check. If the question is about a company rule and not a number, you get the sentence from the document it came from.

The model is small and runs on my laptop with Ollama. It doesn't write SQL at all. It only picks from a list I allow and normal code does the rest. I wrote test questions for it and measured. On the main set it got 46 of 47. The ones it gets wrong are in the README too.

![Aurora Asistan answering a question about sales with the query behind it](https://raw.githubusercontent.com/rildir/aurora-asistan/main/docs/media/aurora-demo.gif?v=4)

The clip is translated to English, the real thing speaks Turkish.

[Code and the measurements](https://github.com/rildir/aurora-asistan)

### Ecelon Station

A control room for Claude Code that runs on your own machine. Every project gets a team of agents. When one of them says a task is done, a different agent has to prove it against the spec with real code or a test. You can also watch them work in a small 3D office.

![Ecelon Station](https://raw.githubusercontent.com/rildir/ecelon-station/main/docs/media/hero.gif)

    npx github:rildir/ecelon-station --demo

[Code](https://github.com/rildir/ecelon-station)

### PageEraser

A Chrome extension. You click the part of a page you don't want (cookie bar, popup, whatever) and it's gone, also the next time you visit. I added a few things I need at work as well, like a layout x-ray and an overlay to compare the page with the design. Plain JavaScript, no account, nothing tracked.

[Chrome Web Store](https://chromewebstore.google.com/detail/maiancbfenacpjnekhdeakfbacoalkid) · [Code](https://github.com/rildir/PageEraser)

### CAPYTAN

A 2D roguelike a friend and I are making in Godot. You are a capybara with an orange on her head, in a hotel full of ghosts, and it looks like a 1930s cartoon. You can play it in the browser, on a phone too. Steam demo is next.

[Play it](https://rildir.github.io/capytan/)

### Say hi

ahmetrecepildir@gmail.com · [LinkedIn](https://www.linkedin.com/in/recep-ildir) · [ecelon.dev](https://ecelon.dev)
