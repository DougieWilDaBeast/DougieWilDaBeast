## Hi, I'm Will 👋

I'm an electronic engineer who builds AI that runs on real hardware. My background is NPU and edge inference: I built a demo platform that ran AI workloads side by side on the NPU, CPU and GPU across up to 14 devices at once (laptops, desktops and tablets, plus several phones connected at the same time). I've triaged around 150 third-party AI apps for NPU support and got other projects running on the NPU as well.

I'm the founder of [**WillToForge**](https://github.com/WillToForge) ([willtoforge.com](https://willtoforge.com)), my label for small, private apps: no accounts, no ads, no tracking. Most of what I make uses AI as a part, not a gimmick: deterministic code first, models called only where they earn their place, every answer checked before it's used, and the numbers (cost, tokens, what passed) measured rather than guessed.

📍 Based in Ireland, in **Melbourne, Australia from 2027**.

### Shipped apps

- [**Eisenhower Matrix**](https://willtoforge.com/eisenhower-matrix/): an offline-first to-do app on the urgent / important grid, in 11 languages. Free on [Google Play](https://play.google.com/store/apps/details?id=com.willjkdouglas.eisenhower_matrix) and the [App Store](https://apps.apple.com/app/id6839258150).
- [**Burnpage**](https://willtoforge.com/burnpage/): a private writing app. Type it, say it or write it by hand, then keep the page or watch it burn away for good. On the [App Store](https://apps.apple.com/app/id6846055578). [How it's built](https://github.com/DougieWilDaBeast/burn-notes-public).

### What I'm building

Most of my code lives in private repositories. Each project below has a public page with pictures, how it works and how it's built.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/DougieWilDaBeast/skill-engine-public"><img src="https://raw.githubusercontent.com/DougieWilDaBeast/skill-engine-public/main/images/core-loop.jpg" alt="Four Skill Engine phone screens: today's next step, a spoken report turned into logged practice, a skill's sheet, and a mission debrief"></a>
<h4><a href="https://github.com/DougieWilDaBeast/skill-engine-public">Skill Engine</a></h4>
A real-life RPG where you are the character: a graph of real skills, AI-written missions that train them, and an AI examiner that judges the evidence before a skill counts. In a closed test.<br>
<sub>TypeScript · Fastify · React PWA · Claude and open-weight models behind one provider interface · SQLite</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/WillToForge/brick-launcher-public"><img src="https://raw.githubusercontent.com/WillToForge/brick-launcher-public/main/images/four-screens.png" alt="Four Brick screens: the sleep screen, the digest card, the digest as one line per person, and a spoken answer from Ask"></a>
<h4><a href="https://github.com/WillToForge/brick-launcher-public">Brick</a></h4>
An Android home screen that makes a smartphone calm: seven keys, a digest that folds every notification into one line per person, and an AI layer that waits until you ask. In daily use.<br>
<sub>Plain Java, ~120 KB APK · emergency rules tested on 73 labelled cases · simulated users on emulators</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/WillToForge/chronicle-public"><img src="https://raw.githubusercontent.com/WillToForge/chronicle-public/main/images/world-dashboard.png" alt="The CHRONICLE dashboard: a procedural world map with named individuals and a feed of world history"></a>
<h4><a href="https://github.com/WillToForge/chronicle-public">CHRONICLE</a></h4>
A persistent medieval world of mortal AI lives. Ordinary behaviour is deterministic and replayable from a seed; an AI mind is called only at moments that matter, and a Custodian AI changes the laws of nature through a validated rule language.<br>
<sub>Python · FastAPI · Claude API with offline fallbacks · SQLite telemetry · pytest</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/DougieWilDaBeast/earth-kings-public"><img src="https://raw.githubusercontent.com/DougieWilDaBeast/earth-kings-public/main/images/fight.gif" alt="A company of three fights a pack of wolves on a wooded rise, at an isometric angle"></a>
<h4><a href="https://github.com/DougieWilDaBeast/earth-kings-public">Earth Kings</a></h4>
A tactical RPG in a hostile world where characters die for good, made by two of us. The first twenty floors of the Tower play end to end. <a href="https://willjkdouglas.itch.io/earth-kings">Play it free in your browser</a>.<br>
<sub>Godot 4 · GDScript · headless test suites</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/WillToForge/history-manga-public"><img src="https://raw.githubusercontent.com/WillToForge/history-manga-public/main/images/covers.jpg" alt="Six chapter covers from the History Manga series"></a>
<h4><a href="https://github.com/WillToForge/history-manga-public">History Manga</a></h4>
Real history and Irish legend as five-minute scroll-down comics. Stories come from named primary sources, and every chapter ends with a "What's real" page. Nine series, fifteen chapters out.<br>
<sub>Code-drawn SVG storyboards · Playwright · image-model colour editions · static web reader</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/WillToForge/plate-public"><img src="https://raw.githubusercontent.com/WillToForge/plate-public/main/images/plate-three-screens.png" alt="Three Plate phone screens with made-up foods: the ingredient sheet, the food history, and a product lookup"></a>
<h4><a href="https://github.com/WillToForge/plate-public">Plate</a></h4>
A household food log that finds which ingredients keep turning up when something disagrees with you, and says so when the data can't tell. Self-hosted.<br>
<sub>Python · FastAPI · SQLAlchemy · Docker · Open Food Facts</sub>
</td>
</tr>
</table>

**Earlier experiments:**
[**LocalChatbot**](https://github.com/DougieWilDaBeast/LocalChatbot), a fully offline voice assistant on a mini PC (wake word, faster-whisper, a local Gemma model via Ollama, Piper TTS) ·
[**obsidian-llm-wiki**](https://github.com/DougieWilDaBeast/obsidian-llm-wiki), a personal knowledge base an AI agent reads, summarises and cross-links.

### Background

- ME in Electronic Engineering with Computers, **First Class Honours**, Maynooth University
- Co-author of [*Faster YOLO-LITE: Faster Object Detection on Robot and Edge Devices*](https://doi.org/10.1007/978-3-030-98682-7_19) (RoboCup 2021, Springer)
- Microsoft Copilot+ Champion for NPU
- Day to day: Python, FastAPI, TypeScript, OpenVINO, n8n, and AI coding tools (Claude Code, GitHub Copilot)

### Find me

[LinkedIn](https://www.linkedin.com/in/douglas-will) · [willtoforge.com](https://willtoforge.com) · [WillToForge on GitHub](https://github.com/WillToForge) · willjkdouglas@gmail.com
