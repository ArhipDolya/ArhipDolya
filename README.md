<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Righteous&size=34&duration=2400&pause=1400&color=38BDF8&center=true&vCenter=true&repeat=false&width=440&height=64&lines=Hi%2C+I%27m+Arhip!+%F0%9F%91%8B" alt="Hi, I'm Arhip! 👋" />
</h1>

<h3 align="center">Python Backend Developer</h3>

<p align="center">
  I build Python APIs with Django REST Framework and FastAPI.<br />
  My work ranges from Telegram bots and AI assistants to retail payments and IoT platforms.<br /><br />
  I like to figure out how tools work by building my own versions from scratch.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/arhip-dolya-4523bb217/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat" alt="LinkedIn" /></a>
  <a href="mailto:arhip.business.ua@gmail.com"><img src="https://img.shields.io/badge/Email-424A57?style=flat" alt="Email" /></a>
  <a href="https://leetcode.com/u/ArhipKokocan/"><img src="https://img.shields.io/badge/LeetCode-272C35?style=flat&logo=leetcode&logoColor=FFA116" alt="LeetCode" /></a>
  <a href="https://www.codewars.com/users/ArhipKokocan"><img src="https://img.shields.io/badge/Codewars-AB3D34?style=flat" alt="Codewars" /></a>
</p>

- Raised test coverage for a retail service from **32.4% to 86.2%** with API and integration tests in **pytest**.
- Built **LangChain** agents that answer questions using client data retrieved from **Pinecone**.
- Isolated failed jobs in a **RabbitMQ** dead-letter queue so workers could keep processing new ones.

<details>
<summary><strong>More about my backend work</strong></summary>

#### Retail and payments

- Built REST endpoints and business logic for warehouse transfers in **BlackSheep**. Improved product search with **PostgreSQL** GIN indexes and `pg_trgm`.
- Split payment tasks across **Celery** queues and used consistent hashing to route them to workers.
- Replaced HTTP callbacks with **Kafka** events in a digital signature registration service.

#### AI and media processing

- Migrated I/O-bound services from Django REST Framework to **FastAPI** so they could handle other requests while waiting for external APIs.
- Traced retrieval-augmented generation (RAG) workflows in **LangSmith** and **Langfuse** to see which context reached the model and refine prompts.
- Launched a **FastAPI** service for audio and video transcription. Used **Celery** and **RabbitMQ** to extract structured data from images in parallel.
- Automated deployments with **CI/CD** pipelines and set up **pre-commit** hooks to catch style issues before code review.

#### IoT and observability

- Built **Django REST Framework** endpoints to validate air quality readings. A separate worker consumed readings from **Amazon SQS** and enriched them for analysis in **ClickHouse**.
- Set up **Prometheus** metrics, **Grafana** dashboards, and **Loki** logs so the team could trace a change in service behavior back to specific errors.

</details>

<h2 align="center">🛠️ Tech Stack</h2>

<p align="center">
  <img src="https://go-skill-icons.vercel.app/api/icons?i=python,django,fastapi,flask&theme=dark" alt="Python, Django, FastAPI, Flask" /><br />
  <img src="https://go-skill-icons.vercel.app/api/icons?i=javascript,typescript,react,tailwindcss,cloudflare&theme=dark" alt="JavaScript, TypeScript, React, Tailwind CSS, Cloudflare" /><br />
  <img src="https://go-skill-icons.vercel.app/api/icons?i=postgresql,mysql,sqlite,mongodb,redis,rabbitmq&theme=dark" alt="PostgreSQL, MySQL, SQLite, MongoDB, Redis, RabbitMQ" /><br />
  <img src="https://skillicons.dev/icons?i=docker,linux,nginx" alt="Docker, Linux, Nginx" />
  <img src="https://go-skill-icons.vercel.app/api/icons?i=caddy&theme=dark" alt="Caddy" />
  <img src="https://raw.githubusercontent.com/Kludex/uvicorn/main/docs/uvicorn.png" width="48" alt="Uvicorn" /><br />
  <img src="https://go-skill-icons.vercel.app/api/icons?i=git,github,notion,slack&theme=dark" alt="Git, GitHub, Notion, Slack" />
</p>
