<a name="top"></a>

<!-- Alan Melendez · GitHub profile -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:081426,55:13436B,100:087E89&amp;height=220&amp;section=header&amp;text=Alan%20Melendez&amp;fontSize=62&amp;fontAlignY=31&amp;fontColor=F1F9FF&amp;desc=Senior%20Full%20Stack%20Developer%20%20%7C%20%20Cloud%20Architecture%20%2B%20Applied%20AI&amp;descSize=22&amp;descAlignY=56" alt="Alan Melendez — Senior Full Stack Developer | Cloud architecture and applied AI" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=24&amp;duration=2900&amp;pause=1600&amp;color=1399AA&amp;center=true&amp;vCenter=true&amp;width=700&amp;height=50&amp;lines=Welcome+to+my+code+universe!;I+build+APIs%2C+web+apps+and+mobile+apps.;Exploring+Azure%2C+DDD+and+event-driven+systems.;Turning+coffee+into+clean+code+since+2015." alt="Welcome to my code universe! I build APIs, web apps and mobile apps." width="700">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/alan-melendez-bb3537218/"><img src="https://img.shields.io/badge/LinkedIn-0969A6?style=for-the-badge" alt="Connect with Alan on LinkedIn"></a> &nbsp;
  <a href="mailto:alanmelendezalaan@outlook.com"><img src="https://img.shields.io/badge/Email-0F766E?style=for-the-badge&amp;logo=maildotru&amp;logoColor=white" alt="Email Alan"></a> &nbsp;
  <a href="https://github.com/AlanMelendez?tab=repositories"><img src="https://img.shields.io/badge/Projects-152D4B?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Browse my repositories"></a>
</p>

<p align="center">
  <a href="#architecture">Architecture</a> · <a href="#azure">Azure</a> · <a href="#ai">AI</a> · <a href="#projects">Projects</a> · <a href="#stack">Stack</a> · <a href="#stats">Stats</a>
</p>

## 👋 About me

Hey, I’m **Alan Melendez**, a computer engineer and senior full stack developer from **Mexico** 🇲🇽. I build REST APIs with **C# and ASP.NET Core**. On the mobile side, I’m migrating banking features from **Ionic and Angular** to **Flutter**.

I like tracing a request from a tap on a phone to the database and back. My side projects take that curiosity into **distributed systems**, **Azure** and **AI agents**.

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-Microsoft%20Azure-006AB7?style=flat-square&amp;labelColor=11263D" alt="Cloud · Microsoft Azure">
  <img src="https://img.shields.io/badge/Architecture-DDD%20%7C%20CQRS-125E75?style=flat-square&amp;labelColor=11263D" alt="Architecture · DDD and CQRS">
  <img src="https://img.shields.io/badge/Messaging-EDA%20%7C%20Kafka-205BB1?style=flat-square&amp;labelColor=11263D" alt="Messaging · EDA and Kafka">
  <img src="https://img.shields.io/badge/AI-RAG%20%7C%20MCP-5A45AE?style=flat-square&amp;labelColor=11263D" alt="AI · RAG and MCP">
</p>

<a name="architecture"></a>

## 🧩 Software architecture

**A customer places one order and gets two confirmation emails. What went wrong?**

