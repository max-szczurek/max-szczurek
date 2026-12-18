# Hi, I'm Max 👋

I'm a hands-on software architect and engineering leader in the Chicago suburbs. I've spent 18+ years building software and more than a decade leading teams. The part I still enjoy most is getting to know the people who run a business, seeing how their work fits together, and building software that helps them do it.

I like owning a system end to end, from the data model and infrastructure to the applications people use every day. That includes testing the real workflows, making problems diagnosable, and giving the people who support the software a way to recover when something goes wrong.

## A few things I’ve built

Most of my work lives in employer, client, or private product repos, so what you see here is a small sample.

At Stratus, I built connected systems for field service, manufacturing, dispatch, project management, inventory, purchasing, accounting, and reporting. We brought legacy ERP applications together and connected web dispatch and offline Android apps to the same business workflows. Dispatchers could plan technicians' routes, crews could complete jobs and track truck inventory in the field, and the shop could count raw materials and allocate labor to production jobs. The data fed back into the ERP and reporting systems.

I worked with dispatchers, technicians, shop-floor staff, project managers, and leadership as we built those workflows. I worked alongside the shop manager to barcode raw materials for cycle counting, and we added a Wi-Fi camera option because a tablet was awkward to carry in an aerial lift. I built the databases, APIs, and synchronization behind the mobile systems, along with logging, remote diagnostics, and ways to recover data from devices. Some of those applications stayed in production for more than a decade.

TAM is a platform that museums, zoos, and other cultural venues use to sell tickets, manage memberships, and run shops and dining. I built a shared interface so the existing dining app and a new WPF self-service kiosk could use the same business logic. I also worked on two-way data sync with Blackbaud Raiser’s Edge NXT, designed a mobile checkout app for venue staff along with its API and cloud infrastructure, and built a separate public API so partners could connect their software to TAM.

I've also modernized enterprise applications and connected desktop software to cloud services. I still design systems and read, review, and write production code while leading teams.

## Public repos

- 🤖 **[AgentDock](https://github.com/max-szczurek/AgentDock)** is a .NET service I built to bring Claude into the applications people already use. In a warehouse app, a buyer can open a purchase order and ask “What’s still outstanding?” AgentDock uses the page context to identify the order and calls the app’s tools through MCP to check current quantities. The app controls which records the buyer can access and can keep its own chat history.
- 🎨 **[RandomWebpage](https://github.com/max-szczurek/RandomWebpage)** ([live at cassave.ai](https://cassave.ai)) is a .NET 10 app where Claude Haiku designs a new page on every visit using a random photo and its color palette.
- 🔔 **[handbells](https://github.com/max-szczurek/handbells)** ([live](https://zealous-island-0bf9f3d10.4.azurestaticapps.net)) is a browser trainer that turns songs into falling, color-coded notes for an eight-bell handbell set.
- 🍝 **[manners-and-meatballs](https://github.com/max-szczurek/manners-and-meatballs)** ([live](https://www.mannersandmeatballs.com/)) is a series of picture-clue word puzzles, built as a static site.

## Independent products and consulting

I use a shared .NET foundation across several of my own products. It handles identity, billing, messaging, storage, communications, and AI provider integrations so each product can focus on its own workflow.

- 🔎 **[FastMatch.ai](https://fastmatch.ai)** brings job applications, document processing, configurable evaluation, and applicant review together in an AI-assisted recruiting platform.
- **Engager** brings research and outreach together in an AI-assisted workflow with durable execution, conversation history, and human approvals.
- **Summarizer** runs configurable, scheduled workflows that bring data from different sources into automated analysis and reporting.
- **CuteReceipts** connects point-of-sale systems to digital receipt storage and delivery.
- 🎮 **BeanZilla and Doodle Dawg** are Android apps I developed and published. Each exceeded 250,000 downloads. I'm also working on a cross-platform .NET MAUI modernization of BeanZilla.

My consulting work has included AI-enabled product development, application security, and engineering modernization.

## How I work with AI

I wrote much of FastMatch myself before I started using coding agents. Engager's implementation was heavily AI-assisted, and I made the architectural decisions and set the technical direction. I use the tools to help build the software, and I own how the pieces fit together and how the result is reviewed and validated.

**Stack** · C# / .NET · ASP.NET Core · Azure (Functions, Durable Functions, Container Apps, API Management, Service Bus, SignalR) · SQL Server · Android · .NET MAUI · Python · Semantic Kernel · Azure OpenAI · Claude · Gemini · GitHub Actions

**Certification** · Azure AI Engineer Associate (AI-102)

I have a degree in Human-Computer Interaction from DePaul University.

🎸 Off the clock, I rock your socks off!

📫 [LinkedIn](https://www.linkedin.com/in/max-szczurek-b211a077) · [fastmatch.ai](https://fastmatch.ai)
