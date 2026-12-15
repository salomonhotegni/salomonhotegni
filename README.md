<h1 align="center">Sedjro Salomon Hotegni</h1>

<p align="center">
  <b>ML Research Scientist · PhD candidate in Computer Science, Paderborn University</b><br/>
  Diffusion and flow-matching models · Multi-objective optimization · Adversarial robustness · Retrieval and agent systems
</p>

<p align="center">
  <a href="https://www.salomonhotegni.com/"><img alt="Website" src="https://img.shields.io/badge/Website-salomonhotegni.com-800020?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/sedjro-salomon-hotegni"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square"></a>
  <a href="https://scholar.google.com/citations?user=4FV8k9YAAAAJ"><img alt="Google Scholar" src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white"></a>
  <a href="mailto:salomonhotegni00@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

## About me

I'm a final-year PhD candidate in Computer Science at Paderborn University (Scientific Machine Learning group), where I also work as a research scientist. My research develops generative and multi-objective ML methods: diffusion models, flow matching, and training procedures that balance accuracy against sparsity or robustness. I release that work as installable Python packages. Outside research, I build applied ML systems end to end including retrieval-augmented agents.

<!--
, a hybrid recommender and an efficiency study for 3D Gaussian Splatting, with tests, CI and Docker.
-->

- 📄 First-author papers at **ICLR 2026**, **ICML 2023**, **ICANN 2025** and **IJCNN 2024**
- 📦 Released on PyPI: [`moospread`](https://pypi.org/project/moospread/) (SPREAD) and [`advermorel`](https://pypi.org/project/advermorel/) (MOREL)
- 🔭 Currently working on Lipschitz-controlled flow matching for robust image restoration ([arXiv preprint](https://arxiv.org/abs/2611.13995))
- 🎓 M.Sc. in Mathematical Sciences (Data Science) with Distinction, African Institute for Mathematical Sciences
- 🗣️ English (fluent) · French (native) · German (B1)
<!--
- 💼 Based in Dortmund and open to **ML Engineer, Applied Scientist and Research Engineer** roles across Germany
-->
<!--
## Publications

- **SPREAD: Sampling-based Pareto Front Refinement via Efficient Adaptive Diffusion**<br/>
  **S. S. Hotegni**, S. Peitz · *ICLR 2026* · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bb74d3d956cc960f693716b3595593d7-Abstract-Conference.html) · [Code](https://github.com/upb-sciml/moo-spread) · [Project page](https://upb-sciml.github.io/moo-spread/)
- **Enhancing Adversarial Robustness Through Multi-Objective Representation Learning**<br/>
  **S. S. Hotegni**, S. Peitz · *ICANN 2025* · [Paper](https://arxiv.org/abs/2410.01697) · [Code](https://github.com/salomonhotegni/MOREL)
- **Multi-Objective Optimization for Sparse Deep Multi-Task Learning**<br/>
  **S. S. Hotegni**, M. Berkemeier, S. Peitz · *IJCNN 2024* · [Paper](https://ieeexplore.ieee.org/document/10650994) · [Code](https://github.com/salomonhotegni/MDMTN)
- **Approximation Algorithms for Fair Range Clustering**<br/>
  **S. S. Hotegni**, S. Mahabadi, A. Vakilian · *ICML 2023* · [Paper](https://proceedings.mlr.press/v202/hotegni23a.html)
- **Lipschitz-Controlled Flow Matching for Robust Image Restoration** *(preprint)*<br/>
  **S. S. Hotegni**, K. Sonntag, P.-C. Bürkner, S. Peitz · *arXiv 2026* · [Paper](https://arxiv.org/abs/2611.13995)



## Featured projects

### Research code

| Project | What it does | Stack |
|---|---|---|
| [**SPREAD**](https://github.com/upb-sciml/moo-spread)<br/>ICLR 2026 | Diffusion-based solver for multi-objective optimization. Ranked first on 9 of 11 online benchmark tasks for hypervolume and achieved the best average rank in offline settings. `pip install moospread` | PyTorch |
| [**MOREL**](https://github.com/salomonhotegni/MOREL)<br/>ICANN 2025 | Multi-objective representation learning that improves adversarial robustness over baselines on CIFAR-100 and Tiny-ImageNet. `pip install advermorel` | PyTorch |
| [**MDMTN**](https://github.com/salomonhotegni/MDMTN)<br/>IJCNN 2024 | Multi-task network trained with a multi-objective procedure that balances sparsity against accuracy. | PyTorch |

### Applied ML and engineering

| Project | What it does | Stack |
|---|---|---|
| [**FrameCite**](https://github.com/salomonhotegni/FrameCite) | Video knowledge agent that searches transcripts and frame descriptions, inspects original frames, and answers with playable timestamp citations. Hybrid BM25 and vector retrieval, inference-cost ledger, Docker and CI. | LangGraph · FastAPI · Qdrant · Gradio |
| [**SemanticCart**](https://github.com/salomonhotegni/SemanticCart) | Session-aware hybrid recommender over 814K Amazon interactions: +9.0% NDCG@10 over ALS, 49.8 ms p95 end-to-end latency, 248 automated tests. | FAISS · FastAPI · PostgreSQL · Docker |
| [**Pareto-Splat**](https://github.com/salomonhotegni/pareto-3d-splat) | Pruning and CUDA-profiling pipeline for 3D Gaussian Splatting: +61% renderer FPS at 75% Gaussian retention for a 1.4 dB PSNR cost (Lego scene). | PyTorch · CUDA |
| [**SightCite**](https://github.com/salomonhotegni/sightcite) | Visual RAG for scientific PDFs: fuses text, OCR and CLIP page retrieval, then answers with a vision-language model and page-level evidence. | BGE · CLIP · Tesseract · LangChain |
| [**GHW Awesome Agents**](https://github.com/salomonhotegni/ghw-awesome-agents) | Five agents built for MLH Global Hack Week: a five-agent research-design council, a human-in-the-loop approval gate, long-term memory, and Git and terminal helpers. | Python · Flask · Backboard |

## Open-source contributions

- **[Adversarial Robustness Toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox)**: [merged PR #2455](https://github.com/Trusted-AI/adversarial-robustness-toolbox/pull/2455) fixing a non-writable NumPy array warning and a CPU/CUDA device mismatch in the PyTorch projected gradient descent attack.

## Tech stack

- **ML and research:** Python, PyTorch, TensorFlow, diffusion models, flow matching, multi-objective optimization, multi-GPU training on Slurm clusters
- **Retrieval and agents:** LangGraph, LangChain, Hugging Face, OpenAI API, Qdrant, FAISS, pgvector
- **Engineering:** FastAPI, Docker, PostgreSQL, GitHub Actions, Git, Linux, PyPI packaging























<!--
<p align="center">
<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=2D39F7&center=true&vCenter=true&multiline=true&width=650&height=95&lines=Sedjro+Salomon+Hotegni;PhD+Student+%7C+Research+Scientist;Multi-objective+Machine+Learning+%7C+Computer+Vision" alt="Typing SVG" /></a>
<br/>
    
<a href="https://www.salomonhotegni.com/">
    <img src="https://img.shields.io/badge/Website-salomonhotegni.com-red?style=flat-square">
</a>
<!-- <a href="https://shsalomon.bio.link/">
    <img src="https://img.shields.io/badge/Bio-shsalomon-red?style=flat-square">
</a>   -->

<!--
<a href="https://www.linkedin.com/in/sedjro-salomon-hotegni">
    <img src="https://img.shields.io/badge/-Linkedin-blue?style=flat-square&logo=linkedin">
</a>
<a href="mailto:sedjro.salomon.hotegni@uni-paderborn.de">
    <img src="https://img.shields.io/badge/-Email-red?style=flat-square&logo=gmail&logoColor=white">
</a>
<a href='https://scholar.google.com/citations?user=4FV8k9YAAAAJ' target="_blank">
    <img alt='GoogleScholar' src='https://img.shields.io/badge/Scholar-100000?style=flat&logo=GoogleScholar&logoColor=white&&color=0181FF'>
</a>

<br/> 

<a href="https://github.com/salomonhotegni">
    <img src="https://github-stats-alpha.vercel.app/api?username=salomonhotegni&cc=22272e&tc=37BCF6&ic=fff&bc=0000">
</a>


</p>

<!--
<img src="https://komarev.com/ghpvc/?username=salomonhotegni&style=flat-square&color=blue" alt=""/>
-->

<!--
## 👨🏻 About Me
- 🔭 I’m currently a PhD Student in Computer Science (Multi-criteria Machine Learning) at [TU Dortmund](https://cs.tu-dortmund.de/en/), in **Germany** (🇩🇪), and I'm working on the development of efficient optimization algorithms for training neural networks regarding multiple conflicting objective functions.
- 🤔 &nbsp; Writing, reading and exploring new technologies.
<!--
- 🎓 &nbsp;I have completed a Master's Degree in Mathematical Sciences, with a specialization in Data Science at the [African Institute for Mathematical Sciences](https://aims.ac.rw/), in **Rwanda** (🇷🇼).
- 🎓 &nbsp;I have obtained a Bachelor's Degree in Applied Mathematics and Computer Science at the [University of Abomebey-Calavi](https://uac.bj/), in **Benin** (🇧🇯).
-->

<!--
<div align="center">
    
### 🖥️ Open-Source Projects

<table>
<tr><th>Machine Learning</th></tr>
<tr><td>

<!--
| [SightCite](https://github.com/salomonhotegni/sightcite) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/sightcite?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch) ![Hugging Face](https://img.shields.io/badge/Hugging-Face-black?style=flat-square&logo=huggingface) ![LangChain](https://img.shields.io/badge/LangChain-black?style=flat-square&logo=langchain)|
-->

<!--
|Title | Stars | Technologies|
|--|--|--|
| [SPREAD](https://github.com/safe-autonomous-systems/moo-spread) | <img alt="Stars" src="https://img.shields.io/github/stars/safe-autonomous-systems/moo-spread?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
| [MOREL](https://github.com/salomonhotegni/MOREL) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/MOREL?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
| [MDMTN](https://github.com/salomonhotegni/MDMTN) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/MDMTN?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
</table>

<table>
<tr><th>Agents</th></tr>
<tr><td>
    
|Title | Stars | Technologies|
|--|--|--|
| [FrameCite](https://github.com/salomonhotegni/FrameCite) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/FrameCite?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch) ![LangGraph](https://img.shields.io/badge/LangGraph-black?style=flat-square&logo=langgraph) ![Pydantic](https://img.shields.io/badge/Pydantic-black?style=flat-square&logo=pydantic) </br> ![FastAPI](https://img.shields.io/badge/FastAPI-black?style=flat-square&logo=fastapi) ![Gradio](https://img.shields.io/badge/Gradio-black?style=flat-square&logo=gradio) ![Docker](https://img.shields.io/badge/Docker-black?style=flat-square&logo=docker)|
| [ghw-awesome-agents](https://github.com/salomonhotegni/ghw-awesome-agents) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/ghw-awesome-agents?style=flat-square&labelColor=black"/> | ![Backboard](https://img.shields.io/badge/Backboard-black?style=flat-square&logo=backboard)|
</table>

<table>
<tr><th>MLOps</th></tr>
<tr><td>
    
|Title | Stars | Technologies|
|--|--|--|
| [SemanticCart](https://github.com/salomonhotegni/SemanticCart) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/SemanticCart?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch) ![FastAPI](https://img.shields.io/badge/FastAPI-black?style=flat-square&logo=fastapi) ![Docker](https://img.shields.io/badge/Docker-black?style=flat-square&logo=docker)|
</table>

<table>
<tr><th>PyPi Packages</th></tr>
<tr><td>
    
|Title | Stars | Technologies|
|--|--|--|
| [moospread](https://pypi.org/project/moospread/) | <img alt="Stars" src="https://img.shields.io/github/stars/safe-autonomous-systems/moo-spread?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
| [advermorel](https://pypi.org/project/advermorel/) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/MOREL?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
</table>
</div>



<p align="center">
<img alt="Coder GIF" height=250 width=350 src="https://images.squarespace-cdn.com/content/v1/5769fc401b631bab1addb2ab/1541580611624-TE64QGKRJG8SWAIUS7NS/ke17ZwdGBToddI8pDm48kPoswlzjSVMM-SxOp7CV59BZw-zPPgdn4jUwVcJE1ZvWQUxwkmyExglNqGp0IvTJZamWLI2zvYWH8K3-s_4yszcp2ryTI0HqTOaaUohrI8PI6FXy8c9PWtBlqAVlUS5izpdcIXDZqDYvprRqZ29Pw0o/coding-freak.gif" />
<br/>

#### 📈 Stats
<br>

My GitHub Stats

![](http://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=salomonhotegni&theme=dracula) 

![](http://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=salomonhotegni&theme=dracula) 
![](http://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=salomonhotegni&theme=dracula)


<br>

<!-- <table>
<tr><th>Machine Learning</th><th>MLOps</th><th>PyPi Packages</th></tr>
<tr><td>

|Title | Stars | Technologies|
|--|--|--|
| [SPREAD](https://github.com/safe-autonomous-systems/moo-spread) | <img alt="Stars" src="https://img.shields.io/github/stars/safe-autonomous-systems/moo-spread?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
| [MOREL](https://github.com/salomonhotegni/MOREL) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/MOREL?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
| [MDMTN](https://github.com/salomonhotegni/MDMTN) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/MDMTN?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|

</td><td>

|Title | Stars | Technologies|
|--|--|--|
| [SemanticCart](https://github.com/salomonhotegni/SemanticCart) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/SemanticCart?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch) ![FastAPI](https://img.shields.io/badge/FastAPI-black?style=flat-square&logo=fastapi) <br/> ![Docker](https://img.shields.io/badge/Docker-black?style=flat-square&logo=docker)|

</td><td>

|Title | Stars | Technologies|
|--|--|--|
| [moospread](https://pypi.org/project/moospread/) | <img alt="Stars" src="https://img.shields.io/github/stars/safe-autonomous-systems/moo-spread?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
| [advermorel](https://pypi.org/project/advermorel/) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/MOREL?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|
</table> -->



<!--
### 🖥️ Open-Source Projects
<table>
<tr><th>Machine Learning </th><th>PyPi Packages</th></tr>
<tr><td>

|Title | Stars | Technologies|
|--|--|--|
| [MDMTN](https://github.com/salomonhotegni/MDMTN) | <img alt="Stars" src="https://img.shields.io/github/stars/salomonhotegni/MDMTN?style=flat-square&labelColor=black"/> | ![PyTorch](https://img.shields.io/badge/PyTorch-black?style=flat-square&logo=pytorch)|


</td><td>

|Title | Stars | Technologies|
|--|--|--|
| ---- | ----- | --------------- |
</td></tr> </table>
-->


<!-- 
<details>
Currently Coding & Listening to:

[![spotify-github-profile](https://spotify-github-profile.vercel.app/api/view?uid=11159336621&cover_image=true&theme=novatorem&show_offline=true&bar_color=53b14f&bar_color_cover=false)](https://open.spotify.com/user/31s3f2fvhz7yv7yeg3qpzvkufxti)

</details>
-->

<!--
**luelhagos/luelhagos** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

<!--
## My Github Stats:

[![Sedjro Salomon HOTEGNI's GitHub stats](https://github-readme-stats.vercel.app/api?username=salomonhotegni&count_private=true&hide=contribs&show_icons=true&theme=radical)](https://github.com/anuraghazra/github-readme-stats)
<!--
<table class="center" style="width:100%;">
  <tr>
    <td align="center">
  <img align="center" src="https://github-readme-stats.vercel.app/api?username=salomonhotegni&count_private=true&hide=contribs&show_icons=true&theme=radical" />
    </td>
    <td align="center">
  <img align="center" src="https://github-readme-stats.vercel.app/api/top-langs/?username=salomonhotegni&langs_count=11&&layout=compact&theme=react&bg_color=060B0D&icon_color=F8D866&hide_border=true&show_icons=false&hide_border=true" />
</td>
  </tr>
</table>
-->

<!--
![Readme Card](https://github-readme-stats.vercel.app/api/pin/?username=salomonhotegni&repo=salomonhotegni.github.io)
[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=salomonhotegni&layout=compact)](https://github.com/anuraghazra/github-readme-stats)
-->
