<div align="center">

# Rishi Raval

<a href="https://github.com/imrishi007">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=1F3A5F&center=true&vCenter=true&width=720&lines=Computer+Science+(AI-ML)+Student;Compilers+%7C+Backend+Systems+%7C+Applied+ML;SSRN-published+research+author;600%2B+problems+solved+on+LeetCode" alt="Rishi Raval" />
</a>

<br>

<a href="https://rishipraval.vercel.app"><img src="https://img.shields.io/badge/Portfolio-1F3A5F?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/rishipraval07/"><img src="https://img.shields.io/badge/LinkedIn-1F3A5F?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6488298"><img src="https://img.shields.io/badge/SSRN_Preprint-1F3A5F?style=for-the-badge&logo=elsevier&logoColor=white" alt="SSRN"></a>
<a href="https://leetcode.com/u/rishipraval/"><img src="https://img.shields.io/badge/LeetCode-1F3A5F?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode"></a>
<a href="mailto:rishipraval@gmail.com"><img src="https://img.shields.io/badge/Email-1F3A5F?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

<br><br>

<kbd>B.Tech CSE (AI-ML)</kbd> &nbsp; <kbd>Adani University, Ahmedabad</kbd> &nbsp; <kbd>CGPA 8.75</kbd> &nbsp; <kbd>Class of 2027</kbd>

</div>

<br>

I build the hard parts: a C++20 compiler that targets WebAssembly, fault-tolerant distributed systems, and machine-learning models I evaluate properly. Final-year CS student, author of an SSRN preprint on multimodal volatility forecasting, and comfortable moving between systems code and applied ML.

---

## Formix &nbsp;·&nbsp; Forms-as-Code IDE

<img src="https://img.shields.io/badge/University_Project_Internship-5A616B?style=flat-square" align="right" alt="Jun–Aug 2026">

A browser IDE for **FormL**, a domain-specific language for defining and version-controlling dynamic web forms, spanning the compiler, API and execution layers.

- Wrote the compiler in **C++20** from scratch: lexer, recursive-descent parser, semantic analysis and JSON code generation, compiled to **WebAssembly** to run inside a Next.js/React editor.
- Built **FastAPI** + **PostgreSQL** services with OAuth2 and persistent sessions.
- Integrated **Llama 3.3 70B** for form generation in a self-correcting loop that feeds compiler errors back to the model until the output compiles.
- Containerized with **Docker**, shipped via CI/CD to Vercel and Render.

<p>
  <img src="https://img.shields.io/badge/C++20-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

---

## Research

