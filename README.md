<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:0d1117%2C55:1a1d24%2C100:4a3510&text=Sahiljeet%20Singh%20Kalsi&fontColor=F5A524&fontSize=46&fontAlignY=36&desc=Full-stack%20developer%20%C2%B7%20Building%20with%20LLMs%20and%20agentic%20systems&descSize=17&descAlignY=57&animation=fadeIn" />
    <img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:FFF4DE%2C55:FBD38D%2C100:F5A524&text=Sahiljeet%20Singh%20Kalsi&fontColor=1a1d24&fontSize=46&fontAlignY=36&desc=Full-stack%20developer%20%C2%B7%20Building%20with%20LLMs%20and%20agentic%20systems&descSize=17&descAlignY=57&animation=fadeIn" width="100%" alt="Sahiljeet Singh Kalsi — Full-stack developer, building with LLMs and agentic systems" />
  </picture>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3000&pause=1000&color=F5A524&center=true&vCenter=true&width=640&lines=Agentic+systems+that+don%27t+spiral;Tool+calling+%C2%B7+RAG+%C2%B7+evals+%C2%B7+failure+handling;Full-stack+in+TypeScript+%E2%80%94+React%2C+Next.js%2C+Node;Desktop+apps+in+Rust+and+Electron" alt="Agentic systems that don't spiral · Tool calling, RAG, evals, failure handling · Full-stack in TypeScript · Desktop apps in Rust and Electron" />
</p>

<p align="center">
  <a href="https://dogonloop.com"><img src="https://img.shields.io/badge/Portfolio-dogonloop.com-F5A524?style=for-the-badge&logo=vercel&logoColor=white&labelColor=1a1d24" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/sahiljeet-singh/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NSAyMC40NWgtMy41NnYtNS41N2MwLTEuMzMtLjAzLTMuMDQtMS44NS0zLjA0LTEuODUgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1eiIvPjwvc3ZnPg%3D%3D&logoColor=white&labelColor=1a1d24" alt="LinkedIn" /></a>
  <a href="mailto:sahiljeetsinghkalsi@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a1d24" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=dogonloop&label=Profile%20views&color=F5A524&style=for-the-badge" alt="Profile views" />
</p>

## Sahiljeet Singh Kalsi · [Dog on Loop](https://dogonloop.com/)

I build web applications in TypeScript — React, Next.js, Node — and increasingly spend my time on the layer above the model: **agentic systems, harnesses, and generative AI in production**.

> The part I find interesting isn't prompting. It's everything around it — tool-calling loops that don't spiral, retrieval that returns the right chunk, evals that catch a regression before a user does, and failure handling for a component that is non-deterministic by design. Most of the engineering in a good AI product lives there.

