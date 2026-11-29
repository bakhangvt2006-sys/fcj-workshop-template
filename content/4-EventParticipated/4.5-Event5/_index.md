---
title: "First Cloud AI Journey: Weekly Meet Up 14/11"
date: 2026-11-14
weight: 5
chapter: false
pre: "  <b>4.5.</b>  "
---

### Event Details

* **Event:** First Cloud AI Journey: Weekly Meet Up 14/11
* **Date:** November 14, 2026
* **Presenters:** Nguyễn Lâm Anh, Trần Phương Huyền, Phúc Khang, Huỳnh An Khương, Nguyễn Quốc Bảo (members of AWS First Cloud Journey – FCJ)
* **Hosts:** AWS First Cloud Journey (FCJ) and AWS Study Group

---

### Summary of the Session

On November 14, 2026, the AWS First Cloud Journey (FCJ) community carried on its technical series with an **AWS Cloud Mastery** meetup about building agents on Amazon Bedrock. The central question was how an AI idea can grow from an early demo into an application that is safe, dependable, and ready for real users.

The meetup took place at the AWS Vietnam office in Ho Chi Minh City and brought together students and people starting out in technology. They studied the design behind **Amazon Bedrock AgentCore**. Rather than stopping at simple chatbot demos, the presenters walked through what engineering teams must handle when AI agents run inside actual businesses, putting the spotlight on **security, reliability, and the ability to scale**.

---

### Main Technical Content

#### 1\. From an AI Demo to a Production System

The opening talk was titled **"From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud."** Its message was that a chatbot that merely works is just the starting line, because running an AI agent for an enterprise demands a far broader engineering effort.

The presenters covered three main challenges:

* **Balancing performance and cost:** Keeping agent responses fast while holding down the price of model inference and infrastructure as the volume of requests rises.
* **Integration and permission control:** Letting agents reach business systems and outside services, while setting firm limits on what each agent may do and blocking any unauthorized action.
* **Observability and quality checks:** Watching how an agent reasons and which tools it calls, and judging whether its answers and actions actually meet requirements.

#### 2\. Building at Scale with Amazon Bedrock AgentCore

The presenters showed how **Amazon Bedrock AgentCore** can serve large enterprise setups with hundreds of agents, thousands of tools, hundreds of MCP servers, and over 100,000 tenants.

They introduced several key components and design ideas:

* **Authentication and authorization for incoming and outgoing calls:**

  * A reusable **Universal 5-Step Skeleton** was presented for handling secure communication via **Bedrock AgentCore Gateway** and **AgentCore Identity**.
  * Every inbound request has to be verified, for example with a JWT or IAM credentials, before an agent may use outside tools or MCP servers.
  * This gives users, agents, and connected services a well-controlled way to talk to one another.
* **Managing context and conversations with AgentCore Memory:**

  * **Short-term memory:** Keeps the messages and session data of the current exchange in a synchronous flow, so the agent remembers what is going on in the conversation.
  * **Long-term memory:** Runs an automatic extraction step that analyzes earlier interactions asynchronously and sorts the useful details into categories:

    * **Semantic:** Facts and meaningful knowledge drawn from interactions.
    * **User preferences:** Habits and preferences specific to each user.
    * **Summarization:** Condensed recaps of past conversations.
    * **Episodic:** Records of earlier tasks and experiences that can guide later decisions.
* **Production-grade AWS infrastructure:**

  * Applications can be spread over several Availability Zones (**Multi-AZ**) to improve availability and tolerance to failures.
  * Key building blocks included splitting public and private subnets, adding load balancing, setting up an orchestration layer for agents, and weaving observability through the whole system.
  * Together these practices give AI applications a sturdier base when they operate at large scale.

---

### Participation and Community Connections

* **Technical discussion and Q\&A:** Students and technology fans in Ho Chi Minh City joined in actively. Their questions dealt with practical matters such as limiting the permissions of an AI agent connected to production backends, controlling running costs, and preparing for careers in Cloud and AI.
* **Quiz to review the material:** Near the end, an interactive quiz helped lock in what had been covered. Participants revisited Gateway authorization, short-term and long-term memory in AgentCore, and Multi-AZ deployment.
* **Upcoming community events:** Before closing, the organizers announced **AWS Student Community Day Vietnam 2026**, a major upcoming event giving students more chances to learn, share ideas, and meet others in the AWS community.

---
### Some event photos
![First Cloud AI Journey: Weekly Meet Up](/images/4-EventParticipated/4.5-Event5/event5.jpg)

### What I Took Away

1. **Going further than a working prototype:** Making an AI agent ready for enterprise use takes more than adding chat features. Security through Gateway and Identity, well-organized long-term memory, and ongoing monitoring of the agent's behavior should be planned from day one.
2. **Seeing the architecture as a whole:** The session widened my view of how **Amazon Bedrock AgentCore** fits together with a Multi-AZ VPC. That pairing lays the groundwork for highly available, scalable AI systems able to handle many agents, tools, and tasks.
3. **Learning continuously through the AWS community:** Joining focused technical sessions at the AWS office gave me a chance to discover new AWS services, see how they are applied in practice, and pick up architectural insight from experienced speakers and community members.