In my [.NET 10 e-commerce microservices lab](https://github.com/AlanMelendez/EcommerceMicroservices), I’m exploring how to handle a duplicate `OrderCreated` event when Kafka redelivers a message.

```mermaid
flowchart LR
    A[("Order + outbox")] --> B["Publisher"]
    B --> C["Kafka"]
    C --> D["Notifications"]
    C --> E["Read model"]
    classDef service fill:#10263f,color:#f0f8ff,stroke:#5ba4ea
    classDef data fill:#0b3c43,color:#e6fffa,stroke:#3ecfbd
    classDef event fill:#31265a,color:#f8f6ff,stroke:#a695ff
    class B,D service
    class A,E data
    class C event
```

- **Domain-Driven Design (DDD)** — Catalog and Ordering have separate bounded contexts. Catalog owns the current price. The `Order` aggregate keeps the price the customer accepted, even if the catalog changes.
- **Command Query Responsibility Segregation (CQRS)** — `CreateOrder` enforces business rules. `GetOrder` reads a projection built for the order details screen. It can briefly lag behind the write.
- **Event-Driven Architecture (EDA)** — A transactional outbox saves the order and its pending event in one SQL Server transaction. A worker publishes `OrderCreated` to Apache Kafka.

**My approach** is to record processed event IDs so the notification consumer can skip duplicates. If the email provider supports idempotency keys, I’d reuse the event ID there too. That helps when the provider accepts an email but the response times out.

<details>
<summary><strong>More design choices · Clean Architecture, BFF, sagas and event sourcing</strong></summary>

- **Domain modeling** gives each order entity a stable identity. A `Money` value object pairs the amount with its currency. The aggregate enforces rules such as positive item quantities.
- **Clean Architecture and Hexagonal Architecture** keep domain rules independent of ASP.NET Core, EF Core and the broker. Ports describe what the application needs. Adapters implement those contracts.
- **API gateway and Backend for Frontend (BFF)** serve different roles. The gateway routes requests. A mobile BFF combines order details and product information in one response.
- **Microservices** own their data. A saga can coordinate steps across services and release reserved stock if payment fails.
- **Event sourcing** rebuilds an aggregate from its event history. I’m exploring this separately from publishing integration events between services.
- **Reliability** means designing for eventual consistency, bounded retries, dead-letter topics and idempotent consumers. For distributed caching, I’m exploring how to invalidate Redis entries after a catalog change.
- **Application patterns** include Repository, Unit of Work, Mediator and Result. I use dependency injection to keep implementations replaceable in tests.

</details>

<a name="azure"></a>

## ☁️ Microsoft Azure

My [local Azure lab](https://github.com/AlanMelendez/Flocci-Azure-Practice-Services/blob/main/docker-compose.yml) runs Floci in Docker so I can experiment with **Azure Functions**. Here’s what I’m studying next and where each service fits.

| Area | What I’m exploring |
| --- | --- |
| Compute | Hosting an ASP.NET Core API on **Azure App Service**, running background tasks with **Functions** and deploying containers to **Azure Kubernetes Service (AKS)**. |
| Messaging | Using **Azure Service Bus** queues for work items and topics with subscriptions for independent consumers. |
| Identity | Protecting APIs with **Microsoft Entra ID**, OAuth 2.0 and JWT access tokens. |
| Secrets | Using managed identities to retrieve secrets from **Azure Key Vault**. |
| Monitoring | Following requests across services with **Application Insights**, Azure Monitor, OpenTelemetry and correlation IDs. |
| Delivery | Building, testing and deploying containers through **Azure DevOps** CI/CD pipelines. |

<a name="ai"></a>

## 🧠 Generative AI and agentic systems

When should an AI assistant call a tool on its own, and when should it stop and ask?

- **Tool calling and approval** — My [BlazorAI assistant](https://github.com/AlanMelendez/AIWebChatBot_NET_10) streams responses and can look up a contact automatically. The user must approve a simulated email before the tool runs.
- **Model Context Protocol (MCP)** — My [.NET 10 MCP server](https://github.com/AlanMelendez/MCPServer) exposes tools over HTTP to read a directory and update a person’s active status.
- **Retrieval-augmented generation (RAG)** — I’m studying the retrieval step first. My [ChromaDB experiment](https://github.com/AlanMelendez/SimilaritySearch_ChromaDB) uses sentence embeddings and cosine distance to find related phrases, even when the words differ.
- **Agent workflows** — I’m exploring planning, tool selection, short-term context, long-term memory and how to evaluate an agent’s output in [Python notebooks](https://github.com/AlanMelendez/AI_WORKFLOWS_AGENTS).

<a name="projects"></a>

## 🚀 Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/AlanMelendez/ApacheKafka_MicroServices_NET_09">Ticketing API</a></strong><br>
      <sub>C# · ASP.NET Core</sub></p>
      <p>The command service registers ticket endpoints through dependency injection at startup.</p>
      <a href="https://github.com/AlanMelendez/ApacheKafka_MicroServices_NET_09/blob/main/Projects/Ticketing.Command/Program.cs">Startup code&nbsp;→</a>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/AlanMelendez/AIWebChatBot_NET_10">BlazorAI</a></strong><br>
      <sub>.NET 10 · Blazor</sub></p>
      <p>The chat interface shows the tool arguments before the user approves or rejects a request.</p>
      <a href="https://github.com/AlanMelendez/AIWebChatBot_NET_10/blob/main/BlazorAI/Tools.cs">Tool setup&nbsp;→</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/AlanMelendez/i18n-ngx-translate-ssr-AngularV19">Angular SSR</a></strong><br>
      <sub>Angular 19 · TypeScript</sub></p>
      <p>Angular replays early clicks after hydration and loads translations over HTTP.</p>
      <a href="https://github.com/AlanMelendez/i18n-ngx-translate-ssr-AngularV19/blob/main/src/app/app.config.ts">Configuration&nbsp;→</a>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/AlanMelendez/flutter_templateChatApp">Flutter chat</a></strong><br>
      <sub>Dart · Provider</sub></p>
      <p>A message ending in a question mark triggers an API call and adds the reply to the chat.</p>
      <a href="https://github.com/AlanMelendez/flutter_templateChatApp/blob/main/lib/presentation/providers/chat_provider.dart">Chat state&nbsp;→</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/AlanMelendez/SimilaritySearch_ChromaDB">Vector search</a></strong><br>
      <sub>Python · ChromaDB</sub></p>
      <p>A search for <code>apple</code> can find descriptions like <code>red fruit</code> across a small grocery catalog.</p>
      <a href="https://github.com/AlanMelendez/SimilaritySearch_ChromaDB/blob/main/similarity_search.py">Search code&nbsp;→</a>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/AlanMelendez/MCPServer">MCP server</a></strong><br>
      <sub>.NET 10 · ASP.NET Core</sub></p>
      <p>An MCP client can discover and invoke tools against an in-memory directory over HTTP.</p>
      <a href="https://github.com/AlanMelendez/MCPServer/blob/main/MCPServer/Program.cs">HTTP setup&nbsp;→</a>
    </td>
  </tr>
</table>

<a name="stack"></a>

## 🛠️ Tech arsenal

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,azure,angular,flutter,python,docker,kubernetes,kafka,redis,ts,git&amp;perline=12&amp;theme=dark" alt="C#, .NET, Azure, Angular, Flutter, Python, Docker, Kubernetes, Kafka, Redis, TypeScript and Git">
</p>

| Area | Languages, frameworks and tools |
| --- | --- |
| Languages | C#, TypeScript, JavaScript, Dart, Python, Java, PHP, SQL |
| Backend | .NET 8–10, ASP.NET Core Web API, EF Core, MediatR, FluentValidation, Node.js, NestJS, Flask, Django, Laravel, Spring Boot |
| Web | Angular, Blazor, Stencil, HTML, CSS, Bootstrap |
| Mobile | Flutter, BLoC, GetIt, GoRouter, Ionic, Angular |
| Data | SQL Server, MySQL, MariaDB, SQLite, MongoDB, Redis, ChromaDB |
| AI | Microsoft.<wbr>Extensions.<wbr>AI, OpenAI, Anthropic, Sentence Transformers, Ollama |
| Cloud | Microsoft Azure, AWS, DigitalOcean |
| Delivery | Docker, Docker Compose, Kubernetes, Git, GitHub Actions, Azure DevOps, Jenkins |
| Testing | xUnit, integration tests, Postman, SonarQube |
| Systems | Linux Mint, Ubuntu, macOS, Windows |

<a name="setup"></a>

## ⚙️ My workspace · The Batcave 🦇

| Gear | My setup |
| --- | --- |
| Dell Latitude | 11th Gen Intel Core i5 · 16 GB DDR4 · 1 TB SSD · Linux Mint |
| MacBook Pro | Apple M4 · 16 GB RAM · 1 TB SSD · macOS |
| Monitors | Acer Nitro 27″ at 144 Hz · Samsung 27″ · 24″ in portrait mode |
| Audio | QCY H3 and HT05 for those long coding sessions |
| Keyboards | Lily58 Pro · Corne Split · Ajazz AKS068 Pro |
| Mice | E-YOOSO BT-Mouse · Ocelot Gaming Black |

I build my own split keyboards. Somehow, saving a few keystrokes always turns into a weekend project. ☕

<a name="stats"></a>

## 📊 GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=AlanMelendez&amp;show_icons=true&amp;hide_rank=true&amp;hide_border=true&amp;bg_color=0D1C30&amp;title_color=5EEAD4&amp;icon_color=73B9FF&amp;text_color=DBEAFE&amp;custom_title=GitHub%20activity&amp;card_width=466" alt="GitHub activity for AlanMelendez" width="47%">
  <img src="https://streak-stats.demolab.com?user=AlanMelendez&amp;hide_border=true&amp;background=0D1C30&amp;ring=5EEAD4&amp;fire=5EEAD4&amp;currStreakNum=FFFFFF&amp;sideNums=FFFFFF&amp;currStreakLabel=5EEAD4&amp;sideLabels=DBEAFE&amp;dates=9BB9D4&amp;stroke=3A5772" alt="GitHub contribution streak for AlanMelendez" width="50%">
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=AlanMelendez&amp;theme=tokyonight" alt="Contribution history for AlanMelendez" width="98%">
</p>

<p align="center">
  <a href="https://github.com/AlanMelendez?tab=repositories">All repositories</a> &nbsp; · &nbsp; <a href="https://github.com/AlanMelendez?tab=overview">Contribution history</a>
</p>

## ☕ Fun fact

> My code runs on caffeine, curiosity and a little chaos. If something breaks, it’s *probably* a feature. 😎

<h3 align="center">Thanks for stopping by!</h3>

<p align="center">
  <img src="https://media.giphy.com/media/G96zgIcQn1L2xpmdxi/giphy.gif" alt="A quick coding break" width="180">
</p>

<p align="center">
  Working on distributed systems, .NET or AI agents? <a href="https://www.linkedin.com/in/alan-melendez-bb3537218/">Let’s connect.</a>
</p>

<p align="center">
  <a href="https://alancuevasmelendez.com/">Portfolio</a> &nbsp; · &nbsp; <a href="mailto:alanmelendezalaan@outlook.com">Email</a> &nbsp; · &nbsp; <a href="#top">Back to top ↑</a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=AlanMelendez&amp;label=Profile+views&amp;color=0e7490&amp;style=flat-square" alt="GitHub profile views">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;height=92&amp;section=footer&amp;color=0:081426,55:13436B,100:087E89" alt="" width="100%">
</p>
