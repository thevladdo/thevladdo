<h1 align="center">Vlad Dogariu</h1>

<p align="center">
  <b>GenAI Solution Architect &amp; Product Engineer</b><br>
  I build AI systems that survive contact with production.
</p>

<p align="center">
  <a href="https://thevladdo.github.io/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/vlad-dogariu">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://thevladdo.github.io/genui-framework/">GenUI live demo</a>
</p>

<br>

I'm a Product Engineer at [Callimacus](https://www.callimacus.ai), where I take GenAI from proof of concept to production for enterprise. On the side, I teach AI at university.

I care about accessibility more than most engineers do. And I think the interesting problems in AI right now sit on the boring side of the stack: what it costs, and how you prove it worked.

<br>

## GenUI Framework

<p align="center">
  <a href="https://github.com/thevladdo/genui-framework"><img src="https://raw.githubusercontent.com/thevladdo/thevladdo/main/genui-hero.svg" width="100%" alt="One GenUI zone declaration branching into three user segments, each assembling a different interface layout"></a>
</p>

Most GenAI demos die at the pilot: impressive on a laptop, unshippable in front of a legal team. I wrote GenUI, a framework that builds a different interface for each kind of user, to find out what that gap is made of. I found three problems, and the model wasn't one of them.

| The uncomfortable part | What I did about it |
| :--- | :--- |
| **Cost.** One LLM call per user, per request. That's a bill, not an architecture, and every AI-powered UI demo quietly assumes someone else is paying it. | **Segment cache.** Users collapse into deterministic segments, with one generation per segment (stale-while-revalidate, single-flight). The LLM ranks offline and stays out of the request path. |
| **Trust.** A prompt asking the model not to invent links is a hope with good grammar. | **Output guarantees.** The system enforces a URL whitelist, numeric grounding and a content policy per tenant, and checks pinned content against the real output. It's all in a document a customer's legal team can attach to a contract. |
| **Proof.** "Does personalization work?" usually gets answered with a vibe. | **Holdout and z-test.** A control arm, CTR per arm, uplift with significance. Under 100 impressions per arm, it calls the result preliminary noise instead of inventing a win. |

It runs on-prem and multi-tenant, one deployment per customer. You bring your own key and your own engine: OpenAI, Anthropic, Gemini, RunPod or any OpenAI-compatible endpoint.

<p align="center">
  <code>React 18</code> <code>TypeScript</code> <code>FastAPI</code> <code>Qdrant</code> <code>Redis</code> <code>Apache 2.0</code>
</p>

<p align="center">
  <a href="https://github.com/thevladdo/genui-framework"><b>Repository</b></a> &nbsp;·&nbsp;
  <a href="https://thevladdo.github.io/genui-framework/"><b>Live demo</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/thevladdo/genui-framework/blob/main/deploy/OUTPUT-GUARANTEES.md"><b>Output guarantees</b></a> &nbsp;·&nbsp;
  <a href="https://doi.org/10.5281/zenodo.18237228"><b>DOI</b></a>
</p>

<br>

## rag-backend

<p align="center">
  <a href="https://github.com/thevladdo/rag-backend"><img src="https://raw.githubusercontent.com/thevladdo/rag-backend/main/docs/images/banner.svg" width="100%" alt="rag-backend. Ask your documents, and see how the answer was made."></a>
</p>

When a RAG system gets an answer wrong, the fault can sit in the chunking, the search, the ranking or the model. From the outside it always looks the same: a confident sentence. So I built one you can look inside, for students and for the people who teach them.

After each answer you see the chunks the model read and the two rankings that picked them. Ten lessons explain every step, with games you can play in the browser.

My favourite finding: tutorials merge the two rankings with `k = 60`. On this repo's benchmark (60 questions, 18 documents) that made hybrid search worse than plain vector search, with the right passage in the top five 88% of the time against 100%. The default is now a different one, and lesson 2 explains why.

The [online version](https://thevladdo.github.io/rag-backend/) has the lessons, the games and twelve recorded answers. You can install it on your phone and use it offline. To ask about your own documents, run the whole thing on your computer with OpenAI, Anthropic or free local models through Ollama. It's free for noncommercial use.

<p align="center">
  <code>JavaScript</code> <code>Node.js</code> <code>Express</code> <code>Qdrant</code> <code>Docling</code> <code>Crawl4AI</code> <code>PWA</code>
</p>

<p align="center">
  <a href="https://github.com/thevladdo/rag-backend"><b>Repository</b></a> &nbsp;·&nbsp;
  <a href="https://thevladdo.github.io/rag-backend/"><b>Live demo</b></a> &nbsp;·&nbsp;
  <a href="https://thevladdo.github.io/rag-backend/lessons/"><b>Lessons</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/thevladdo/rag-backend#product-decisions"><b>Product decisions</b></a>
</p>

<br>

## Portal

<p align="center">
  <a href="https://github.com/thevladdo/Portal"><img src="https://raw.githubusercontent.com/thevladdo/thevladdo/main/portal-hero.svg" width="100%" alt="Three Portal screens on iPhone: the drive history, a trip summary and, in the middle, the average speed updating live inside a section of the A1"></a>
</p>

Tutor and the other average-speed cameras on Italian motorways time you between two gantries and divide the distance by the time. Your speedometer doesn't show that number. Portal does, on iPhone and CarPlay.

It recognises 234 sections, and starts and closes each one by itself at the gantries. In a tunnel, where GPS drops out, it shows an estimate, then replaces it with the real average once the signal is back. You can also calibrate it to read like your dashboard, since car speedometers run a little high.

There's no account, no server and no analytics. Your drives stay on your iPhone.

<p align="center">
  <code>Swift</code> <code>SwiftUI</code> <code>Core Location</code> <code>Live Activities</code> <code>CarPlay</code> <code>Siri Shortcuts</code>
</p>

<p align="center">
  <a href="https://github.com/thevladdo/Portal"><b>Repository</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/thevladdo/Portal#user-guide"><b>User guide</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/thevladdo/Portal#data-sources"><b>Data sources</b></a>
</p>

<br>

## Other things I've built

- [**Cinematic**](https://github.com/thevladdo/cinematic-launcher) is an Android launcher for tablets that mostly play films and series. Your streaming apps sit in a row of large cards, above a chart of how long you used each one this month.
- [**AR Industrial Maintenance**](https://github.com/thevladdo/AR_Industrial_Maintenance) puts maintenance instructions in augmented reality, because reading a PDF manual with your hands inside a machine doesn't work. A master's project with Loccioni Group.
- [**Dev Portfolio**](https://thevladdo.github.io) is my corner of the web.

<br>

<details>
<summary><b>What I actually work with</b></summary>

<br>

| Area | Tools and topics |
| :--- | :--- |
| **AI / GenAI** | RAG architectures (Qdrant, Pinecone, LlamaCloud) · multi-agent systems (Datapizza AI, Agno) · provider-agnostic LLM integration (RunPod, OpenAI, Anthropic, Gemini) · structured output and schema validation · regression testing on model output |
| **Backend** | Python, FastAPI · Redis · Docker · headless Drupal |
| **Frontend** | React, TypeScript, JavaScript · GSAP motion design · WCAG 2.2 / EN 301 549 accessibility · design systems and CSS-token theming |
| **Mobile** | React Native · Swift, SwiftUI |

</details>

<br>

<p align="center">
  <sub>Open to conversations about Generative UI, RAG in production, and AI in regulated industries.</sub>
</p>