### FinCast &nbsp;·&nbsp; Multimodal Volatility Forecasting
[**SSRN preprint**](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6488298) &nbsp;·&nbsp; [**Code**](https://github.com/imrishi007/fincast)

A gated multimodal network fusing price sequences (**CNN-BiLSTM**), SEC filing text (**FinBERT**), sector relationships (**graph attention**) and macroeconomic features, forecasting realized volatility and market direction jointly with a HAR-RV skip connection.

<table>
<tr>
<td align="center"><b>0.9315</b><br><sub>Held-out R² · volatility</sub></td>
<td align="center"><b>0.5925</b><br><sub>Direction AUC</sub></td>
<td align="center"><b>4 modalities</b><br><sub>Price · text · graph · macro</sub></td>
</tr>
</table>

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/FinBERT-FFD21E?style=flat-square&logo=huggingface&logoColor=black">
  <img src="https://img.shields.io/badge/Graph_Attention-3C2179?style=flat-square">
</p>

---

## Projects

<details open>
<summary><b>Distributed Job Queue &amp; Worker Orchestration</b> — fault-tolerant job processing in C++20</summary>
<br>

A job-processing system with a Redis-backed FIFO queue, PostgreSQL persistence and concurrent C++20 workers. Implements **at-least-once delivery**, database-backed leases, worker heartbeats and recovery when a worker dies mid-job, with a React operations dashboard for queue depth, worker health and retries.

<p>
  <img src="https://img.shields.io/badge/C++20-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black">
</p>

<a href="https://github.com/imrishi007/distributed-job-queue"><img src="https://img.shields.io/badge/View_on_GitHub-1F3A5F?style=flat-square&logo=github&logoColor=white"></a>
</details>

<details>
<summary><b>PitWall</b> — explainable F1 pit-strategy replay with leakage-safe evaluation</summary>
<br>

A historical strategy lab built on **1,129 Bahrain 2024 lap records** from the OpenF1 API. Models are fitted only on laps completed before each decision time, across all drivers, to avoid look-ahead leakage. It models driver, compound and tyre-age pace effects and compares pitting now versus after a delay over equal horizons, with nine sensitivity cases.

> Three-lap pace forecasts on 309 held-out laps across seven chronological cutoffs: **0.519 s MAE** versus **0.639 s** for a matched baseline (19% lower). Shipped a FastAPI service, React UI and 14 automated backend and browser tests.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black">
</p>
</details>

<details>
<summary><b>Energy-RL</b> — home battery scheduling with reinforcement learning</summary>
<br>

A battery-scheduling environment with electricity prices, solar generation, state-of-charge limits, efficiency losses and degradation penalties. **PPO, DQN and discrete-action SAC** are compared against rule-based and dynamic-programming baselines using chronological splits and five random seeds.

> PPO reached **81.2% mean simulated cost savings** versus no battery (1.4 pp std) on real price and solar data with synthetic household load.

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/Gymnasium-0081A5?style=flat-square">
  <img src="https://img.shields.io/badge/PPO_·_DQN_·_SAC-3C2179?style=flat-square">
</p>

<a href="https://github.com/imrishi007/energy_rl"><img src="https://img.shields.io/badge/View_on_GitHub-1F3A5F?style=flat-square&logo=github&logoColor=white"></a>
</details>

<details>
<summary><b>AlphaVision</b> — cross-ticker stock-direction predictor</summary>
<br>

An XGBoost classifier on **76 engineered** technical and statistical features across eight equities and 28 experiment configurations, using chronological train/test splits and probability calibration. Reached **54.0% balanced accuracy** (60.2% raw directional) in walk-forward evaluation, with a Streamlit dashboard showing candlestick charts and calibrated probabilities.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white">
</p>

<a href="https://github.com/imrishi007/stock-analysis-project"><img src="https://img.shields.io/badge/View_on_GitHub-1F3A5F?style=flat-square&logo=github&logoColor=white"></a>
</details>

<details>
<summary><b>Gopher Dispatch</b> — service orchestration control plane in Go</summary>
<br>

A Go control plane with an HTTP API and CLI to start, stop and supervise local microservices. A concurrency-safe lifecycle state machine handles dependency-ordered startup and shutdown, cycle detection, startup timeouts and TCP health checks, with restart policies using exponential backoff, port-to-PID diagnostics and NDJSON lifecycle events.

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img src="https://img.shields.io/badge/HTTP_·_TCP-5A616B?style=flat-square">
</p>

<a href="https://github.com/imrishi007/gopher_dispatch"><img src="https://img.shields.io/badge/View_on_GitHub-1F3A5F?style=flat-square&logo=github&logoColor=white"></a>
</details>

<details>
<summary><b>Trading Backtester</b> — NSE walk-forward research pipeline</summary>
<br>

A modular Indian-equities research pipeline covering data collection, input validation, RSI strategy logic, transaction costs and backtesting. Uses walk-forward evaluation and explicit transaction-cost modelling to compare strategies under realistic execution assumptions, with reusable data, strategy, cost and plotting modules.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/vectorbt-00B386?style=flat-square">
</p>

<a href="https://github.com/imrishi007/trading_backtester"><img src="https://img.shields.io/badge/View_on_GitHub-1F3A5F?style=flat-square&logo=github&logoColor=white"></a>
</details>

---

## Writing

- [**Recursify**](https://recursify.vercel.app) — an intuition-first blog on data structures and algorithms. Plain HTML, CSS and JavaScript, with searchable posts and collapsible code.
- [**RishiWrites**](https://rishiwrites.vercel.app) — long-form writing and structured thinking.

---

## Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=cpp,go,py,java,js&perline=10" alt="Languages" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=fastapi,postgres,redis,docker,linux,git&perline=10" alt="Backend & Systems" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vercel&perline=10" alt="Web" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=pytorch,sklearn&perline=10" alt="ML" />
  &nbsp;<sub>+ XGBoost · FinBERT · Pandas · NumPy · Gymnasium</sub>
</p>

---

## GitHub &amp; LeetCode

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=imrishi007&show_icons=true&hide_border=true&theme=transparent&title_color=1F3A5F&icon_color=1F3A5F&text_color=586069" alt="GitHub stats" />
<img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=imrishi007&hide_border=true&background=00000000&ring=1F3A5F&fire=1F3A5F&currStreakLabel=1F3A5F&sideLabels=586069&dates=586069&currStreakNum=1C1F24&sideNums=1C1F24" alt="Streak" />

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=imrishi007&layout=compact&hide_border=true&theme=transparent&title_color=1F3A5F&text_color=586069&langs_count=8" alt="Top languages" />

<br>

<img src="https://leetcard.jacoblin.cool/rishipraval?theme=light&font=Inter&ext=heatmap" alt="LeetCode" />

</div>

<!--
  Optional: a snake animation eating your contribution graph.
  Add .github/workflows/snake.yml (Platane/snk) and paste its output image here.
-->
