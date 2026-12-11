<div align="center">

# Hi, I'm Rahul Beniwal 👋

**Senior Backend Engineer** · 5+ years · Python & Go · AI agents, RAG and MCP

Backend engineer by day, indie builder by night. I ship products end to end, from backend and AI agents<br>
to Android apps, Linux packages and releases, and build them in the open at **[TakoVibe](https://takovibe.com)**.

[Portfolio](https://rahulbeniwal.takovibe.com) · [LinkedIn](https://www.linkedin.com/in/rahulbeniwal26119/) · [Medium](https://medium.com/@rahulbeniwal26119) · [Email](mailto:rahulbeniwal26119@gmail.com)

</div>

---

## Featured projects

### 🖥️ [ExtendX](https://github.com/Rahulbeniwal26119/extendx): your Android tablet as a second monitor for Linux

Free and open source · [Website](https://extendx.takovibe.com) · [Download](https://github.com/Rahulbeniwal26119/extendx/releases/latest)

- **A real extra monitor on GNOME Wayland.** GNOME creates a virtual display, and the tablet shows it over **USB with no developer mode** (Android accessory mode) or over Wi-Fi.
- **Feels instant.** About **7 ms to decode a frame** on the test tablet, after I tracked typing lag down to the tablet's video decoder slowing itself to save power.
- **A full second screen:** touch, **pen pressure and tilt**, sound, portrait mode, and a mode that shows **just one window**, picked from live previews.
- **Private by design:** end-to-end **AES-256-GCM** encryption, PIN pairing, no account and no cloud.
- **Built with** Python, GStreamer and PipeWire on the computer, a C capture helper, a Kotlin Android app (MediaCodec) and a GNOME Shell extension. CI builds a signed APK and a `.deb` for every release.

### 🤖 [ResumeVibe](https://resumevibe.takovibe.com): AI resume agent · **100+ users**

- A multi-stage agent (**audit → strategy → rewrite**) on GPT-5, streaming its work in real time.
- Tuned for the applicant-tracking systems recruiters use: **Greenhouse, Workday and Lever**. A finished resume takes **under 5 minutes**.

### 📡 [Runo](https://github.com/Takovibe/runo): a free, self-hosted Postman alternative for teams

[Website](https://runo.takovibe.com) · open source (MIT)

- **Your team's API client in the browser.** Run one Docker container, and everyone uses it from a browser, with no desktop install.
- **Team sign-in** with accounts managed from an admin page, and a shared workspace.
- **Collections are plain files**, so a shared Git repo becomes the collaboration layer: review, branch and roll back API requests like code.
- **Built on [Bruno](https://github.com/usebruno/bruno).** I replaced the desktop app's Electron layer with a Node server and a WebSocket transport, so collections still work in desktop Bruno.

### 🐘 [postgres-mcp](https://github.com/Rahulbeniwal26119/postgres-mcp): Postgres for AI agents

- An **MCP server** for PostgreSQL, plus an analyst agent that talks to other agents over **A2A**.
- **OpenTelemetry** tracing across agents and infrastructure, so every query and tool call can be followed end to end.

### 🐙 [TakoVibe](https://takovibe.com): a one-person suite of everyday tools

- **AI Tutor:** GPT-5 built into every article. Select text or a drawing and ask for an explanation in context.
- **Vellora:** a local-first EPUB and PDF reader ([how I built it](https://levelup.gitconnected.com/how-i-built-my-own-kindle-code-architecture-and-system-design-lessons-18fb28a8c1b8)).
- **Playground:** run Python, JavaScript, Go, Rust and HTML in the browser, with no setup.
- **Sketch Notes and Tasks:** system-diagram sketching and daily planning.

---

## Experience

- **Nutrabay:** Senior Backend Engineer *(current)*. AI-native backends with agents, RAG, MCP and A2A.
- **LiveEasy** *(acquired by AppFolio)*
- **LendenClub**

<img src="https://skillicons.dev/icons?i=python,go,django,fastapi,postgres,redis,kafka,docker,kubernetes,aws,linux&perline=11" height="40" alt="Python, Go, Django, FastAPI, PostgreSQL, Redis, Kafka, Docker, Kubernetes, AWS, Linux">

**AI:** LangGraph · LangChain · RAG · MCP · A2A · Qdrant · ChromaDB · OpenTelemetry<br>
**Backend and data:** Celery · Airflow · Elasticsearch · Keycloak · New Relic

## Open source contributions

- **[AnswerDotAI/fastcore](https://github.com/AnswerDotAI/fastcore/pull/596):** utility fixes in Answer.AI's core Python library
- **[nvm-sh/nvm](https://github.com/nvm-sh/nvm/pull/3709)** ([#3718](https://github.com/nvm-sh/nvm/pull/3718)): fixes for installing older Node versions on ARM64 Macs
- **[CRED Propeller](https://github.com/CRED-CLUB/propeller/pull/67):** reliability patches

<details>
<summary><b>Built to learn</b>: a programming language, a load balancer and a sharded URL shortener</summary>
<br>

- **[laait](https://github.com/Rahulbeniwal26119/laait):** a toy programming language, with the lexer, parser and interpreter written from scratch
- **[Distributed Load Balancer](https://github.com/Rahulbeniwal26119/Distributed-Load-Balancer):** Redis, FastAPI and Docker, with health checks, routing and horizontal scaling
- **[URL shortener with DB sharding](https://github.com/Rahulbeniwal26119/url-shortner-with-db-sharding):** consistent hashing across sharded Postgres

</details>

## Latest writing

<!-- BLOG-POST-LIST:START -->
- [The Dark Side of Concurrency](https://rahulbeniwal26119.medium.com/the-dark-side-of-concurrency-7cc76ac5286a?source=rss-710fb647e959------2)
- [Why Gossip protocol is so much important for distributed systems ?](https://levelup.gitconnected.com/why-gossip-protocol-is-so-much-important-for-distributed-systems-12fb7781bd45?source=rss-710fb647e959------2)
- [From SET to Disk: Redis Event Loop, AOF, and Snapshots From Source Code](https://rahulbeniwal26119.medium.com/from-set-to-disk-redis-event-loop-aof-and-snapshots-from-source-code-72c90ee08448?source=rss-710fb647e959------2)
- [How I Built My Own Kindle: Code, Architecture, and System Design Lessons](https://levelup.gitconnected.com/how-i-built-my-own-kindle-code-architecture-and-system-design-lessons-18fb28a8c1b8?source=rss-710fb647e959------2)
- [Why Your Python Encapsulation is Broken &lpar;And How Seniors Fix It&rpar;](https://rahulbeniwal26119.medium.com/why-your-python-encapsulation-is-broken-and-how-seniors-fix-it-7c1f28f4e00b?source=rss-710fb647e959------2)
<!-- BLOG-POST-LIST:END -->

Series: [Advanced Django Tips](https://medium.com/@rahulbeniwal26119/list/advance-django-tips-b1f56d2627b0) · [Decoding Python Magic](https://medium.com/@rahulbeniwal26119/list/decoding-python-magic-deb587aaf0ae) · [Design Patterns in Python](https://medium.com/@rahulbeniwal26119/list/design-patterns-with-python-09fa09c3c9a1) · [All posts →](https://medium.com/@rahulbeniwal26119)