- 🧠 **Psychology background.** I'm drawn to conversational systems for mental health and social impact, and to the harder question underneath them: how people calibrate trust in what a model tells them, and what an interface owes a user when the answer might be wrong.
- 🔭 **Currently** deepening on agent orchestration, RAG evaluation, and multi-step tool use.
- 🌐 **More of my work** at [dogonloop.com](https://dogonloop.com).

[Résumé](https://dogonloop.com/resume.pdf) · [Instagram](https://www.instagram.com/sahiljeet_kk/) · [X](https://x.com/dogonloop)

## 🚀 Selected work

[Make Video Small](https://makevideosmall.dogonloop.com/) · [CipherSprint](https://ciphersprint.dogonloop.com/) · [SEOMAXXING](https://seomaxxing.dogonloop.com/) · [Dog on Loop TV](https://tv.dogonloop.com/)

### [SEOMAXXING](https://github.com/dogonloop/SEOMAXXING)

A CLI and MCP server for checking search visibility before launch and on live sites.

### 🎞️ [Make Video Small](https://github.com/dogonloop/makevideosmall)

<a href="https://github.com/dogonloop/makevideosmall"><img src="https://raw.githubusercontent.com/dogonloop/makevideosmall/main/screenshot.png" width="100%" alt="Make Video Small: a video compared side by side with its smaller copy, and three sizes to choose from" /></a>

A Windows app that makes videos and pictures smaller, on your own PC. Add a video and it tries three sizes on it, so you see how big each one will be and how it looks next to the original *before* you choose. It also cuts, joins and crops, removes backgrounds, upscales pictures 4× with AI, runs a queue you can pause and reorder, and encodes on NVIDIA, AMD and Intel graphics. Nothing is uploaded, there's no account, and it's open source (MIT).

> **The interesting part:** version 3 is a from-scratch rewrite of an Electron + Python app into **one Rust program with a Slint interface** — memory with an empty window went from about **480 MB to 53 MB**, and opening from **~3 s to under 0.4 s**. The engine knows nothing about the window: every ffmpeg command comes from one pure, unit-tested `plan()` function, and integration tests pause, cancel and restart real encodes against the clock.

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Slint](https://img.shields.io/badge/Slint-2379F4?style=flat-square&logo=slint&logoColor=white) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white) ![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=data:image/svg%2bxml;base64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0wIDMuNDUgOS44IDIuMXY5LjQ1SDB6TTEwLjk1IDEuOTUgMjQgMHYxMS40SDEwLjk1ek0wIDEyLjZoOS44djkuNDVMMCAyMC43ek0xMC45NSAxMi42SDI0VjI0bC0xMy4wNS0xLjh6Ii8%2BPC9zdmc%2B&logoColor=white) &nbsp;·&nbsp; [**Download for Windows →**](https://github.com/dogonloop/makevideosmall/releases/latest) &nbsp;·&nbsp; [Website](https://makevideosmall.dogonloop.com/)

### ⌨️ [CipherSprint](https://github.com/dogonloop/CipherSprint)

<table>
  <tr>
    <td width="50%"><a href="https://ciphersprint.dogonloop.com/"><img src="https://raw.githubusercontent.com/dogonloop/CipherSprint/main/frontend/public/brand/og-image-1200x630.png" alt="CipherSprint: a typing test that decodes as you type" /></a></td>
    <td width="50%"><a href="https://ciphersprint.dogonloop.com/"><img src="https://raw.githubusercontent.com/dogonloop/CipherSprint/main/showcase/07-race-results-head-to-head.png" alt="Results of a 1v1 race: 117 wpm against 91, with both speeds charted" /></a></td>
  </tr>
</table>

A typing test that decodes as you type — every new test arrives encrypted and decodes into place. Live WPM, with accuracy scored per character against the source text: correct, incorrect, extra and missed are counted separately rather than collapsed into a single "wrong". On top of that: **1v1 races** where you watch your opponent's caret live on your text, quick match and spectators, replays, a keyboard heatmap of your mistakes with a "practise weak keys" test, 8 languages, and an installable PWA that works offline.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white) &nbsp;·&nbsp; [**Try it live →**](https://ciphersprint.dogonloop.com/)

### 📺 [Dog on Loop TV](https://github.com/dogonloop/dog-on-loop-tv)

<a href="https://tv.dogonloop.com/"><img src="https://raw.githubusercontent.com/dogonloop/dog-on-loop-tv/main/logo/tv.jpg" width="100%" alt="Dog on Loop TV on a television in a dark living room: a clock, a row of apps and a pixel dog over a live wallpaper" /></a>

A new home screen for Android TV and Google TV, with live wallpapers, synced lyrics and a page that shows what to watch in your apps. The phone app is the remote, sends videos and photos to the TV, and plays the TV's sound through your headphones. Free, no account, no ads, and the original home screen comes back whenever you want it.

> **The interesting part:** the TV's live sound travels to the phone **over Wi-Fi without falling out of step**. The phone keeps a reserve that adapts between **70 and 450 ms** to the connection, and evens out clock drift by playing up to **0.4% faster or slower**. On older TVs, where Android only offers a sound meter, the app reads it about every 3 ms and joins the overlapping pieces back into one stream.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Android TV](https://img.shields.io/badge/Android_TV-3DDC84?style=flat-square&logo=android&logoColor=white) ![OpenGL ES](https://img.shields.io/badge/OpenGL_ES-5586A4?style=flat-square&logo=opengl&logoColor=white) &nbsp;·&nbsp; [**Install it →**](https://tv.dogonloop.com/) &nbsp;·&nbsp; [Docs](https://tv.dogonloop.com/docs/)

**Also:** [Gaberina](https://github.com/dogonloop/Gaberina), a full-stack perfume shop with a storefront, an Express API, an admin panel, and payments through Razorpay and Stripe. [See it live](https://gaberina.dogonloop.com/).

## 🧰 Working with

<table>
  <tr>
    <td><b>AI / ML</b></td>
    <td>
      <img src="https://img.shields.io/badge/LLM_APIs-1a1d24?style=flat-square" alt="LLM APIs" />
      <img src="https://img.shields.io/badge/Agentic_workflows-1a1d24?style=flat-square" alt="Agentic workflows" />
      <img src="https://img.shields.io/badge/Tool_calling-1a1d24?style=flat-square" alt="Tool calling" />
      <img src="https://img.shields.io/badge/RAG-1a1d24?style=flat-square" alt="RAG" />
      <img src="https://img.shields.io/badge/Vector_search-1a1d24?style=flat-square" alt="Vector search" />
      <img src="https://img.shields.io/badge/Prompt_%26_eval_tooling-1a1d24?style=flat-square" alt="Prompt and eval tooling" />
      <img src="https://img.shields.io/badge/NLP-1a1d24?style=flat-square" alt="NLP" />
    </td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=ts%2Cjs%2Cpy%2Cjava%2Crust%2Ckotlin%2Ccpp&theme=dark" alt="TypeScript, JavaScript, Python, Java, Rust, Kotlin, C++" /></td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td><img src="https://skillicons.dev/icons?i=react%2Cnextjs%2Ctailwind%2Cthreejs%2Cvite&theme=dark" alt="React, Next.js, Tailwind CSS, Three.js, Vite" /></td>
  </tr>
  <tr>
    <td><b>Backend &amp; data</b></td>
    <td><img src="https://skillicons.dev/icons?i=nodejs%2Cexpress%2Cpostgres%2Cmongodb%2Cfirebase&theme=dark" alt="Node.js, Express, PostgreSQL, MongoDB, Firebase" /></td>
  </tr>
  <tr>
    <td><b>Desktop &amp; tooling</b></td>
    <td><img src="https://skillicons.dev/icons?i=electron%2Cgit%2Cgithub%2Cvercel%2Cpostman&theme=dark" alt="Electron, Git, GitHub, Vercel, Postman" /></td>
  </tr>
</table>

## 📊 GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=dogonloop&custom_title=GitHub%20stats&hide_rank=true&show_icons=true&hide_border=true&bg_color=00000000&title_color=F5A524&icon_color=F5A524&ring_color=F5A524&text_color=c9d1d9" />
    <img height="170" src="https://github-readme-stats.vercel.app/api?username=dogonloop&custom_title=GitHub%20stats&hide_rank=true&show_icons=true&hide_border=true&bg_color=00000000&title_color=B45309&icon_color=B45309&ring_color=B45309&text_color=24292f" alt="GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=dogonloop&custom_title=Most%20used%20languages&layout=compact&langs_count=8&hide_border=true&bg_color=00000000&title_color=F5A524&text_color=c9d1d9" />
    <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dogonloop&custom_title=Most%20used%20languages&layout=compact&langs_count=8&hide_border=true&bg_color=00000000&title_color=B45309&text_color=24292f" alt="Most used languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=dogonloop&hide_border=true&background=00000000&ring=F5A524&fire=F5A524&currStreakLabel=F5A524&currStreakNum=c9d1d9&sideNums=c9d1d9&sideLabels=c9d1d9&dates=8b949e&stroke=30363d" />
    <img src="https://streak-stats.demolab.com?user=dogonloop&hide_border=true&background=00000000&ring=B45309&fire=B45309&currStreakLabel=B45309&currStreakNum=24292f&sideNums=24292f&sideLabels=24292f&dates=57606a&stroke=d0d7de" alt="Contribution streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dogonloop/dogonloop/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/dogonloop/dogonloop/output/github-snake.svg" alt="A snake eating this year's contributions" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:4a3510%2C45:1a1d24%2C100:0d1117&section=footer" />
    <img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:F5A524%2C45:FBD38D%2C100:FFF4DE&section=footer" width="100%" alt="" />
  </picture>
</p>
