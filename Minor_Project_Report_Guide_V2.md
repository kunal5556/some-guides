# MIRA Stream: Project Report Explanation and Viva Preparation Guide

**Project:** Dynamic Micro-Session Intent and Cart Abandonment Interceptor (MIRA Stream: Real-Time Behavioural Analytics and Adaptive Intervention Platform for E-Commerce)
**For:** the four students, called **stud_1**, **stud_2**, **stud_3** and **stud_4** in this guide
**Evaluation:** B.Tech. Project (BTP-1) end-semester evaluation, CSDA, NSUT East Campus
**Updated:** 10 December 2026

This guide is only about the **written report**. It explains every chapter, section, table and figure in simple words, shows which student explains which part, gives each of you a speaking guide for your part, and answers the questions a panel may ask while holding the report. The Common Core explains the whole project for all four of you. The slides are explained in a separate file, `Minor_Project_Preparation_Guide_V3.md`.

**What this guide is based on** (checked on 10 December 2026):

| Source | What it is |
|---|---|
| `MiraStream_BTP1_EndSem_Correct_Report.pdf` | The final report: 29 pages, that is, the cover, four front pages numbered i to iv, and 24 numbered pages of chapters and references. The page numbers in this guide are the ones printed at the bottom of its pages. |
| `MiraStream_BTP1_EndSem_Correct_Report.docx` | The Word file of the same report. Its page breaks can differ slightly from the PDF, depending on the program that opens it. |
| The code on GitHub | `main` branch, commit `5c7fa3a`. It is also the version deployed on Render and Vercel. |

<a id="how-to-use"></a>
## How to use this guide

**Who is who.** Write the real names next to the labels:

| Label | Explains in the report | Real name (fill in) |
|---|---|---|
| stud_1 | The front pages, the Abstract, Chapters 1 to 3 and the References: why the project exists, what others have done, and exactly what problem we set out to solve | |
| stud_2 | Sections 4.1 to 4.4, 4.6 and 4.8: how the system is built and how one batch of events becomes a decision | |
| stud_3 | Sections 4.5, 4.7 and 5.1 to 5.6: the model, the choice of action, the data and the experiments | |
| stud_4 | Sections 4.9 to 4.11, 5.7 to 5.10 and Chapter 6: storage and failures, the dashboard, deployment, performance, tests, the answers to the research questions and the conclusion | |

The labels say who **explains** each part of the report. They are not a claim about who wrote which code or which chapter.

**What is where**

1. [Part 0](#p0): how the report is divided among you, and why.
2. [Common Core](#cc): the whole project in simple words, and the general viva questions. Everyone reads all of it.
3. [Part 1](#p1): one section per student, in the order of the report. Each has **A** your sections and their pages, **B** a detailed explanation of every section, table and figure, **C** a speaking guide for explaining your part, **D** viva questions and answers, and **E** the key facts and numbers. [1.5](#r5) has the questions about the report as a whole.
4. [Appendix A](#apx-a) lists the numbers in the report, and [Appendix B](#apx-b) explains the terms from A to Z.

**Where each kind of question is answered**

- A question about **what the report says** (a section, a table, a figure, a claim, a reference) is in Part 1, under the student who explains that section.
- A question about **the report as a whole** (its structure, how the chapters connect, numbers that must agree between chapters) is in [1.5](#r5).
- A question about **the project in general** (the idea, novelty, ethics, privacy, the honest limits) is in [CC.9](#cc-9).

Numbers in square brackets, like [6], are the report's reference numbers.

<a id="contents"></a>
## Contents

- [How to use this guide](#how-to-use)
- [Part 0. Who explains which part of the report](#p0)
  - [0.1 Who is who](#p0-1)
  - [0.2 Why the report is divided this way](#p0-2)
  - [0.3 The allocation in detail](#p0-3)
- [Common Core. The whole project for all four students](#cc)
  - [CC.1 The project in one sentence](#cc-1)
  - [CC.2 The project in one minute](#cc-2)
  - [CC.3 The story of one visit](#cc-3)
  - [CC.4 The three big ideas, and the one honest point](#cc-4)
  - [CC.5 How the system works: the three paths](#cc-5)
  - [CC.6 The technologies, and why we chose each one](#cc-6)
  - [CC.7 How the four parts connect](#cc-7)
  - [CC.8 Words you must know](#cc-8)
  - [CC.9 Common viva questions (any of you may be asked)](#cc-9)
- [Part 1. Project Report Preparation](#p1)
  - [1.1 stud_1: front pages, Chapters 1 to 3 and the References](#r1)
    - [1.1.A Your sections of the report](#r1-a)
    - [1.1.B Detailed understanding of your sections](#r1-b)
    - [1.1.C How to explain your part of the report](#r1-c)
    - [1.1.D Viva questions and answers on your report sections](#r1-d)
    - [1.1.E Key facts and numbers in your sections](#r1-e)
  - [1.2 stud_2: Sections 4.1 to 4.4, 4.6 and 4.8](#r2)
    - [1.2.A Your sections of the report](#r2-a)
    - [1.2.B Detailed understanding of your sections](#r2-b)
    - [1.2.C How to explain your part of the report](#r2-c)
    - [1.2.D Viva questions and answers on your report sections](#r2-d)
    - [1.2.E Key facts and numbers in your sections](#r2-e)
  - [1.3 stud_3: Sections 4.5, 4.7 and 5.1 to 5.6](#r3)
    - [1.3.A Your sections of the report](#r3-a)
    - [1.3.B Detailed understanding of your sections](#r3-b)
    - [1.3.C How to explain your part of the report](#r3-c)
    - [1.3.D Viva questions and answers on your report sections](#r3-d)
    - [1.3.E Key facts and numbers in your sections](#r3-e)
  - [1.4 stud_4: Sections 4.9 to 4.11, 5.7 to 5.10 and Chapter 6](#r4)
    - [1.4.A Your sections of the report](#r4-a)
    - [1.4.B Detailed understanding of your sections](#r4-b)
    - [1.4.C How to explain your part of the report](#r4-c)
    - [1.4.D Viva questions and answers on your report sections](#r4-d)
    - [1.4.E Key facts and numbers in your sections](#r4-e)
  - [1.5 Report-wide questions (any of you may be asked)](#r5)
    - [1.5.A Questions about the report's structure and format](#r5-a)
    - [1.5.B Questions that link one chapter to another](#r5-b)
    - [1.5.C Consistency and "gotcha" questions about the report](#r5-c)
- [Appendices (shared by everyone)](#apx)
  - [Appendix A. Numbers in the report](#apx-a)
  - [Appendix B. Glossary (A to Z)](#apx-b)

---

<a id="p0"></a>
## Part 0. Who explains which part of the report

<a id="p0-1"></a>
### 0.1 Who is who

| | stud_1 | stud_2 | stud_3 | stud_4 |
|---|---|---|---|---|
| **Role** | Problem, research and the big picture | The live system and the decision engine | The model, the data and the experiments | Running it for real, and the conclusions |
| **Main question they answer** | *Why* this project, what others did, what exactly we set out to do | *How* one shopper's click becomes a decision in a few milliseconds | *Does it work?* How good the model is and what the experiments showed | *Does it hold up in practice?* Speed, failures, deployment, tests, limits, future work |
| **Report** | Front pages, Abstract, Chapters 1, 2 and 3, References | Sections 4.1, 4.2, 4.3, 4.4, 4.6, 4.8 | Sections 4.5, 4.7, 5.1 to 5.6 | Sections 4.9, 4.10, 4.11, 5.7 to 5.10, Chapter 6 |
| **Report pages** | front pages i to iv, pages 1 to 7, 23 to 24 | pages 8 to 13 | pages 10 to 12, 15 to 19 | pages 13 to 14, 19 to 22 |

<a id="p0-2"></a>
### 0.2 Why the report is divided this way

The split is **not** four equal slices of pages. It follows the way the project itself is built and the order in which the report tells its story.

1. **The report tells one story in four steps.** *Why* (stud_1: Chapters 1 to 3) → *how it works* (stud_2: most of Chapter 4) → *does it work* (stud_3: the model, the choice of action and Sections 5.1 to 5.6) → *does it hold up for real, and what next* (stud_4: Sections 4.9 to 4.11, 5.7 to 5.10 and Chapter 6). Each step needs the one before it. The model results cannot be judged before knowing what the model is for, and the experiments cannot be judged before knowing what the policy does.
2. **The load is balanced by difficulty, not by page count.**
   - stud_1 owns three chapters that are mostly about ideas and literature, plus the front pages and all 42 references.
   - stud_2 and stud_3 own the densest sections, which attract the hardest questions (architecture and policy for stud_2, statistics and machine learning for stud_3).
   - stud_4 owns the sections that show the system working in practice, the answers to the research questions and the conclusion.
3. **Topic dependencies decided the borders.**
   - The **25 features** sit with stud_2 (Section 4.4), because they are computed from the live session state that stud_2 explains. stud_3 uses them as model inputs.
   - **Training and serving the model** (Section 4.5) sits with stud_3, because it belongs with the model results. stud_2 only needs to know that the API calls the model with a 50 ms limit and a fallback.
   - **Choosing the action** (Section 4.7) sits with stud_3, because the learning mode is a statistical method (weights, a switching rule) and its results are in Section 5.6. Section 4.6 (stud_2) says which actions are possible at a given moment; Section 4.7 says how one of them is chosen.
   - **Background storage and failure handling** (Section 4.9) sits with stud_4, because it belongs with reliability, testing and deployment. stud_2 only needs to know that the API publishes everything to NATS and never waits for the database.

**Shared concepts.** A few ideas belong to everyone, and every student must be able to explain them in two sentences: the story of one visit ([CC.3](#cc-3)), the 25 features in their seven groups, the thresholds 0.65 / 0.70 / 0.80, the 14 actions by band, the 10% holdout group, and the honest limit that all our store data is simulated.

<a id="p0-3"></a>
### 0.3 The allocation in detail

| Topic | Report section (owner) |
|---|---|
| Cover, declaration, certificate, abstract, contents | stud_1 |
| Background, motivation, objectives, scope | Ch. 1.1 to 1.4 (stud_1) |
| Progress since the mid-term | 1.5, Table 1.1 (stud_1) |
| Literature survey and research gap | Ch. 2, Table 2.1 (stud_1) |
| Problem definition, targets, constraints, research questions | Ch. 3, Table 3.1 (stud_1) |
| System overview and architecture | 4.1, Figure 4.1 (stud_2) |
| SDK and event collection | 4.2 (stud_2) |
| The fast path for one batch | 4.3, Figure 4.2 (stud_2) |
| Session state and the 25 features | 4.4, Table 4.1 (stud_2) |
| Model training, ONNX, 50 ms limit, fallback, a store's own model | 4.5 (stud_3) |
| Policy: gates, bands, exit intent, holdout, demo mode, 14 actions | 4.6, Table 4.2 (stud_2) |
| Choosing the action: rules, random test, learning mode | 4.7 (stud_3) |
| Shop back end, coupons, saved carts, other stores, webhooks | 4.8 (stud_2) |
| Background storage, failures, sweeper | 4.9 (stud_4) |
| Admin dashboard and monitoring | 4.10, Figure 4.3 (stud_4) |
| Docker, free deployment, production checks | 4.11 (stud_4) |
| Simulator, personas, dataset | 5.1, Table 5.1 (stud_3) |
| Model comparison | 5.2, Table 5.2 (stud_3) |
| Calibration and the threshold study | 5.3, Figure 5.1 (stud_3) |
| Holdout experiment, model against rules | 5.4, Table 5.3 (stud_3) |
| REES46 and a model per store | 5.5, Table 5.4 (stud_3) |
| Policy experiments | 5.6, Table 5.5 (stud_3) |
| Load test and system performance | 5.7, Table 5.6 (stud_4) |
| Live deployment checks | 5.8 (stud_4) |
| Testing | 5.9, Table 5.7 (stud_4) |
| Answers to the research questions, threats to validity | 5.10 (stud_4) |
| Conclusion and future work | Ch. 6 (stud_4) |
| References | References (stud_1) |

---

<a id="cc"></a>
## Common Core. The whole project for all four students

Every student reads all of this section, whatever their role. It is the knowledge you need so that you are never completely dependent on a teammate. If a professor asks you something outside your part, the answer usually starts from here.

<a id="cc-1"></a>
### CC.1 The project in one sentence

> MIRA Stream watches what a shopper does on an online store **while they are shopping**, estimates the chance that they will **leave without buying**, and only when it makes sense, shows them **one small, useful action**, such as a delivery date, a free-shipping add-on or an offer of help. All of this happens in a few milliseconds.

<a id="cc-2"></a>
### CC.2 The project in one minute

Every student should be able to say this when someone asks "So what is your project?".

> About 70% of online shopping carts are abandoned. But many people use the cart only to save items or compare prices, so giving everyone a discount pop-up wastes money and annoys people. Stores usually react only after the visit, with an e-mail, and that works only for customers who have an account.
>
> We built a system that acts **during** the visit. A small script in the store sends the shopper's actions to our Go server. For every batch of actions, the server updates the session, calculates 25 behaviour features and asks a machine learning model for a risk score. A policy then decides whether to show one of 14 short actions, like a delivery date, a free-shipping add-on, a single-use coupon or the store's help chat, or to show nothing. A store can pick the action with fixed rules, with a random test, or with a learning mode that starts from the rules. To check whether the actions help, 10% of sessions are kept as a control group that never sees them. Other stores can join with one script tag and their own key, settings and model.
>
> We had no real store data, so we wrote a simulator with five types of shoppers. With it we trained the model, chose the thresholds and ran planned experiments. We also trained a base model on 40,000 real sessions from the public REES46 dataset. The system answers in about 3 to 5 ms at p95 under load, and it runs on free cloud services. Because our store data is simulated, our results show that the system and our measurements work. They do not show how real customers would react.

<a id="cc-3"></a>
### CC.3 The story of one visit

Follow one shopper through the system. Once you understand this table, you understand the project. The last column says where the report explains that step, and who explains it.

| Step | What the shopper does | What happens inside MIRA Stream | Where the report explains it |
|---|---|---|---|
| 1 | Opens the store | The SDK (our small JavaScript library in the store) asks the API for a **session token**. The request carries the store's public **site key**, and the API checks that the page comes from one of that store's allowed addresses. 10% of new sessions are secretly put in the **holdout** group, and the session is given a model version (the store's model, or a "challenger" model that is being tested). | Section 4.3 (stud_2) |
| 2 | Looks at three products | The SDK records events like PAGE_VIEW, PRODUCT_VIEW and PRODUCT_CLICK. It sends them in a **batch** every 5 seconds, or as soon as 10 are waiting. | Section 4.2 (stud_2) |
| 3 | (in the background) | For each batch the Go API checks the token and the limits, removes duplicate events and updates the **session state** in Valkey (fast in-memory storage). If the batch has a "model event", it calculates the **25 features** and gets one **risk score** from the model. No action yet: the policy waits for at least 5 activity events. | Sections 4.3 and 4.4 (stud_2); Section 4.5 (stud_3) |
| 4 | Adds a product to the cart | ADD_TO_CART. Features like `cart_items` and `cart_value` change. The cart is still below the free-shipping amount of Rs. 999. | Section 4.4 (stud_2) |
| 5 | Opens the checkout, then moves the mouse up towards the tab bar, as if to close the tab | CHECKOUT_START, then **EXIT_INTENT**: the mouse left the window at the top. (A shopper who just stops for 30 seconds sends **IDLE** instead.) Both are model events, so the session is scored again. | Section 4.2 (stud_2) |
| 6 | (in the background) | Suppose the score is 0.62, just below the lowest band (0.65). But this is an exit intent with items in the cart, so the policy raises the band to **high**. The limits are fine, so it lists the actions that are possible right now, in a fixed order. With **fixed rules** it takes the first one, here the offer of the store's **help chat**, because the shopper is in the checkout. The answer goes back **in the same response**. | Section 4.6 (stud_2); Section 4.7 (stud_3) |
| 7 | Sees the offer | A high-band action appears as a **dialog** in the middle of the page. A low or medium one would be a small **card** in a corner. If this session is in the holdout group, the decision is saved but **nothing is shown**. | Section 4.6 (stud_2) |
| 8 | Clicks it or closes it | INTERVENTION_CLICKED or INTERVENTION_DISMISSED is saved. An action the shopper has already seen or dismissed is not shown again in this session. | Section 4.6 (stud_2) |
| 9 | Buys, or leaves | An order goes through our API in one database transaction, and PURCHASE marks the session **converted** at once. Otherwise a background job (the **sweeper**) marks it **abandoned** after 30 minutes without activity, or 2 minutes after the tab closes. If the store asked for it, its own server is told through a signed **webhook** (for example, "a session with a cart was abandoned"). | Section 4.8 (stud_2: orders, webhooks); Section 4.9 (stud_4: sweeper) |
| 10 | (always, in the background) | Every event, prediction and decision is published to **NATS**. A worker writes it to **PostgreSQL**. The shopper never waits for the database. Each decision also stores which actions were possible and the probability of the one chosen. | Section 4.9 (stud_4) |
| 11 | (offline, later) | From the stored sessions (and the REES46 data) we build datasets, train models and export them to **ONNX** files. A store's own model is uploaded through the admin page and made active, or tested as a challenger on a share of new sessions. | Sections 4.5 and 5.5 (stud_3) |

<a id="cc-4"></a>
### CC.4 The three big ideas, and the one honest point

1. **Predict.** A model gives a risk score in well under a millisecond, and its scores are **calibrated**: a score of 0.7 really means about 70% of such sessions end without a purchase.
2. **Decide.** A **policy** with three risk bands, strict limits and **14 actions**, each with its own condition, decides what to show. It is allowed to show **nothing**. The store chooses how one action is picked: **fixed rules**, a **random test** or a **learning mode**.
3. **Measure.** A **holdout group** and experiments planned in advance tell us whether the actions change anything. Every decision also logs the probability of its choice, so other ways of choosing can be checked later on the same logs.

**The honest point that every student must always remember:** all our store data comes from our own simulator. Real shoppers enter only through the public REES46 dataset. Our results prove that the system and our way of measuring work. They do not prove a real business effect. If a professor pushes on this, agree calmly. It is written in the report itself: in the abstract, in Sections 1.4, 2.7, 3.3, 5.1 and 5.10, and in the conclusion.

<a id="cc-5"></a>
### CC.5 How the system works: the three paths

It helps to think of MIRA Stream as three paths that run at different speeds.

**1. The live path (milliseconds, while the shopper waits)**

Browser → Go API → back to the browser.

- The SDK in the store page collects events and sends them in batches.
- The Go API checks the request, drops duplicates, updates the session state in **Valkey**, calculates the **25 features**, asks the **ONNX model** for a risk score (at most 50 ms, otherwise a rule-based fallback), runs the **policy** and sends the answer back in the **same response**.
- The rule for this path: it touches only memory, Valkey and the model. **It never waits for the database.**
- Typical time: about 3 to 5 ms inside the server at p95 under load.

**2. The background path (seconds, the shopper never notices)**

Go API → NATS → worker → PostgreSQL.

- Every event, session change, prediction and decision is published as a message on **NATS**.
- A persistence worker writes these messages to **PostgreSQL**, the permanent database.
- A **sweeper** closes finished sessions as converted or abandoned.
- Webhooks to other stores go out from an **outbox** table.

**3. The offline path (hours or days, done by us)**

Simulator and data → Python training → ONNX file → uploaded into the API.

- The **simulator** creates shoppers of five types who use the real API.
- From the stored sessions (and from the REES46 dataset) we build training rows, train three kinds of model, check them and export the best one to **ONNX**.
- A store's own model can be fine-tuned and uploaded through the admin API.

Why this split matters: the shopper only ever waits for path 1, so we made path 1 as short as possible. Everything slow (database writes, training) is moved to paths 2 and 3.

<a id="cc-6"></a>
### CC.6 The technologies, and why we chose each one

| Technology | What it is, in simple words | Why we chose it | Where it runs |
|---|---|---|---|
| **Next.js 16, React 19, Tailwind CSS 4** | A React framework for websites, a UI library and a CSS toolkit | One app holds both the demo store and the admin dashboard, and it deploys easily on Vercel's free plan | Vercel |
| **MIRA SDK / mira.js** | Our own small JavaScript library that records and sends events | We needed batching, retries, compression and an offline queue. mira.js is the same code as one file that any store can add with a script tag | In the shopper's browser |
| **Go 1.26 with Gin** | A compiled, fast programming language, and a web framework for it | Fast, little memory, lightweight threads (goroutines) for many requests at once. That matters on a free server with 0.15 of a CPU and 512 MB of memory. ONNX Runtime can be used from Go | Render (Docker container, Singapore) |
| **Valkey** (Upstash Redis in the cloud) | An open-source in-memory data store that works like Redis | Reading and writing take well under a millisecond, so the live session state, duplicate checks and rate limits are fast | Docker locally; Upstash in the cloud |
| **NATS** (core NATS; Synadia Cloud) | A light message system (publish and subscribe) | Lets the API hand data to a background worker in microseconds. Much lighter than Kafka, and has a free managed plan | Docker locally; Synadia Cloud |
| **PostgreSQL** (Neon in the cloud) | A relational database | The permanent record of sessions, events, predictions, decisions, orders, coupons, sites and models | Docker locally; Neon |
| **ONNX and ONNX Runtime 1.29** | A standard file format for ML models, and a fast engine that runs such files from many languages | We train in Python but serve in Go. ONNX is the bridge. Predictions take microseconds | Inside the Go API |
| **Python: pandas, scikit-learn, XGBoost** | Data handling, classic ML library, boosted trees library | Standard, well-documented tools for tabular data | Our laptops (offline) |
| **Docker and Docker Compose** | Packs an app with everything it needs; Compose starts several containers together | The same setup runs on any laptop and in the cloud. One Compose file starts the whole stack | Local and Render |
| **k6** | A load-testing tool that pretends to be many users | To measure p95 latency under load against our targets | Local / Docker |
| **Playwright** | A tool that drives a real browser for end-to-end tests | To test the store, the actions, offline delivery and mira.js like a real user | Local and against the live site |
| **Prometheus and Grafana** | Metrics collector and dashboard tool | To watch latency percentiles, the fallback rate and the NATS backlog | Docker Compose stack |
| **Mailpit** | A fake e-mail server for testing | To see the saved-cart e-mails without sending real e-mail | Docker Compose stack |

All of them are open source, and the five cloud services are used on free plans.

<a id="cc-7"></a>
### CC.7 How the four parts connect

These are the points where one student's part depends on another's. Know the ones that touch your part, so you can explain the link without waiting for a teammate.

| Link | From | To | What passes between them |
|---|---|---|---|
| The goal and the targets | stud_1 (Ch. 3: 100 ms, 20 ms, RQ1 to RQ6) | stud_3 and stud_4 (Ch. 5) | stud_3 answers RQ1 to RQ5 with the model and experiments; stud_4 answers RQ6 with the load test and sums up all six in 5.10 |
| The 25 features | stud_2 (4.4, computed in Go from the session state) | stud_3 (4.5, the model's inputs, computed in Python for training) | The parity test proves both give the same numbers |
| The risk score | stud_3 (the model, 50 ms limit, rules-v1 fallback) | stud_2 (the policy compares it with the thresholds) | A probability between 0 and 1, plus whether the fallback was used |
| The thresholds 0.65 / 0.70 / 0.80 | stud_3 (5.3, the threshold study) | stud_2 (4.6, the policy's bands) | The policy uses the bands that the study chose |
| The possible actions and their probabilities | stud_2 (4.6, which actions are possible) | stud_3 (4.7, which one is chosen, and its logged probability) | Every decision logs the possible actions, the choice and its probability; stud_3's experiments and replays use these logs |
| The holdout group | stud_2 (4.6, 10% of sessions never see an action) | stud_3 (5.4, the holdout experiment) | A fair comparison group |
| Speed of the live path | stud_2 (4.3, the fast path) | stud_4 (5.7, the load test) | p95 latency of the events API |
| Storage in the background | stud_2 (the API publishes to NATS) | stud_4 (4.9, the worker writes to PostgreSQL) | Messages on four NATS subjects |
| Figure 4.3: a card and its decision log | stud_2 (SDK, policy) and stud_3 (score) | stud_4 (4.10, the admin dashboard) | What a shown action and the decision log of its session look like |
| The limits | stud_3 (simulated effects, per-persona AUC) | stud_4 (5.10 and Chapter 6) | The honest limits in the conclusion |

<a id="cc-8"></a>
### CC.8 Words you must know

The full glossary is in [Appendix B](#apx-b). These are the most important words.

- **Session:** one visit by one anonymous shopper, from opening the site until they buy or leave.
- **Event:** one action, with a time, for example "viewed product 12". There are 17 event types.
- **Batch:** a group of up to 50 events sent together in one request.
- **SDK:** our small JavaScript library inside the store pages. It records events and sends them. Another store can use the same code as one file, **mira.js**.
- **API:** our Go server. It receives the batches and answers them.
- **Feature:** a number that describes the session so far, for example "searches per minute". We use 25.
- **Risk score:** the model's probability (0 to 1) that the session will end **without** a purchase.
- **Threshold / risk band:** cut-off scores. Below 0.65 nothing is shown. 0.65 to 0.70 is low, 0.70 to 0.80 medium, 0.80 and above high.
- **Exit intent:** the mouse leaves the window at the top, or the tab is hidden. The SDK sends EXIT_INTENT, and the policy raises the band.
- **Intervention or action:** one short thing shown to the shopper. There are 14, from a cart reminder or a delivery date to a single-use coupon or the store's help chat.
- **Policy:** the rules that decide whether to show an action, and which one.
- **Selection mode:** how one action is picked when several are possible: fixed rules, a random test or the learning mode.
- **Holdout group:** randomly chosen sessions for which the system makes its decision but never shows it. They are the fair comparison group.
- **Conversion / abandonment:** the session ends with a purchase / without a purchase.
- **Site:** a store that uses MIRA, with its own key, settings and, if it wants, its own model. Our demo store is one site.
- **p95:** 95 out of 100 requests are faster than this time.
- **Persona:** a type of simulated shopper. We have five.
- **REES46:** a public dataset of real shoppers' views, carts and purchases from a large online store.

<a id="cc-9"></a>
### CC.9 Common viva questions (any of you may be asked)

These questions are about the project as a whole. Each answer has a "best person to add details" note, but **every** student should be able to give the short answer.

#### About the idea

**Q: In one line, what is new in your project?**
A: An end-to-end, open system that predicts cart abandonment **during** the visit within a strict time budget, decides with a readable policy that can also stay quiet, picks one of 14 real actions, and measures its own effect with a holdout group and logged probabilities. We combined known methods. We did not invent a new algorithm. *(Details: stud_1.)*

**Q: Who would use this?**
A: Any online store that wants to help hesitating shoppers without disturbing everyone. The store adds mira.js with its site key, chooses its actions and links on the Settings page, and can send its product feed and receive webhooks. The API does the rest. *(Details: stud_2.)*

**Q: Isn't this manipulating customers? Is it ethical?**
A: We designed against that. Most actions are useful information or help: a delivery date, the free-shipping progress, a help chat, saving the cart. "Low stock" and "social proof" use only real numbers from the store, never invented ones. Coupons are small, single-use and limited per shopper and per day. There are strict limits: at most 2 actions per visit, 60 seconds apart, none before 5 events, none when leaving, and never the same action twice. The system is also allowed to show nothing. A real store would need a clear privacy notice as well. *(Details: stud_2.)*

**Q: What about privacy?**
A: The store collects no personal data by default. A session is only a random ID and a short-lived token (4 hours), and there are no accounts. An e-mail address is asked for only if the shopper chooses to get a saved cart by e-mail. Secrets are kept in the hosting providers' settings, never in the code, and the checks of the code found no committed secrets. *(Details: stud_4.)*

**Q: Why is it called "MIRA Stream"?**
A: "Stream" because the shopper's actions reach the server as a continuous stream of events and are handled as they arrive. None of our documents spell out "MIRA".

**Q: The notice says "Car Abandonment". Which is right?**
A: "Cart" is right: putting things in an online shopping cart and leaving without paying. "Car" is a typing mistake in the notice. Our report uses "Cart" everywhere, including the title on the cover.

#### About the data and the honesty of the results

**Q: Isn't the whole evaluation circular? You built the simulator and then measured it.**
A: The model and the experiment results describe our simulator, not real shoppers, and we say this in the report. What the simulation does prove is that the engineering works (latency, reliability, correct features, no lost events) and that our measurement methods recover a known effect correctly: we measured +6.6 points when the simulator's own log says the true effect was +6.8. It is like testing a thermometer in water whose temperature you already know. *(Details: stud_3.)*

**Q: Why did you not use real users?**
A: We had no real store and no real traffic within the semester, and collecting real user data needs consent and care with privacy. So we used the public REES46 dataset for real shoppers, and a pilot with volunteers is the first item of our future work. *(Details: stud_3 for REES46, stud_4 for future work.)*

**Q: Your ROC-AUC is only 0.67. Why should we believe this works?**
A: We do not claim high accuracy. The value of the project is the complete, working system and an honest evaluation. The model is moderately better than chance (a random guess gets 0.5), it is well calibrated (ECE 0.035), and in the planned experiment it reached 78% of the planned leavers, against 20% for the simple rules. On real data, the features and the model would need to be checked again. *(Details: stud_3.)*

**Q: If the outcome inside a persona is random, isn't your model just a persona classifier?**
A: Mostly, yes, and we report that ourselves (report, Section 5.2). It is a property of our simulator: inside a persona, whether the shopper buys is decided at random. With real shoppers, behaviour inside a type would probably carry more signal, but we cannot prove that without real data. *(Details: stud_3.)*

**Q: You chose the click and purchase probabilities yourselves. So the result is whatever you wanted?**
A: The size of the effects, yes. That is exactly why we do not report them as a business result. What we tested is whether the system and the analysis **find** the effect correctly (6.6 measured against 6.8 true, with a design fixed in advance), and how the selection modes behave when the best action depends on the shopper. *(Details: stud_3.)*

**Q: Your learning mode only won after 54,000 decisions. Isn't it useless?**
A: For a small store, yes, and we say so: a small store should keep the fixed rules. For a large store with hundreds of thousands of decisions, it pays back. The honest finding is that purchases alone teach slowly, which is why faster learning signals are in our future work. *(Details: stud_3.)*

**Q: Your REES46 model was close to chance on your store. Why include it?**
A: Because a new store has no data at all, and a base model is the usual way to start (transfer learning [41]). Our study shows when it helps (below about 1,500 sessions) and when it does not, and the pipeline automatically keeps whichever model is better. The negative part of the result is also useful: a model from a very different shop does not transfer on its own. *(Details: stud_3.)*

**Q: Isn't demo mode just a way to make the demo look good?**
A: It makes an action appear in a short visit, which is all a live demo can show. It is a clearly labelled setting that is off unless someone switches it on, and every number in the report comes from the normal settings with the holdout group. *(Details: stud_4.)*

#### About the team and the work

**Q: Who did what?**
A: Each person names their real main parts in one sentence. Do not claim work you did not do. It is fine to say "I explain this part of the report; it was built mainly by [name], and I worked on [your part]".

**Q: What was the hardest part?**
A: The report names the real difficulties: keeping the features the same in two languages, handling failures, choosing thresholds and measuring effects honestly. Concrete examples are the ONNX threads wasting CPU in Docker (2.7 CPU cores, Section 5.7), requests becoming slow while Valkey was down (Section 4.9), finding out that a bandit needs far more data than we expected (Section 5.6), the broken ONNX Runtime download that we replaced with Microsoft's official wheel and a SHA-256 check (Section 4.11), and the cold start on the free plan (Section 5.8). Each of you should also be ready to describe the hardest part of **your own** work.

**Q: What would you do differently if you started again?**
A: Plan the experiments and the calibration check from the start, instead of after the mid-term, and look for a way to collect at least a small amount of real user data earlier. (Change this to your own honest answer.)

**Q: What did you learn from this project?**
A: The main lesson in our conclusion: most of the work in a real-time machine learning system is **not in the model**. It is in keeping the features the same in two languages, handling failures, choosing thresholds and measuring effects honestly. Each of you should add one personal lesson from your own part.

**Q: Is the project finished? What would BTP-2 be?**
A: The system is complete and deployed, but one thing is open: testing with real shoppers. BTP-2 would start with the future-work list: a pilot with real users, with the store's model fine-tuned from the REES46 base, then uplift modelling and faster learning signals once there is enough real data. *(Details: stud_4.)*

---

<a id="p1"></a>
## Part 1. Project Report Preparation

This part is **only about the written report**. It explains what each chapter says, why it is written that way, how to explain it to the panel, and which questions the panel may ask while holding the report. Each student's section has five parts: **A** your sections and their pages, **B** a detailed explanation of each section, table and figure, **C** a speaking guide, **D** viva questions and answers, and **E** the key facts and numbers.

<a id="r1"></a>
### 1.1 stud_1: front pages, Chapters 1 to 3 and the References

<a id="r1-a"></a>
#### 1.1.A Your sections of the report

| Part | Pages | Contents |
|---|---|---|
| Cover, Candidates' Declaration, Certificate, Abstract, Table of Contents | cover, front pages i to iv | Who we are, what the report claims, the whole project in two paragraphs |
| Chapter 1, Introduction | 1 to 2 | 1.1 Background, 1.2 Motivation, 1.3 Objectives, 1.4 Scope, 1.5 Progress since the mid-term (Table 1.1) |
| Chapter 2, Literature Survey | 3 to 5 | 2.1 to 2.7, the papers in eight areas; 2.8 the summary and the research gap (Table 2.1) |
| Chapter 3, Problem Statement | 6 to 7 | 3.1 Problem definition, 3.2 Requirements and targets (Table 3.1), 3.3 Constraints and assumptions, 3.4 Research questions |
| References | 23 to 24 | All 42 references, IEEE style |

<a id="r1-b"></a>
#### 1.1.B Detailed understanding of your sections

##### The front pages

- **Cover page.** The cover gives the project type (BTP-1), "END TERM REPORT", the course code CBCPC702, the registered title, the logo, the four students with roll numbers, the supervisor Dr. Ram Shringar Raw (Professor), CSDA Semester 7, the department and the university with its address. The title uses **"Cart"**, not "Car" (the notice has a typing mistake).
- **Candidates' Declaration** (page i). We declare that the work is our own, that we cited every idea, result, software or text we used from others, and that it was not submitted for any other degree. The four of us sign here, with the place (New Delhi) and the date. *Why it matters:* it is a formal promise of originality. If a professor asks about plagiarism, point to this page and to the similarity check.
- **Certificate** (page ii). The supervisor, Dr. Ram Shringar Raw (Professor, Department of Computer Science and Engineering, NSUT East Campus), certifies that the report is a record of our project work under their supervision. The supervisor signs here.
- **Abstract** (page iii). The whole project in two paragraphs, then keywords. If you read only one page, read this one. It says, in order:
  1. The problem: shoppers leave carts; stores learn too late; reminder e-mails work only for account holders.
  2. What we built: a browser SDK sends events to a Go API in batches; for every batch the API updates the session in Valkey, calculates 25 features and uses an ONNX model to estimate the risk; a policy decides whether to show one of 14 short messages or to stay quiet; a store can choose the message with fixed rules, a random test or a learning mode; many stores can use the system with their own key, settings, signed webhooks and model; all data goes to PostgreSQL in the background through NATS.
  3. How we tested it: a simulator with five types of shoppers, because we had no real store.
  4. The results: random forest test ROC-AUC 0.670, PR-AUC 0.725, ECE 0.035; a planned experiment with 5,000 sessions measured +6.6 points (p < 0.001), close to the built-in effect; a base model on 40,000 REES46 sessions helped only while the store had fewer than about 1,500 sessions; on the same 10,000 shoppers the fixed rules added 3.35 purchases per 100 treated sessions, a random test 2.06 and Thompson sampling 2.43 to 2.68, and the learning mode beat the rules by 0.27 (p = 0.002) only after random tests of about 54,000 decisions; the events API stayed below 7 ms at p95 under load; everything runs on free cloud plans.
  5. The honest limit: the results show that the system and our way of measuring work; they do not tell us what real customers would do.
  6. Keywords: cart abandonment, clickstream, real-time prediction, ONNX Runtime, model calibration, intervention policy, holdout experiment, multi-armed bandit, transfer learning.
- **Table of Contents** (page iv). Chapters 1 to 6 with their sections, and the References, each with its page number.

##### Chapter 1. Introduction (pages 1 to 2)

**1.1 Background.** Every small action of an online shopper can be recorded: opening the home page, searching, comparing, adding to the cart and, very often, just closing the tab. Most stores look at this data later, in daily reports or in reminder e-mails to customers who have an account. Anonymous visitors are simply lost, because by the time anyone looks, they have left.

- The size of the problem: the Baymard Institute combined 50 studies, and the average cart abandonment rate is **a little over 70%** [1]. Out of 10 people who add something to the cart, about 7 leave without paying.
- The twist: **not every abandoned cart is a lost sale.** Kukar-Kinney and Close found that many shoppers use the cart to save products for later, to compare prices or just while browsing [2].
- So a discount pop-up for everyone is a bad idea. It gives money to people who would have bought anyway and irritates people who were only looking.
- What a store really needs: a way to judge, **during the visit**, how likely **this** session is to end without a purchase, and to step in only when a small nudge has a fair chance of helping. That is the system we built and tested.

**1.2 Motivation.** Three things shaped how we approached the project.

1. **Help is useful only while the shopper is on the page.** So the time from a click to a decision must be very short. We set two targets: below **100 ms at the 95th percentile (p95)** for the events API, and below **20 ms** for the model itself.
   - *Why p95 and not the average?* p95 means 95 out of 100 requests are faster. A few slow requests are what make a website feel slow, and the average hides them [24].
   - *Why 100 ms?* About a tenth of a second is the usual limit for something to feel instant to a person. The model gets only a small part of that budget.
2. **Every message costs attention.** The system must also know **when to stay quiet**, and we need a **fair way to check** whether messages change anything at all. This is where the holdout group and the experiments come from.
3. **We wanted to build a complete ML system ourselves.** Not just a model in a notebook, but everything from collecting events in the browser to serving the model inside an API and showing its decision on the screen.

**1.3 Objectives.** The six objectives, and where each one is delivered:

| # | Objective (simplified) | Delivered in |
|---|---|---|
| 1 | A demo store (catalogue, product and compare pages, cart, checkout through the API) and a browser SDK that sends events in compressed batches without losing them | Sections 4.2, 4.8; tests in 5.9 |
| 2 | A Go API that checks events, keeps the live state of every session in Valkey and saves all data to PostgreSQL in the background using NATS | Sections 4.3, 4.4, 4.9 |
| 3 | 25 behaviour features defined once and calculated in exactly the same way in Go (serving) and Python (training) | Section 4.4, Table 4.1, the parity test |
| 4 | Three classifiers compared; the best one served through ONNX Runtime with a time limit and a rule-based fallback; calibration checked; each store can train its own model starting from real shopper data | Sections 4.5, 5.2, 5.3, 5.5 |
| 5 | A policy with 14 retention actions, risk bands, limits on how often a shopper is disturbed and a holdout group; the action chosen by fixed rules, a random test or a learning mode | Sections 4.6, 4.7 |
| 6 | Measure the effect with planned experiments, measure latency under load, deploy on free cloud services | Sections 5.4, 5.6, 5.7, 5.8 |

**1.4 Scope.** What is in, and what is left out on purpose:

- **In:** anonymous shoppers only. Our demo store has **40 products in five categories**, a **simulated payment step** and **no customer accounts**. Other stores can join with a one-line script. There are 14 actions, from a cart reminder or a delivery date to a single-use coupon or the store's help chat.
- **Data:** we had no real store, so the store's traffic comes from our own simulator, which uses the real API. Real shopper data enters only through the public REES46 dataset.
- **Left out on purpose:** uplift models per shopper, sequence models, and running the model inside the browser. They come back as future work in Chapter 6.
  - *Why leave out uplift models?* They need a lot of treated and untreated data to estimate the effect for each person; we first needed a working system and a holdout group to collect such data.
  - *Why no sequence models?* Our features are tabular and our data is small and mostly simulated; tree models are fast and easy to serve. Sequence models are worth trying only if the gain is worth the extra inference time.
  - *Why not run the model in the browser?* The decision also needs server-side facts (the session state, the store's catalogue, the limits and the holdout assignment), and the server is where we can log every decision for measurement.

**1.5 Progress since the mid-term evaluation.** At the mid-term all the modules worked on one laptop, but nothing was deployed and the policy could show only **four kinds of message**. Table 1.1 (page 2) lists what we did in the second half of the semester and **how we checked each item**:

| Area | What we did | How we checked it |
|---|---|---|
| Data and model | The simulator logs each persona and planned outcome; a 3,000-session dataset; the model retrained without class weights; thresholds chosen from 37 sets | Test ROC-AUC 0.670, ECE 0.035, Youden J 0.303 → 0.399 |
| Experiment | A planned holdout experiment with 5,000 sessions, also run with the fallback rules only | Section 5.4 |
| Retention actions | 14 actions with their own conditions, exit intent, orders and coupons through the API, saved carts, delivery dates and a help chat | Unit, integration and end-to-end tests |
| Many stores | Sites with public keys, allowed origins, settings, product feeds, signed webhooks and the mira.js script | Integration test with a partner site |
| Choosing the action | Fixed rules, random test and learning mode, with the probability of every choice logged | Policy experiments (Section 5.6) |
| Real data | REES46 base model, fine-tuning and calibration per store, model upload and challenger tests | Data-scarcity study (Section 5.5) |
| Bugs, build, security | Bugs found in testing fixed (for example ONNX Runtime threads using CPU while idle); the broken ONNX Runtime download replaced; govulncheck and npm audit | New tests; no known vulnerabilities |
| Deployment | Five free plans: Vercel, Render, Neon, Upstash and Synadia Cloud | Live checks (Section 5.8) |

Why the third column matters: a professor's first question about any claim is "how do you know?". The table answers it for every row and points to the section with the evidence.

##### Chapter 2. Literature Survey (pages 3 to 5)

The chapter goes through the topics **in the order in which they appear in our system**: shopper behaviour → predicting intent → classifiers → calibration and thresholds → serving → measuring and choosing actions → simulators and real data. Knowing this order helps you remember it.

**2.1 Shopper behaviour and cart abandonment** [2], [3], [4]

- **Kukar-Kinney and Close [2]:** shoppers often use the cart to keep items while researching or planning a later purchase. Worry about the total cost and hope for a lower price are other reasons for leaving. *Lesson:* a full cart on its own is **weak evidence** that a shopper needs help.
- **Moe [3]:** store visits can be grouped by how people move through the site into **buying, browsing, searching and knowledge-building** visits, with very different chances of buying. *Lesson:* the **five personas** of our simulator follow this idea.
- **Moe and Fader [4]:** modelled how the chance of buying changes over **many visits** by the same customer. *Contrast:* our shoppers are anonymous, so we can only use what happens **inside one session**.

**2.2 Predicting purchase intent from clickstream data** [5] to [8]

- A **clickstream** is the sequence of clicks and actions of a visitor.
- **Van den Poel and Buckinx [5]:** predicted whether a customer's next visit would end in a purchase; clickstream variables carried a large part of the signal.
- **Sakar et al. [6]:** a real-time system on session-level numbers (pages visited, time on product pages) with a multilayer perceptron (MLP) and an LSTM on the page sequence, to estimate whether a visitor is about to leave. Their idea of **showing content only to likely leavers** is the **closest to ours**.
- **Requena et al. [7]:** intent can be predicted from short, simplified browsing sequences, so early prediction is possible.
- **Hidasi et al. [8]:** recurrent neural networks (RNNs) on anonymous sessions for recommendations.
- *The weakness we point out:* these papers mostly report **offline ranking quality**. They say little about three problems we met in a live store: computing the **same features** in training and serving, answering **within a strict time budget**, and deciding **whether to act at all**.

*Terms:* an **MLP** is a basic neural network of layers of connected units. An **RNN** reads a sequence one step at a time and keeps a memory. An **LSTM** is a kind of RNN that can remember earlier steps for longer.

**2.3 Classifiers and evaluation on imbalanced data** [9] to [13]

- **Random forest [9]:** averages many decision trees, each trained on a bootstrap sample of the data and a random subset of features at each split. Works well on tabular data, needs no feature scaling and shows which features matter.
- **XGBoost [10]:** builds trees one after another, each fixing the errors of the earlier ones, with regularisation against overfitting.
- **Logistic regression** with **scikit-learn [11]:** our linear baseline. We also used scikit-learn for the random forest, the data splits and the metrics.
- **ROC curve [12]:** the trade-off between the true positive rate and the false positive rate over all thresholds. ROC-AUC summarises it.
- **PR curve [13]:** precision against recall. When one class is much bigger than the other, it tells us more, and its baseline is simply the **share of positives**.
- *Our choice:* we pick the model by **PR-AUC** and report ROC-AUC next to it.

**2.4 Calibration and decision thresholds** [14] to [19]

- Our policy uses **fixed score bands**, which only makes sense if a score of 0.7 really means about a 70% chance of abandonment. That property is called **calibration**.
- **Niculescu-Mizil and Caruana [14]:** boosted trees tend to push their scores away from 0 and 1, while bagged trees such as random forests are often reasonably calibrated.
- How calibration is checked: a **reliability curve**; the **Brier score [15]**, the mean squared error of the probabilities; and the **expected calibration error, ECE [16]**, the weighted average gap between the mean score and the real rate in score bins.
- If the scores are off, **Platt scaling [17]** fits a sigmoid to them on held-out data.
- **Choosing a threshold is a separate question.** **Elkan [18]:** the best threshold depends on the cost of each kind of mistake. When the costs are not known, a common choice is the threshold with the highest **Youden's J [19]** = true positive rate − false positive rate.
- *Our twist:* we used J **at the level of whole sessions**, because an intervention is shown to a session, not to a single row.

**2.5 Streaming and model serving** [20] to [26]

- **Kafka [20]:** a partitioned log that many consumers can read at their own speed and replay later. Reliable, but heavy for a small project.
- **The Dataflow model [21]:** separates the time when an event **happened** from the time it is **processed**; late or out-of-order data can only be handled correctly with **event time**. *So* every feature of ours uses event timestamps, and each batch is sorted by time.
- **NATS [22]:** we chose core NATS, a light publish-subscribe system that delivers each message **at most once**; its JetStream layer can add persistence.
- **Clipper [23]:** meets its latency targets partly by **not waiting for slow models**.
- **Dean and Barroso [24], "The Tail at Scale":** the rare slow responses decide how fast a system feels, so the **tail** of the latency (p95, p99) must be measured.
- **Sculley et al. [25]:** the hidden costs of ML systems, such as differences between the features in training and in serving.
- **ONNX Runtime [26]:** runs models in a common format from many languages.
- *In our system these became:* the **50 ms limit with a rule-based fallback**, the **p95 and p99 tracking**, the **shared feature definition with its parity test**, and the **ONNX export**.

**2.6 Measuring interventions and choosing the action** [27] to [36]

- **Kohavi et al. [27], [28]:** randomised controlled experiments are the most reliable way to find out whether a change **causes** a difference.
- **Johari et al. [29]:** checking a running test and stopping once it looks significant ("peeking") gives far more false positives; a fixed sample size and test avoid this.
- **Agresti [30]:** two conversion rates are usually compared with the **two-proportion z-test** and **Fisher's exact test**.
- **Gutierrez and Gérardy [31]:** **uplift modelling** estimates how much a treatment changes **each person's** outcome.
- **Choosing which message to show is a bandit problem:** a decision earns a reward (here a purchase) only for the action that was shown, so you never see what the other actions would have done.
- **Li et al. [32]:** chose news articles with a contextual bandit and evaluated it **offline on logs of random choices**.
- **Chapelle and Li [33]:** **Thompson sampling**, which picks each action with the probability that it is the best one, works well in practice.
- **Off-policy evaluation:** if every decision logs the probability of its choice, other policies can be evaluated on the same logs. **Inverse propensity scoring [34]** weights each reward by one over that probability; the **self-normalised** version [35] divides by the sum of the weights; the **doubly robust** estimate [36] adds a model of the reward.

**2.7 Simulated users and real shopper data** [37] to [41]

- **RecSim [37]:** configurable user models for testing recommender systems. **Virtual-Taobao [38]:** a shopper simulator learned from real logs.
- **The sim-to-real gap [39]:** a model or policy can learn details of the simulator that do not exist in the real world.
- *Our position:* our simulator is **written by hand**, so we treat its results as evidence that the pipeline and measurements work, **not** as a business result.
- **REES46 [40]:** the public dataset of view, cart and purchase events from a large online store, our only real shopper data.
- **Transfer learning [41]:** how a model from one domain can be reused in another that has less data.

**2.8 Summary and research gap** (Table 2.1, page 5)

**The gap:** each topic has been studied on its own, but we did not find a **small, complete and open example** that puts them together: browser events, live session state, a calibrated model within a strict time budget, a policy that can also decide not to act and logs what it could have done, and experiments that measure the result. MIRA Stream is our attempt to build such a system at student scale. **We do not propose a new prediction algorithm.**

Table 2.1 has four columns (the references, what they did, what we took from them, and **what is missing for us**) and nine rows. The last column is the most important; it is the justification for each design choice.

| Refs | What they did | What we took | What is missing for us |
|---|---|---|---|
| [2], [3] | Reasons for leaving the cart; types of visits from navigation | A full cart alone is weak evidence; a simulator with personas | No prediction or live action |
| [6], [7] | Session features with MLP and LSTM; short sequences | Session-level features; act only for likely leavers | No serving time limit or action policy |
| [14], [16], [19] | Calibration of classifiers; choosing a threshold | Reliability curve, Brier score, ECE; Youden J per session | Not linked to an intervention policy |
| [21], [22] | Event time; lightweight messaging | Features on event time; a NATS queue group | Made for much larger systems |
| [23], [24], [25] | Low-latency serving; tail latency; ML technical debt | Time limit with fallback; p95/p99; feature contract and parity test | General advice only |
| [27], [29], [31] | Controlled experiments; peeking; uplift | Holdout group; analysis fixed before the run | Needs real traffic |
| [32], [33], [36] | Bandits; Thompson sampling; off-policy evaluation | Logged propensities; learning that starts from rules; offline replay | Purchases are a rare, noisy reward |
| [37], [38] | User simulators | A simulator that uses the real API | Gap to reality |
| [41], [40] | Transfer learning; public clickstream data | Base model on REES46, fine-tuned per store | A very different shop transfers poorly |

*A term in the table:* a **NATS queue group** is a set of subscribers that share one subject, so that each message is handled by only one of them. It lets the persistence worker take the storage messages without the same message being written twice by two workers.

##### Chapter 3. Problem Statement (pages 6 to 7)

**3.1 Problem definition.** We look at an anonymous session as a stream of events e₁, e₂, …, eₙ, each with a timestamp. After every event that tells us something about intent, the system must:

1. **keep the session state correct**, even when events arrive twice, late or out of order;
2. **estimate pₜ**, the probability that the session will end without a purchase, using **only the events seen up to time t** (no peeking into the future);
3. **decide whether to show a short intervention now, and which one**, keeping in mind what the shopper is doing, how reliable the estimate is and how much the message will disturb the shopper; and
4. **store enough data**, including the actions that were possible and the probability of the one chosen, so that both the model and the interventions can be evaluated later.

**Labels:** a finished session gets **1 (abandoned)** if it ended without a purchase and **0 (converted)** otherwise. Every snapshot of a session carries the label of the whole session. This way the model learns to recognise, **from a partial history**, the sessions that are heading towards abandonment.

*Why this formulation matters:* it turns a vague goal ("reduce abandonment") into four concrete duties: (1) is data engineering, (2) is machine learning, (3) is decision making, (4) is measurement. Chapter 4 builds one part of the system for each duty, and Chapter 5 evaluates them.

**3.2 Requirements and targets** (Table 3.1, page 6). We set these at the start and **never changed them**, so we could not move the goalposts after seeing the results.

| Requirement | Target | How we check it | Result (where) |
|---|---|---|---|
| Events API latency | p95 below 100 ms | k6 load test with 50 virtual shoppers | 3.07 to 5.20 ms (Table 5.6) |
| Model inference | p95 below 20 ms | API metrics during the load test | 0.30 to 0.56 ms (Table 5.6) |
| Event delivery | No events lost after retries or a short Valkey or NATS outage | Integration and failure tests | Pass (Table 5.7) |
| Feature consistency | Same values in Go and Python for the same events | Parity test on a fixed set of events | Pass (Section 4.4, Table 5.7) |
| Shopper attention | At most 2 interventions per session, 60 s apart, none before 5 events | Unit tests of the policy gates | Pass (Table 5.7) |
| Coupon cost | Single use, one per shopper per week, within a daily budget | Unit and integration tests | Pass (Table 5.7) |
| Measurability | A holdout group that never sees interventions; the probability of every choice logged | Treated against holdout, and the policy experiments | Sections 5.4 and 5.6 |
| Hosting cost | All services on free plans | Live deployment | Section 5.8 |

**3.3 Constraints and assumptions** (page 7)

- **No real store.** The store's traffic comes from our simulator with five personas, so the absolute numbers describe the simulator, not real customers. The only real shopper data is REES46, which has views, carts and purchases but **no searches or checkout steps**.
- **Free plan limits.** 512 MB of memory and 0.15 of a CPU for the API, one NATS connection, and the API is stopped after about 15 minutes without traffic.
- **No personal data.** A session is identified only by a random ID and a short-lived token.
- **The model must run inside the Go API process**, so it must be exported to a portable format (ONNX).

**3.4 Research questions** (page 7). Chapter 5 tries to answer six questions. Know each one, its short answer, and who explains the evidence:

| RQ | Question (as written in the report) | Short answer (Section 5.10) | Evidence |
|---|---|---|---|
| RQ1 | How well do the three classifiers separate sessions that end in abandonment from those that end in a purchase, and are the scores of the chosen model calibrated? | Random forest and XGBoost almost tied, both beat logistic regression; chosen model well calibrated (ECE 0.035) | 5.2, 5.3 (stud_3) |
| RQ2 | Which policy thresholds reach most of the abandoning sessions while leaving most of the converting ones alone? | 0.65 / 0.70 / 0.80 reach about 92% of abandoning sessions and leave about half of the converting ones alone | 5.3 (stud_3) |
| RQ3 | Can a holdout experiment detect the effect that we built into the simulator, and how much of this effect comes from the model rather than from the fallback rules? | Yes: 6.6 points measured against 6.8 built in; most of it comes from the model (rules alone +1.1, not significant) | 5.4 (stud_3) |
| RQ4 | Does a base model trained on real shoppers help a store that has only a few sessions of its own? | Only while the store has fewer than about 1,500 sessions; alone it does not transfer to a very different shop | 5.5 (stud_3) |
| RQ5 | Which way of choosing the action (fixed rules, a random test, Thompson sampling or learning from the rules) adds the most purchases on the same shoppers? | Fixed rules beat a random test and Thompson sampling; learning from the rules beats them only after a large random test | 5.6 (stud_3) |
| RQ6 | Does the system meet its latency targets on a laptop, in Docker and on the free cloud deployment? | Yes, with a wide margin; inference stays below 1 ms even on the free plan | 5.7, 5.8 (stud_4) |

##### References (pages 23 to 24): all 42 in one line each

The references follow **IEEE style** and are numbered **in the order in which they are first cited** in the text. Web sources (Baymard, NATS, ONNX Runtime, REES46, Valkey) give an "accessed" date, because web pages can change. References [1] to [21] are on page 23 and [22] to [42] on page 24.

| # | Reference | What it says, in one line | Where we use it |
|---|---|---|---|
| 1 | Baymard Institute (2026) | Average cart abandonment across 50 studies is a little over 70%. | Problem size |
| 2 | Kukar-Kinney & Close (2010) | Shoppers use the cart to save items, research and compare; cost worries and waiting for lower prices lead to leaving. | Full cart is weak evidence |
| 3 | Moe (2003) | Store visits are buying, browsing, searching or knowledge-building, with very different buying chances. | Idea for personas |
| 4 | Moe & Fader (2004) | How the chance of buying changes over many visits by one customer. | Contrast: we only see one anonymous session |
| 5 | Van den Poel & Buckinx (2005) | Clickstream data carries much of the signal for predicting purchases. | Support for clickstream features |
| 6 | Sakar et al. (2019) | Real-time purchase-intent prediction with session features, MLP and LSTM; show content only to likely leavers. | Closest work; future work |
| 7 | Requena et al. (2020) | Intent can be predicted from short, simplified browsing sequences. | Early prediction is possible |
| 8 | Hidasi et al. (2016) | Recurrent neural networks for recommendations in anonymous sessions. | Future work (sequence models) |
| 9 | Breiman (2001) | Random forests. | Our model |
| 10 | Chen & Guestrin (2016) | XGBoost, boosted trees. | Compared model; REES46 base model |
| 11 | Pedregosa et al. (2011) | scikit-learn. | Logistic regression, random forest, splits, metrics |
| 12 | Fawcett (2006) | Introduction to ROC analysis. | ROC-AUC |
| 13 | Saito & Rehmsmeier (2015) | PR curves are more informative than ROC curves on imbalanced data; the PR baseline is the share of positives. | Model chosen by PR-AUC; baseline 0.598 |
| 14 | Niculescu-Mizil & Caruana (2005) | Different learners give probabilities of different quality; random forests are often reasonably calibrated. | Calibration check; no extra calibration step |
| 15 | Brier (1950) | The Brier score for probability forecasts. | Calibration metric |
| 16 | Guo et al. (2017) | Calibration of modern neural networks; the ECE metric. | ECE |
| 17 | Platt (1999) | Platt scaling: fit a sigmoid to the scores on held-out data. | Optional calibration for a store's own model |
| 18 | Elkan (2001) | The best threshold depends on the cost of each kind of mistake. | Background for thresholds |
| 19 | Youden (1950) | The J index = true positive rate − false positive rate. | Threshold study |
| 20 | Kreps et al. (2011) | Kafka, a distributed log for messages. | Considered, but too heavy |
| 21 | Akidau et al. (2015) | The Dataflow model: use event time for late or out-of-order data. | Features from event timestamps |
| 22 | NATS documentation | Light publish-subscribe messaging; JetStream adds persistence. | Our messaging; future work |
| 23 | Crankshaw et al. (2017) | Clipper: low-latency model serving that does not wait for slow models. | 50 ms limit with fallback |
| 24 | Dean & Barroso (2013) | "The Tail at Scale": rare slow responses matter, so measure p95 and p99. | Tail latency |
| 25 | Sculley et al. (2015) | Hidden technical debt in ML systems, such as training/serving differences. | Feature contract and parity test |
| 26 | ONNX Runtime | Runs ONNX models from many languages. | Model serving in Go |
| 27 | Kohavi et al. (2009) | Guide to controlled experiments on the web. | Holdout design |
| 28 | Kohavi, Tang & Xu (2020) | Book on trustworthy A/B testing. | Holdout design |
| 29 | Johari et al. (2017) | Peeking at A/B tests gives false positives. | Analysis fixed before the run |
| 30 | Agresti (2013) | Categorical data analysis: two-proportion z-test, Fisher's exact test. | Statistical tests |
| 31 | Gutierrez & Gérardy (2017) | Review of uplift modelling and causal inference. | Future work |
| 32 | Li et al. (2010) | A contextual bandit for news recommendation, evaluated offline on logs of random choices. | Choosing the action; offline replay |
| 33 | Chapelle & Li (2011) | An empirical evaluation of Thompson sampling: it works well in practice. | The earlier version; policy experiments |
| 34 | Horvitz & Thompson (1952) | Weight each observation by one over its probability of being sampled. | 1/p weights; inverse propensity scoring |
| 35 | Swaminathan & Joachims (2015) | The self-normalised estimator for learning from logged choices. | Offline replay (SNIPS) |
| 36 | Dudík, Langford & Li (2011) | Doubly robust policy evaluation: weights plus a model of the reward. | Offline replay (DR) |
| 37 | Ie et al. (2019) | RecSim, a configurable simulator for recommender systems. | Idea of user simulators |
| 38 | Shi et al. (2019) | Virtual-Taobao, a shopper simulator learned from real logs. | Idea of user simulators |
| 39 | Zhao et al. (2020) | Sim-to-real transfer survey: results in simulators may not carry over. | Our main warning |
| 40 | REES46 Marketing Platform | eCommerce behaviour data (views, carts, purchases) from a multi-category store. | Real shoppers; base model |
| 41 | Pan & Yang (2010) | A survey on transfer learning. | Fine-tuning a base model for each store |
| 42 | Valkey Project | Open-source in-memory data store. | Session state |

<a id="r1-c"></a>
#### 1.1.C How to explain your part of the report

These are speaking guides for when a professor says "Take us through your report" or opens one of your chapters.

**Opening (about 20 seconds).**
> Our report follows the structure in the notice: introduction, literature survey, problem statement, the work done with our methodology, experiments and evaluation, then the conclusion with future work, and 42 references. I will explain the first three chapters, which say why we did this project, what others have done and exactly what problem we solved. stud_2, stud_3 and stud_4 will then explain Chapters 4 to 6.

**The abstract (about 30 seconds).**
> The abstract is the whole project in two paragraphs. The problem is that most stores only react after a shopper has left. We built a system that scores the session during the visit and decides whether one of 14 short actions is worth showing. Because we had no real store, we tested it with a simulator, and we also used 40,000 real sessions from REES46. The main results are a calibrated model, a planned experiment that found the effect we built into the simulator, and a latency far below our targets. The last two sentences of the abstract are the honest limit: the results show the system and our measurements work, not how real customers would react.

**Chapter 1 (about 1 minute).**
> Chapter 1 starts from a simple observation: about 70 percent of carts are abandoned, but many people use the cart just to save or compare, so a discount for everyone is wasteful. A store needs to judge during the visit whether this particular session is likely to end without a purchase. Our motivation had three parts: help is only useful while the shopper is on the page, so we set targets of 100 milliseconds at p95 for the API and 20 for the model; every message costs attention, so the system must know when to stay quiet and we need a fair test; and we wanted to build the complete system, not only a model. Section 1.3 lists six objectives, Section 1.4 the scope, including what we left out on purpose, and Table 1.1 shows what we did after the mid-term and how we checked each item.

**Chapter 2 (about 1 minute 30 seconds).**
> In Chapter 2 we go through the literature in the same order as our system. Papers on shopper behaviour show that a full cart alone is weak evidence, and Moe's visit types gave us our five personas. Sakar and others showed that session-level features can predict intent in real time; that is the closest work to ours. For the model we compared random forests, XGBoost and logistic regression, and because our classes are unequal we pick the model by PR-AUC. Since our policy uses fixed score bands, calibration is essential, so we check it with the Brier score and ECE and choose thresholds with Youden's J at session level. From the serving papers we took the 50 millisecond limit with a fallback and the habit of measuring p95 and p99. Kohavi and Johari are behind our holdout experiment, and the bandit papers taught us to log the probability of every choice. Finally, the simulator papers warn about the gap between simulation and reality. Table 2.1 sums this up: each topic is well studied, but we did not find a small, open system that joins them. We built one, and we say clearly that we did not invent a new algorithm.

**Chapter 3 (about 1 minute).**
> Chapter 3 turns the goal into a precise problem. A session is a stream of timestamped events. After each important event the system must keep the state correct even with duplicate or late events, estimate the probability that the session ends without a purchase using only the events so far, decide whether and what to show, and log enough to evaluate everything later. Table 3.1 gives eight targets that we fixed at the start and never changed, such as p95 below 100 milliseconds and at most two interventions per session. Section 3.3 lists our constraints, most importantly that we had no real store and used free cloud plans. Section 3.4 asks six research questions, which Section 5.10 answers one by one.

**Handover to stud_2.**
> Chapter 4 describes how we built the system. stud_2 will start with the architecture and follow one batch of events from the browser to the decision.

**If the panel asks you to sum up your part.**
> In short, my chapters say: the problem is real but a full cart is not enough evidence, the pieces of a solution exist separately in the literature, and we defined a precise, measurable version of the problem with fixed targets and six questions, which the rest of the report answers.

<a id="r1-d"></a>
#### 1.1.D Viva questions and answers on your report sections

##### Basic questions

**Q: What is the title of your project, and what does each word mean?**
A: "Dynamic Micro-Session Intent and Cart Abandonment Interceptor". **Dynamic:** the risk is updated during the visit, after every important action. **Micro-session:** one short visit by one anonymous shopper; we do not use months of history. **Intent:** what the shopper is likely to do, buy or leave. **Cart abandonment:** putting things in the cart and leaving without paying. **Interceptor:** the system steps in with one small action before the shopper leaves. The system itself is called MIRA Stream.

**Q: What are the objectives of your project?**
A: Six (Section 1.3): a demo store and an SDK that sends events reliably; a Go API with live state in Valkey and background storage through NATS and PostgreSQL; 25 features computed the same way in Go and Python; three classifiers compared, the best served through ONNX with a time limit, a fallback and a calibration check, plus a model per store from real data; a policy with 14 actions, bands, limits, a holdout group and three ways to choose the action; and planned experiments, a load test and free deployment.

**Q: What is in scope and what is not?**
A: In scope: anonymous shoppers, our demo store with 40 products in five categories, a simulated payment, 14 actions, simulated traffic plus the REES46 dataset, and other stores joining with a script. Out of scope on purpose: uplift models per shopper, sequence models and running the model in the browser. They are in our future work.

**Q: How many references do you have, and in which style?**
A: 42, in IEEE style, numbered in the order of first citation. They cover shopper behaviour, intent prediction, classifiers and metrics, calibration and thresholds, streaming and serving, experiments and bandits, simulators, real data and transfer learning, plus documentation of the tools we used.

**Q: What does Table 1.1 show?**
A: The work done after the mid-term, in eight areas, with how each was checked: data and model, the experiment, retention actions, many stores, choosing the action, real data, bugs/build/security, and deployment. The third column points to the evidence, such as Section 5.4 for the experiment.

**Q: What was the state of the project at the mid-term?**
A: All modules worked on one laptop, but nothing was deployed, the policy could show only four kinds of message, the model was judged only by ROC-AUC and PR-AUC, and the thresholds (0.40 / 0.65 / 0.80) were set by hand.

##### Conceptual questions

**Q: Isn't this just a binary classification problem?**
A: At its core, the model is a binary classifier: 1 for abandoned, 0 for converted. But Section 3.1 defines four duties, and only one of them is classification. The others are keeping the state correct with messy event streams, deciding whether and what to show (a decision problem with limits), and logging enough to measure the effect. The session is also scored again and again while it happens, not once.

**Q: Why does every snapshot carry the label of the whole session? Isn't that noisy?**
A: Yes, it adds some noise, because early in a session the outcome is far from decided. But in a live store we must predict from a partial history, so we train on exactly that: after each model event we take the features so far and the final label. The model then learns which partial histories tend to end in abandonment. The rows of one session are kept together in one split, so this does not leak between training and test (stud_3 explains the split).

**Q: What does pₜ mean in Section 3.1?**
A: The probability, estimated at time t, that the session will end without a purchase, using only the events seen up to time t. The "only up to t" part is important: the model may not use future events, just as in a live store.

**Q: Why is a full cart weak evidence?**
A: Because many shoppers use the cart to save items, research or compare prices [2]. A full cart does not mean "this person wants to buy and needs help". That is why our model uses 25 features, not just the cart, and why the policy has limits and can show nothing.

**Q: Why do you need both ROC-AUC and PR-AUC?**
A: ROC-AUC tells how well the model ranks an abandoned session above a converted one. PR-AUC tells how precise the model stays while it catches more abandoned sessions, and it is more informative when the classes are unequal [13]. We pick the model by PR-AUC and report ROC-AUC because it is the standard number readers expect.

**Q: Why is calibration so important in your project?**
A: Because the policy compares the score with fixed thresholds like 0.65 and 0.80. If the model said 0.8 when the real chance was 0.6, the bands would mean nothing. Calibration checks that a score of 0.7 really means about 70%. It is also why we removed class weights after the mid-term (stud_3 explains).

**Q: Why Youden's J, and why at session level?**
A: We do not know the exact cost of disturbing a buyer versus missing a leaver, and when costs are unknown, Youden's J (true positive rate minus false positive rate) is a common choice [18], [19]. We apply it per session because an action is shown to a session, not to a single row of features.

**Q: What exactly is the research gap?**
A: Every part is well studied separately: intent prediction, calibration, low-latency serving, experiments, bandits, simulators. What we did not find was a small, complete and open example that puts them together, from browser events to a calibrated model under a time limit, a policy that can stay quiet and logs its choices, and experiments that measure the result. We built that at student scale. We do not claim a new algorithm.

**Q: Isn't "putting things together" just engineering, not research?**
A: It is mainly a systems and evaluation project, and we say so. The research part is the evaluation: six research questions, a planned experiment with a known ground truth, a threshold study, a data-scarcity study and a comparison of four ways to choose the action. Some results are negative, which is also useful: the learning mode helps only after a large random test, and a model from a very different shop does not transfer on its own.

**Q: Why are the research questions important?**
A: They make the evaluation honest. We wrote six concrete questions before the experiments, and Section 5.10 answers each one with numbers. Without them, it would be easy to report only the good results.

##### Technical questions on your chapters

**Q: Why 100 ms and 20 ms exactly?**
A: We chose them at the start as clear targets (Table 3.1). About 100 ms feels instant to a person, and the model gets only a small part of that budget. We actually reach about 3 to 5 ms at p95 for the API and well under 1 ms for the model (Table 5.6).

**Q: Why p95 and not the average latency?**
A: The average hides the slow requests, and a few slow requests are what make a site feel slow [24]. p95 says that 95 out of 100 requests are faster than this time.

**Q: Why did you fix the targets at the start and never change them?**
A: So that we could not move the goalposts after seeing the results. It is the same idea as fixing an experiment's analysis before running it.

**Q: Why did you not choose a stricter target?**
A: The targets were set before the work as a realistic requirement for "feels instant", and we then met them by a large margin: about 3 to 5 ms at p95 for the events API against 100 ms, and below 1 ms for the model against 20 ms.

**Q: How do you check each requirement in Table 3.1?**
A: Latency with a k6 load test of 50 virtual shoppers; inference from the API's own metrics during that test; event delivery with integration and failure tests that stop Valkey and NATS; feature consistency with a parity test; the attention limits with unit tests of the policy gates; the coupon rules with unit and integration tests; measurability with the holdout group and the policy experiments; and hosting cost with the live deployment on free plans.

**Q: What is "event time" and why does it matter (Section 2.5)?**
A: Event time is when an action happened in the browser; processing time is when the server handles it. Events can arrive late or out of order, for example after a retry, so features computed with the server clock would be wrong. The Dataflow model [21] argues for event time. So every feature uses event timestamps and each batch is sorted by time.

**Q: Table 2.1 mentions a "NATS queue group". What is that?**
A: A set of subscribers sharing one subject, so that each message is delivered to only one member of the group. The persistence worker uses it to take the storage messages. stud_4 can explain the storage path in detail.

**Q: Why NATS and not Kafka, if Kafka is more reliable?**
A: Kafka is very reliable but heavy for a small project [20]. Core NATS is light, simple and has a free managed plan. The trade-off is that core NATS delivers at most once, which we list as a limitation; JetStream would fix it (future work).

##### Questions about the literature

**Q: Which paper is closest to your work, and how are you different?**
A: Sakar et al. [6]. They predict in real time whether a visitor will leave, using session-level numbers with an MLP and an LSTM, and suggest showing content only to likely leavers. They mainly report how well the model predicts offline. We built the whole live system around the model: the SDK, live state, a 50 ms limit with a fallback, calibration, a policy with limits and 14 actions, a holdout group and planned experiments. And we used tree models on 25 hand-made features.

**Q: Did you read all 42 references?**
A: Be honest. The main papers are those in Table 2.1, and we know what each one says. Some references are documentation or datasets for the tools we used, like NATS, ONNX Runtime, Valkey and REES46, which we used rather than studied.

**Q: Why do you cite papers from 1950 and 1952?**
A: They are the original sources of methods we use: Brier [15] for the Brier score, Youden [19] for the J index, and Horvitz and Thompson [34] for inverse probability weighting. In IEEE style we cite the original source of a method.

**Q: Is the Baymard Institute a reliable source for the 70% figure?**
A: It is a well-known research institute on e-commerce usability that combines the results of 50 studies, and it is the figure most papers and industry reports quote. Because it is a web page, we give the date we accessed it.

**Q: What did you take from Kohavi et al. and Johari et al.?**
A: From Kohavi: randomised controlled experiments are the most reliable way to know if a change causes a difference, which is why we have a holdout group. From Johari: do not keep checking a running test and stop when it looks good, because that gives false positives, which is why we fixed the sample size and the tests before the run.

**Q: What is a bandit, in simple words?**
A: Think of a row of slot machines ("one-armed bandits") that pay out at different, unknown rates. You learn about a machine only by playing it. Choosing which action to show is the same: you only see a purchase or no purchase for the action you actually showed.

**Q: What is the sim-to-real gap, and how does it affect you?**
A: Something that works in a simulator may not work in reality, because the model can learn details of the simulator that do not exist in the real world [39]. It affects us directly: our store data is simulated, so we present our results as proof that the system and measurements work, not as business results.

**Q: What is transfer learning, and where do you use it?**
A: Reusing a model trained in one domain in another domain with less data [41]. We train a base model on real REES46 shoppers and fine-tune it on a store's own sessions. stud_3 explains when it helped.

##### Scenario, tricky and cross-questioning

**Q: Objective 4 says each store can train its own model from real shopper data. Did you achieve it?**
A: Yes, as a pipeline: a REES46 base model, a fine-tuning script that keeps the better of two models, calibration only if it helps, the store's own thresholds, and upload through the admin API (Sections 4.5 and 5.5). It was used in our local setup. The live demo store still uses the random forest from Section 5.2, and the report says so.

**Q: The abstract says the API stayed below 7 ms at p95, but Table 5.6 shows 5.20 ms for the final version. Which is right?**
A: Both. 7 ms is a rounded upper bound that covers every run we report: 3.07, 3.26 and 5.20 ms in Table 5.6, and 5.0 to 6.3 ms over four runs of the final version (Section 5.7).

**Q: Where in the report do you admit that you did not use real users?**
A: In many places: the abstract's last sentences, Section 1.4 (scope), 2.7, 3.3 (constraints), 5.1, 5.10 (threats to validity) and the future work, whose first item is a pilot with real users.

**Q: If a store already sends reminder e-mails, why does it need this?**
A: E-mails come after the shopper has left and need an address, and most visitors are anonymous. The two can work together: our "save cart" action lets the shopper keep the cart as a link or get it by e-mail, and the demo store then sends one reminder if the shopper asked for it.

**Q: Why does the report have no acknowledgement page?**
A: The sections the notice asks for do not include one, and we used the page limit for content.

**Q: Why are the front pages numbered i to iv, and the chapters from 1?**
A: The front pages and the chapters are numbered separately, which is common. The four front pages (the Candidates' Declaration, the Certificate, the Abstract and the Table of Contents) use small roman numbers, i to iv. Chapter 1 starts at page 1, and the numbering runs to page 24, the end of the References. The cover has no number.

**Q: Why are research questions RQ3 and RQ5 about the simulator if it is not real?**
A: Because they test the method, not the business effect. RQ3 checks whether our experiment can find a known effect correctly. RQ5 compares ways of choosing an action when the best action depends on the shopper. Both are useful before a real pilot, and we say that real effects need real shoppers.

<a id="r1-e"></a>
#### 1.1.E Key facts and numbers in your sections

**Key facts in your chapters**

- About 70% abandonment, from 50 studies [1].
- Targets: p95 below 100 ms (API), below 20 ms (model). Results: about 3 to 5 ms and below 1 ms.
- Six objectives, eight requirements in Table 3.1, six research questions, eight areas of literature, 42 references.
- Demo store: 40 products, five categories, simulated payment, no accounts.
- Mid-term: one laptop, nothing deployed, four message types, thresholds 0.40 / 0.65 / 0.80 by hand.
- Constraints: 512 MB, 0.15 CPU, one NATS connection, sleeps after about 15 minutes.

---

<a id="r2"></a>
### 1.2 stud_2: Sections 4.1 to 4.4, 4.6 and 4.8

<a id="r2-a"></a>
#### 1.2.A Your sections of the report

| Section | Pages | Contents |
|---|---|---|
| 4.1 System overview | 8 | The four parts of the repository, the main design rule, the technologies, **Figure 4.1** (architecture) |
| 4.2 Event collection in the browser | 8 to 9 | The SDK, the 17 event types, batching, compression, retries, the offline queue, IDLE / EXIT_INTENT / SESSION_END, mira.js |
| 4.3 Handling a batch on the fast path | 9 | Session tokens, the site key and origin check, **Figure 4.2** (the steps for one batch), duplicates, limits, what happens if Valkey is down |
| 4.4 Session state and the feature contract | 10 | The session state in Valkey, the three rules for features, the parity test, **Table 4.1** (the 25 features) |
| 4.6 Intervention policy | 11 to 12 | The four gates, the risk bands, demo mode, exit intent, the fallback rule, possible actions, **Table 4.2** (the 14 actions), reasons, holdout, card or dialog |
| 4.8 Store features and other stores | 12 to 13 | Orders, coupons, saved carts, delivery estimates, the help chat, sites, product feeds, signed webhooks |

<a id="r2-b"></a>
#### 1.2.B Detailed understanding of your sections

##### 4.1 System overview and Figure 4.1 (page 8)

**The repository has four parts:**

| Folder | What it is |
|---|---|
| `apps/web` | The Next.js application: the demo store and the admin dashboard |
| `apps/api` | The Go API: the live path, the policy, the shop back end, the admin API, the background worker |
| `ml` | The Python machine learning pipeline: the simulator, dataset building, training, evaluation, REES46 import, fine-tuning |
| `schemas/features.json` | The shared list of the 25 feature names, used by both Go and Python |

**The main design rule:** the request path touches only **memory, Valkey and the model**. Every write to PostgreSQL happens **in the background**, so a shopper's request never waits for the database.

**The technologies** (all open source): Next.js 16, React 19 and Tailwind CSS 4 on the web side; Go 1.26 with Gin (web framework), pgx (PostgreSQL driver), go-redis (Valkey client), the NATS client and ONNX Runtime 1.29 in the API; pandas, scikit-learn and XGBoost in the pipeline.

**Figure 4.1, explained area by area.**

1. **Browser.** The store pages run the SDK (or mira.js on another store). Events go to the API in batches; the answer comes back as a card, a dialog or nothing.
2. **Go API.** For each batch: check the site key, token and limits; drop duplicates and update the state; calculate the 25 features; get the risk from the store's ONNX model; run the policy.
3. **Data stores.** Valkey holds the live session state. The API publishes events, predictions and decisions to NATS. A worker writes them to PostgreSQL.
4. **Offline ML pipeline.** The simulator creates traffic through the real API; datasets come from our store and from REES46; three models are trained and exported as ONNX files, which are uploaded into the API.

##### 4.2 Event collection in the browser (pages 8 to 9)

The store calls a small SDK (`lib/mira`) whenever the shopper views a page or product, searches, clicks, changes the cart, starts or leaves the checkout, buys, goes idle or moves to leave.

**The 17 event types**

| Group | Events | What triggers them |
|---|---|---|
| Session | SESSION_START, SESSION_END | Opening the store; closing the page (sent with a keep-alive request so the browser still delivers it) |
| Browsing | PAGE_VIEW, PRODUCT_VIEW, SEARCH, PRODUCT_CLICK | Opening a page, opening a product, searching, clicking a product |
| Cart | ADD_TO_CART, REMOVE_FROM_CART, CART_UPDATE | Changing the cart (CART_UPDATE is a change of quantity) |
| Checkout | CHECKOUT_START, CHECKOUT_EXIT, PURCHASE | Opening the checkout, leaving it, buying |
| Hesitation and leaving | IDLE, EXIT_INTENT | 30 seconds without input; the mouse leaves the window at the top or the tab is hidden (at most once every 30 seconds) |
| Outcome of an action | INTERVENTION_SHOWN, INTERVENTION_CLICKED, INTERVENTION_DISMISSED | What the shopper did with a card or dialog |

Two subsets matter later:

- **Activity events (11):** the real shopping actions: SESSION_START, PAGE_VIEW, PRODUCT_VIEW, SEARCH, PRODUCT_CLICK, the three cart events, the two checkout events and PURCHASE. The policy waits for 5 of them, and the `event_count` feature counts them.
- **Model events (11):** the events that trigger a new score: PAGE_VIEW, PRODUCT_VIEW, SEARCH, PRODUCT_CLICK, ADD_TO_CART, REMOVE_FROM_CART, CART_UPDATE, CHECKOUT_START, CHECKOUT_EXIT, IDLE and EXIT_INTENT. PURCHASE and SESSION_END never trigger a score, because the result is already known.

**How the SDK sends events reliably**

| Feature | Value | Why |
|---|---|---|
| Event ID and time | A random ID and the client time on every event | The ID lets the API drop duplicates; the time is the event time used by all features |
| Queue | Up to 200 events | Holds events while offline |
| Batch size | At most 50 events | Keeps requests small |
| When to send | When 10 are waiting, or every 5 seconds | A balance between fast decisions and few requests |
| Important events | Removing an item or buying is sent at once | These change the situation immediately |
| Compression | gzip for bodies over 1 KB | Less data on slow mobile networks |
| Retries | Up to 3 tries, with a growing, slightly random wait that also follows the server's Retry-After header | Recovers from short failures without all clients retrying at the same moment |
| After all tries fail | The events go back to the **front** of the queue | A short loss of internet delays events but does not lose them |

**The three "may be leaving" events**

- **IDLE** after 30 seconds without input: a sign of hesitation.
- **EXIT_INTENT** when the mouse leaves the window at the top (towards the tab bar or the close button) or the tab is hidden, at most once every 30 seconds.
- **SESSION_END** when the page is closed, sent with a keep-alive request.

**mira.js.** The same code is built into one file that another store adds with a script tag and its site key. It shows the pop-up itself, and it also passes every decision to the page as a `mira:intervention` browser event, so the store can handle some actions with its own design.

##### 4.3 Handling a batch on the fast path, and Figure 4.2 (page 9)

**Starting a session.** The shopper first gets an anonymous **session token** from `POST /api/v1/sessions`. The request carries the site's **public key**, and the API refuses it if the page's **origin** (its address, like `https://mira-stream.vercel.app`) is not on that site's list. The token is a **JWT valid for four hours**. At this moment the new session is put into the **holdout group or not** (10% by default) and given a **model version** (the store's active model, or a challenger on a share of sessions).

**Every batch** must carry the token, and all its events must belong to the token's session.

**Figure 4.2: the steps for one batch** (from `ingest/service.go`), grouped into five stages.

| Stage | Steps in Figure 4.2 |
|---|---|
| 1. Check site key, token, limits | (the site key and the page's address are checked once, when the session is created); check the JWT, rate limit, size and gzip limits, and validate the events; if the session is already closed, reply **409** |
| 2. Drop duplicates, update state | load the state from Valkey, or rebuild it from PostgreSQL; drop event IDs already seen (Valkey `SETNX`); sort the events by time, apply them to the state, and publish them to NATS |
| 3. Calculate 25 features | only if the batch contains a model event |
| 4. Risk: the store's ONNX model | the model assigned to this session, with a 50 ms timeout and the rules-v1 fallback |
| 5. Policy: one of 14 actions or wait | gates, band, action (rules, random or learning), holdout; never for a batch with SESSION_END; then save the state, publish a snapshot, send the response |

**Why the order of the checks matters.** The API checks whether the session is closed **before** it marks the event IDs as seen. If a batch is rejected with 409 because the sweeper already closed the session, the SDK can open a new session and send the **same events** again, and they are not wrongly treated as duplicates. (This really happened on the live site after a cold start; stud_4 describes it in Section 5.8.)

**Duplicates.** Each event ID is written with Valkey's `SETNX` ("set if not exists") with a **24-hour expiry**. If the ID already exists, the event is a duplicate and is skipped. This makes the SDK's retries harmless.

**Protection limits**

| Limit | Value |
|---|---|
| Request body | 64 KB, and 256 KB after decompression (stops "zip bombs") |
| Batch | 50 events |
| Metadata of one event | 10 keys and 1 KB |
| Per session, per minute | 120 event requests and 30 store requests |
| Per IP address, per minute | 20 new sessions and 5 admin logins |

The per-minute counters live in Valkey. **If Valkey cannot be reached,** the duplicate check and the rate limits **let the request through**, because Valkey is only a cache and PostgreSQL holds the real data. Shopping should not stop because a cache is down.

**HTTP answers you may be asked about:** 400 bad data; 401 missing or invalid token, or a wrong password; 403 not allowed (a page address that is not on the store's list, or a token used on the wrong endpoint); 409 the session is already closed; 413 the request body is too large; 429 too many requests.

##### 4.4 Session state and the feature contract, and Table 4.1 (page 10)

**The session state** is a small Go struct stored in Valkey [42] under the key `session:{id}`, with a **30-minute expiry**. It holds:

- a counter for each kind of event;
- the cart (items and value), the products viewed, and the actions already shown or dismissed;
- the times of the first event, the last activity, the last product view, the last cart change and the start of the checkout.

Applying an event takes **constant time** (it just updates a few counters and times), and a lost state is **rebuilt** by replaying the session's events from PostgreSQL.

**The feature contract.** The 25 features are defined **once** in `schemas/features.json` and written **twice**: in Go for serving and in Python for training. Three rules keep the two the same:

1. **Time features use the timestamp of the latest event, never the server clock.** The server clock depends on when a batch arrives, which changes with retries and network delays.
2. **Ratios are protected for very short sessions.** For example, events per minute = event_count / (max(duration, 1 s) / 60). Without the max, a session of 0 seconds would divide by zero.
3. **A "time since" feature for something that has not happened yet takes the value −1.** For example, `time_since_product_view_sec` is −1 before the first product view. (A clear "not yet" value, instead of 0, which would mean "just now".)

**The parity test.** A Go test replays a fixed set of events in **two different arrival orders** and must get the same values as the Python code. This proves the two implementations agree and that the order of arrival does not change the result.

*Why this matters (training/serving skew):* if Go and Python calculated a feature differently, the model would get different inputs live than in training, and its scores would be wrong without any error message [25].

**Table 4.1: the 25 features, one by one.** "Now" always means the time of the latest event in the session.

| Group | Feature | Meaning |
|---|---|---|
| Engagement (5) | `session_duration_sec` | Seconds from the first event to now |
| | `event_count` | Number of activity events (real shopping actions) so far |
| | `events_per_minute` | event_count divided by the duration in minutes (duration at least 1 s) |
| | `page_views` | Number of PAGE_VIEW events |
| | `click_count` | Number of PRODUCT_CLICK events |
| Product interest (3) | `products_viewed` | Number of PRODUCT_VIEW events |
| | `unique_products` | Number of different products viewed |
| | `product_repetition` | Share of product views that were repeats: (products_viewed − unique_products) / products_viewed. High for someone going back and forth between products |
| Search (2) | `search_count` | Number of searches |
| | `searches_per_minute` | Searches divided by the duration in minutes |
| Cart (6) | `cart_items` | Items in the cart now |
| | `cart_value` | Value of the cart now |
| | `cart_additions` | Number of ADD_TO_CART events |
| | `cart_removals` | Number of REMOVE_FROM_CART events |
| | `cart_changes` | Additions + removals + quantity updates |
| | `cart_instability` | (Additions + removals) divided by the items in the cart: high when the shopper keeps changing their mind |
| Checkout (3) | `checkout_started` | 1 if the checkout was opened, else 0 |
| | `checkout_duration_sec` | Seconds since the checkout was opened (0 before it) |
| | `checkout_exits` | Number of times the shopper left the checkout |
| Inactivity, exit and recency (5) | `idle_count` | Number of IDLE events (30-second pauses) |
| | `exit_intents` | Number of EXIT_INTENT events |
| | `time_since_last_activity_sec` | Seconds since the last real shopping action. It grows when only IDLE or EXIT_INTENT events arrive |
| | `time_since_product_view_sec` | Seconds since the last product view (−1 if none yet) |
| | `time_since_cart_change_sec` | Seconds since the last cart change (−1 if none yet) |
| Progress (1) | `session_stage` | 0 browsing, 1 a product viewed, 2 items in the cart, 3 checkout started |

A note to connect with stud_3: the live random forest was trained **before** `exit_intents` was added, so it uses the other 24 features. The API gives every model only the features listed in that model's own metadata, so old and new models both work.

##### 4.6 Intervention policy, and Table 4.2 (pages 11 to 12)

The policy (`internal/policy`) decides in **two steps**: first the gates, then the band and the actions.

**Step 1: the four gates**, checked in order. The first one that fails stops the decision, and its reason is saved:

| Gate | Rule | Saved reason if it fails | Why |
|---|---|---|---|
| Active | The session must still be active | "session closed" | No point acting on a finished visit |
| Evidence | At least 5 activity events seen | "not enough evidence" | See some behaviour first, and do not disturb someone who has just arrived |
| Budget | Fewer than 2 interventions so far (so at most 2 per session) | "budget used" | Every action takes some of the shopper's attention |
| Cooldown | At least 60 seconds since the last one | "cooldown" | Do not show actions one after another |

Also: **no decision for a batch that contains SESSION_END.** The page is closing, so the shopper is already leaving.

**Step 2: the risk band.** The score is compared with three thresholds, chosen by the study in Section 5.3:

| Band | Score |
|---|---|
| (none) | below 0.65: nothing is shown ("low risk") |
| Low | 0.65 to 0.70 |
| Medium | 0.70 to 0.80 |
| High | 0.80 and above |

Three adjustments:

- **A store's own model brings its own thresholds** (for example 0.75 / 0.85 / 0.85 for the store-only model in Section 5.5).
- **Exit intent raises the band:** to **medium** if a product was viewed, and to **high** if the cart is not empty, even when the score is lower. The saved reason is "exit intent". It is the clearest sign that the shopper is leaving **now**, and there is no second chance.
- **A score from the fallback rules is always treated as low** ("fallback model, conservative"), because the rules are less reliable than the model.

**Demo mode** (a store setting): bands **0.30 / 0.45 / 0.60**, only **3 events**, **3 interventions** per session, **20 seconds** between them, and **no holdout**. It exists only so that a visitor of the live demo can see the system work in a short visit. All experiments used the normal settings.

**Step 3: the possible actions.** The policy goes through the 14 actions in a fixed order and keeps each action that:

1. the store has switched on,
2. has a band **not higher** than the session's band (a high-risk session can also get a medium or low action, but a low-risk session never gets a high one),
3. has its **condition** true right now, and
4. the shopper has **not already seen or dismissed** in this session.

If none is left, nothing is shown ("nothing actionable"). If several are left, the store's selection mode picks one (Section 4.7, stud_3).

**The conditions use real store facts.** The API looks them up in the store's catalogue and orders: add-ons that would reach free shipping, a similar product at least **20% cheaper**, a product with **ten or fewer** units left, a product that at least **three carts** got in the last **seven days**. Nothing is invented.

**Table 4.2: the 14 actions**, in the order the fixed rules try them, with the lowest band in which each can appear:

| # | Action | Band | Condition | What the shopper sees | Reason for leaving it answers |
|---|---|---|---|---|---|
| 1 | Help chat | High | In the checkout | An offer of the store's help chat | Needs help |
| 2 | Coupon | High | Items in the cart, and a coupon is allowed | A single-use 5% code | Cost |
| 3 | Save cart | High | Items in the cart | The cart saved as a link or by e-mail | Saving for later |
| 4 | Assistance | Medium | In the checkout, or comparing products | Help to finish the order, or to compare | Needs help |
| 5 | Trust | Medium | Items in the cart, and the store has a trust message | The store's returns and payment promise | Doubt |
| 6 | Cheaper alternative | Medium | A similar product that is at least 20% cheaper | That product and the saving | Cost |
| 7 | Low stock | Medium | A viewed product has 10 or fewer units left | The number of units left | Still browsing |
| 8 | Pay later | Medium | Cart above the store's EMI minimum | The store's instalment offer | Cost |
| 9 | Free-shipping progress | Low | Cart below free shipping (Rs. 999) | The amount missing, and add-ons that would reach it | Cost |
| 10 | Shipping info | Low | Cart already at free shipping | "Free shipping unlocked" | Cost |
| 11 | Delivery estimate | Low | Items in the cart | Order-by time and delivery dates | Doubt |
| 12 | Social proof | Low | A product that at least 3 carts got in the last 7 days | How many carts it got in seven days | Doubt |
| 13 | Recommendation | Low | A product was viewed | A link to similar products | Still browsing |
| 14 | Reminder | Low | Items in the cart | The items waiting in the cart | Saving for later |

*Why this order?* Within the session's band, the rules try the strongest, most specific help first (help chat at the checkout, then a coupon, then saving the cart), then medium actions, then light low-band nudges. A high-risk shopper therefore gets the strongest fitting action, and a low-risk shopper only gets a light, useful nudge.

**Other facts in Section 4.6**

- Every decision is saved with a **short reason**, such as "exit intent" or "high risk", shown on the admin page.
- **Holdout:** a new session goes into the holdout group with a fixed probability, **10% by default**. For a holdout session the decision is **saved but never sent** to the browser, which gives a fair group to compare with.
- **How actions look:** low and medium actions appear as a **small card in a corner**, high ones as a **dialog in the middle** of the page (Figure 4.3a). The browser reports whether it was shown, clicked or dismissed.
- **For a new store,** the coupon, pay later, help chat and save cart actions start **switched off**, because the store must set them up first (coupon rules, EMI offer, help chat answers, saved-cart link). In our demo store all 14 are on.

##### 4.8 Store features and other stores (pages 12 to 13)

To give the actions something **real** to do, the API has a small shop back end (`internal/shop`).

- **Orders.** An order is placed in **one database transaction** that checks the stock, adds the shipping fee (**Rs. 79 below Rs. 999**), redeems the coupon and lowers the stock. One transaction means it all happens or nothing happens: no order without stock, no coupon used twice. The payment step is simulated.
- **Coupons.** A **single-use** code tied to the shopper, by default **5% off up to Rs. 300**, valid for **30 minutes**. A shopper gets **at most one a week**, within the store's **daily budget**, and the cart must reach a minimum (**Rs. 1,499** by default). It is offered only in the high band.
- **Saved carts.** The cart becomes a **link that works for seven days**. In the demo store the shopper can also get it by e-mail, plus **one reminder** if they ask for it.
- **Delivery estimate.** The store shows an order-by time and delivery dates.
- **Help chat.** It answers common questions from the store's settings by **matching keywords**, **without a language model**. In the demo store MIRA only decides **when** to offer the chat, and the store's own chat opens.
- **Pay later.** The store's EMI (monthly instalment) message, shown only above its EMI minimum (Rs. 3,000 in the demo store).

**Other stores join as sites.** Each site has:

- a **public key** (the site key in the script tag) and a list of **allowed origins**;
- its own **settings**: which actions are on, links, coupon and pay-later rules, trust message, selection mode and model;
- its own **product feed**, so that conditions like "a cheaper similar product" and "low stock" use that store's real catalogue.

**Webhooks.** A store's back end can receive a webhook when **a decision is made**, **a cart is saved** or **a session is abandoned**.

- They go through an **outbox table** in PostgreSQL, so none are lost if the store's server is down.
- Each one has an **HMAC-SHA256 signature** made with a secret shared with the store, so the store can check that it really came from us and was not changed.
- A failed delivery is tried **five times over about two and a half hours**.
- The demo store's own receiver checks the signature and sends the saved-cart e-mail, plus one reminder if the shopper asked for it.

<a id="r2-c"></a>
#### 1.2.C How to explain your part of the report

**Opening (from stud_1's handover, about 15 seconds).**
> Chapter 4 follows one batch of events from the browser to the decision and back. I will cover the architecture, how events are collected, the fast path for one batch, the session state and the 25 features, the policy with its 14 actions, and the shop features that let other stores use the system.

**Figure 4.1 and Section 4.1 (about 45 seconds).**
> The project has four parts: the Next.js store and dashboard, the Go API, the Python pipeline and one shared file that defines the 25 features. The rule we designed around is that the shopper's request only touches memory, Valkey and the model. Every write to PostgreSQL goes through NATS to a background worker, so a slow database can never slow down the shopper. On the left of Figure 4.1 is the browser, in the middle the API's five steps, on the right the data stores, and at the bottom the offline pipeline that produces the ONNX model.

**Section 4.2 (about 45 seconds).**
> The SDK records 17 kinds of events, each with a random ID and the time in the browser. It batches them, up to 50 at a time, sends when ten are waiting or every five seconds, compresses larger requests, and retries failures. If the internet is gone, the events go back to the front of the queue, so they are delayed but not lost. Three events tell us the shopper may be leaving: IDLE after 30 seconds, EXIT_INTENT when the mouse leaves the window at the top, and SESSION_END when the page closes. Another store gets the same code as one file, mira.js.

**Section 4.3 and Figure 4.2 (about 1 minute).**
> A visit starts with a session token. The API checks the store's public key and the page's address, puts 10 percent of sessions into the holdout group and picks the model version. Then for each batch, Figure 4.2 shows the steps: check the token and limits, refuse a closed session with 409, drop duplicate event IDs with SETNX, sort the events by time and update the state, calculate the features if there is a model event, get the score with a 50 millisecond limit, and run the policy. The order is deliberate: we check for a closed session before marking IDs as seen, so the SDK can resend those events under a new session. If Valkey is down, the limits let requests through, because Valkey is only a cache.

**Section 4.4 and Table 4.1 (about 45 seconds).**
> The session state is a small struct in Valkey with counters and times. From it we calculate 25 features in seven groups: engagement, product interest, search, cart, checkout, inactivity and exit, and the stage of the session. They are defined once and written in both Go and Python, with three rules: use the time of the latest event, protect ratios for very short sessions, and use minus one for "not yet". A parity test replays the same events in two orders and checks that Go and Python agree.

**Section 4.6 and Table 4.2 (about 1 minute 15 seconds).**
> The policy first checks four gates: the session is active, at least five activity events, at most two actions per session and sixty seconds between them. Then the score is put into a band with the thresholds 0.65, 0.70 and 0.80. Exit intent raises the band if there is something to save, and a fallback score is always treated as low. The policy then lists the actions that are switched on, allowed in this band, whose condition is true using the store's real catalogue, and that the shopper has not already seen. Table 4.2 lists the 14 actions in the order the rules try them, from the help chat and the coupon down to a cart reminder. Ten percent of sessions are held out: their decision is saved but never shown.

**Section 4.8 (about 45 seconds).**
> To make the actions real, the API also runs a small shop back end: orders in one transaction with stock, shipping fee and coupon, single-use coupons with strict limits, saved carts as links, delivery dates and a keyword help chat without any language model. Other stores join as sites with their own key, allowed addresses, settings and product feed, and they can receive webhooks that go through an outbox and are signed with HMAC-SHA256.

**Handover to stud_3.**
> Two things in this pipeline need their own explanation: the model that gives the score, and how one action is chosen when several are possible. stud_3 will explain both, with the results.

<a id="r2-d"></a>
#### 1.2.D Viva questions and answers on your report sections

##### Basic questions

**Q: What are the four parts of your repository?**
A: `apps/web` (the Next.js store and admin dashboard), `apps/api` (the Go API), `ml` (the Python pipeline) and `schemas/features.json` (the shared feature list).

**Q: What is an SDK, and what does yours do?**
A: A software development kit: here, a small JavaScript library inside the store pages. Ours records 17 event types, gives each a random ID and the client time, batches them, compresses larger requests, retries failures, keeps an offline queue and shows the card or dialog that the API sends back.

**Q: How many events go in one batch, and when is it sent?**
A: Up to 50 events. A batch is sent when 10 are waiting or every 5 seconds, and important events like removing an item or buying go at once.

**Q: What is the session token?**
A: A JWT (a signed token) that the API gives to a new anonymous session, valid for four hours. Every batch must carry it, and all its events must belong to that session.

**Q: How many features do you use, and in how many groups?**
A: 25 features in seven groups: engagement (5), product interest (3), search (2), cart (6), checkout (3), inactivity, exit and recency (5), and progress (1).

**Q: List the three risk bands and what happens below them.**
A: Low from 0.65, medium from 0.70, high from 0.80. Below 0.65 nothing is shown.

**Q: How many actions are there, and how many in each band?**
A: 14: three high (help chat, coupon, save cart), five medium (assistance, trust, cheaper alternative, low stock, pay later) and six low (free-shipping progress, shipping info, delivery estimate, social proof, recommendation, reminder).

##### Conceptual questions

**Q: Why is the database kept off the request path?**
A: A database write took about 6 to 13 ms at p95 in our load tests, and much longer if the database is busy or far away. The shopper would wait for it. With NATS, the API publishes a message in microseconds and moves on, and a worker writes to PostgreSQL in the background.

**Q: What is the difference between an activity event and a model event?**
A: Activity events are the real shopping actions (11 types, including SESSION_START and PURCHASE); the policy waits for 5 of them, and `event_count` counts them. Model events are the 11 types that trigger a new score; they include IDLE and EXIT_INTENT but not PURCHASE or SESSION_END, because after those the outcome is already known.

**Q: What is training/serving skew, and how do you avoid it?**
A: It happens when the features computed during training differ from those computed live, so the model gets inputs it never learned from [25]. We avoid it with one shared definition (`schemas/features.json`), three strict rules (event time, safe ratios, −1 for "not yet"), and a parity test that must give the same values in Go and Python, even when events arrive in a different order.

**Q: Why do features use the time of the latest event and not the server clock?**
A: Because events can arrive late, twice or in a different order (retries, slow networks). With the server clock, the same events could give different features depending on when they arrived. With event time, the result depends only on what the shopper did. This follows the Dataflow model [21].

**Q: Why use −1 for "not yet" instead of 0?**
A: 0 seconds since the last product view would mean "just now", which is the opposite of "never". −1 is a value that cannot happen otherwise, so the model can tell the two cases apart.

**Q: Why does the policy have gates before looking at the risk?**
A: To protect the shopper's attention and to avoid acting on too little evidence. Even a high score should not produce a third pop-up, a pop-up within a minute of the last one, or a pop-up in the first seconds of a visit. These limits are also requirements in Table 3.1, tested by unit tests.

**Q: Why does exit intent override the score?**
A: It is the clearest sign that the shopper is leaving **right now**, and there is no second chance. So we raise the band, but only if there is something to save: to medium if a product was viewed, to high if the cart is not empty. The live model was trained before the `exit_intents` feature existed, so this rule is how exit intent counts today.

**Q: Why is a fallback score always treated as low?**
A: The rules-v1 fallback is much less reliable than the model (it reached only 20% of planned leavers in the experiment, Table 5.3). So when we are not sure, we only allow the lightest actions.

**Q: Why different actions for different bands?**
A: A low risk gets a light, useful nudge, like the free-shipping progress or a delivery date. A high risk, especially at the checkout, gets stronger help: the help chat, a coupon or saving the cart. The action also has to fit what the shopper is doing; a cart reminder makes no sense with an empty cart.

**Q: Why these 14 actions?**
A: They answer the common reasons for leaving [2]. **Cost:** free-shipping progress, shipping info, coupon, pay later, a cheaper alternative. **Doubt:** the trust message, the delivery estimate, social proof. **Needing help:** assistance and the help chat. **Saving for later:** save cart and the reminder. **Still browsing:** the recommendation and low stock. Each has a band and a condition, so it appears only when it fits.

**Q: What is the holdout group, and why is it assigned at the start of the session?**
A: 10% of sessions for which the decision is made and saved but never shown. It is assigned once, when the session starts, so the whole visit is either treated or not; a session cannot switch groups halfway, which would mix the comparison.

##### Technical questions

**Q: Walk me through Figure 4.2.**
A: Check the JWT, the rate limit, the size and gzip limits, and validate the events; load the state from Valkey or rebuild it from PostgreSQL; refuse a closed session with 409; drop event IDs already seen with SETNX; sort the events by time, apply them to the state and publish them to NATS; if there is a model event, calculate the features and get the score with a 50 ms timeout and the fallback; run the policy (gates, band, action, holdout), but never for a batch with SESSION_END; save the state, publish a snapshot and send the response.

**Q: Why is the 409 check before the duplicate check?**
A: If we marked the event IDs as seen first and then refused the batch because the session was closed, the SDK could never resend those events: under the new session they would look like duplicates and be dropped. Checking the status first means a refused batch leaves no trace, so the SDK can open a new session and send the same events again.

**Q: How do you detect duplicate events?**
A: Each event has a random ID from the SDK. The API writes each ID to Valkey with SETNX ("set if not exists") with a 24-hour expiry. If the ID was already there, the event is a duplicate and is skipped. In the database, inserts also use `ON CONFLICT DO NOTHING` (stud_4, Section 4.9), so a duplicate can never become a second row.

**Q: What happens if Valkey is down?**
A: Shopping does not stop. The duplicate check and the rate limits let requests through, because Valkey is only a cache and PostgreSQL holds the real data. Lost session state is rebuilt by replaying the session's events from PostgreSQL. A failure test stops the real Valkey and checks this (stud_4).

**Q: Why sort the events in a batch?**
A: Retries and the offline queue can deliver events out of order. Sorting by event time before applying them means the state, and so the features, are the same as if the events had arrived in order.

**Q: How long does applying an event take?**
A: Constant time: it updates a few counters, the cart and a few timestamps, whatever the length of the session.

**Q: What does the session state contain, and how long is it kept?**
A: Counters for each event type, the cart, the products viewed, the actions shown or dismissed, and the times of the first event, the last activity, the last product view, the last cart change and the checkout start. It is kept in Valkey under `session:{id}` for 30 minutes.

**Q: What does `cart_instability` measure?**
A: (Additions + removals) divided by the items now in the cart. A shopper who adds and removes many times but ends with one item has high instability, which can be a sign of hesitation.

**Q: What does `session_stage` encode?**
A: How far the shopper has got: 0 only browsing, 1 a product viewed, 2 items in the cart, 3 checkout started. It is 3 once the checkout has been opened; otherwise 2 while the cart has items (so it drops back to 1 if the cart is emptied); otherwise 1 if a product was viewed; otherwise 0.

**Q: How do the conditions of the actions get their facts?**
A: From the store's own catalogue and orders, through the API: add-ons that would reach free shipping, a similar product at least 20% cheaper, a product with 10 or fewer units left, a product that at least 3 carts got in the last 7 days. For another store, from its product feed.

**Q: Explain the order transaction.**
A: One database transaction checks the stock, adds the Rs. 79 shipping fee below Rs. 999, redeems the coupon and lowers the stock. Either everything is saved or nothing is, so an order can never be saved without stock, and a coupon can never be redeemed twice.

**Q: What is a webhook, and why is it signed?**
A: A message our API sends to the store's own server when something happens, for example "a cart was saved" or "a session with a cart was abandoned". It is signed with HMAC-SHA256 using a secret only we and the store know, so the store can check that it came from us and was not changed on the way.

**Q: What if the store's server is down when a webhook is sent?**
A: Webhooks first go into an outbox table in PostgreSQL, and a background sender delivers them. A failed delivery is tried five times over about two and a half hours.

##### Questions about tools and choices

**Q: Why Go for the API?**
A: Go is compiled and fast and uses little memory. Its goroutines make it easy to handle many requests at once. That matters on a free server with only 0.15 of a CPU and 512 MB of memory. ONNX Runtime can also be used from Go.

**Q: Why Next.js for the store?**
A: It is a React framework that is easy to deploy on Vercel's free plan, and one app can hold both the store and the admin dashboard.

**Q: Why Valkey for the session state?**
A: It keeps data in memory, so reading and writing take well under a millisecond. It also gives us SETNX for duplicates and counters for rate limits. Valkey is an open-source data store that works like Redis [42]; in the cloud we use Upstash Redis, which speaks the same protocol.

**Q: Why gzip in the SDK?**
A: A batch of 50 events with metadata can be several kilobytes. Compressing bodies over 1 KB saves data on slow mobile connections. The API limits the size after decompression to 256 KB, so a small compressed body cannot explode into a huge one.

**Q: Why JWT for the session token?**
A: The token is signed, so the API can check it without a database lookup, which keeps the fast path fast. It carries the session ID and expires after four hours.

##### How the parts work together

**Q: Where does your part hand over to the model, and what comes back?**
A: After the state is updated, if the batch has a model event, the API calculates the 25 features and calls the model assigned to the session (stud_3, Section 4.5). It gets back a probability, or the fallback score if the model is missing, fails or takes more than 50 ms, together with a flag saying whether the fallback was used. The policy then uses that score.

**Q: Where do the thresholds in your policy come from?**
A: From the threshold study in Section 5.3 (stud_3), which tested 37 sets and picked the one with the highest Youden's J per session.

**Q: What happens after the policy picks an action?**
A: The answer goes back in the same response, unless the session is in the holdout group. The decision, with the possible actions, the choice, its probability and the reason, is published to NATS and saved to PostgreSQL by the worker (stud_4, Section 4.9). The SDK later reports shown, clicked or dismissed.

##### Scenario and tricky questions

**Q: A shopper adds an item, then the internet drops for two minutes. What happens?**
A: The SDK's request fails, it retries up to three times with growing waits, then puts the events back at the front of the queue. When the connection returns, it sends them. If the session was closed in the meantime, the API replies 409; the SDK opens a new session and resends the same events, which are not treated as duplicates because the 409 check comes first.

**Q: The same batch arrives twice because of a retry. What happens?**
A: Every event ID in the second copy is already in Valkey, so SETNX fails and all events are skipped. The state and features do not change.

**Q: A shopper has viewed a few products but has an empty cart, and moves the mouse to close the tab. What can they see?**
A: Exit intent raises the band to medium (a product was viewed), but not to high, because the cart is empty. So only medium or low actions whose condition holds are possible, for example a cheaper alternative, low stock, assistance if they were comparing, or a recommendation. No coupon or saved cart: those need items in the cart and the high band. (All the gates must still pass: at least 5 activity events, fewer than 2 actions so far, 60 seconds since the last one.)

**Q: Can a shopper see the same action twice?**
A: No. An action already shown or dismissed in the session is never shown again, and there are at most 2 actions per visit.

**Q: Isn't the coupon just a discount for everyone?**
A: No. It appears only in the high band, only with a cart above the minimum, at most once a week per shopper, only within the store's daily budget, single-use and valid for 30 minutes. A store can also switch it off.

**Q: Aren't "low stock" and "social proof" pressure tactics?**
A: They can be if the numbers are fake. Ours come from the store's real stock (10 or fewer units left) and real carts (at least 3 in seven days), and the store can switch them off.

**Q: Does the help chat use AI?**
A: No. It answers common questions from the store's settings by matching keywords, without a language model. MIRA only decides **when** to offer it.

**Q: Are the orders and payments real?**
A: The order is real in our database (one transaction with stock, shipping fee and coupon). The payment step is simulated, so no real money is involved.

**Q: What stops another website from using a store's site key?**
A: The key is public, but the API accepts a new session only if the page's origin is on that store's list of allowed addresses, and a browser always sends the real origin. Every batch then needs the session's signed token.

<a id="r2-e"></a>
#### 1.2.E Key facts and numbers in your sections

**Key facts**

- 17 event types; 11 activity events; 11 model events.
- SDK: queue 200, batch ≤ 50, send at 10 or every 5 s, gzip > 1 KB, 3 tries, IDLE after 30 s, EXIT_INTENT at most once per 30 s.
- Token: JWT, 4 hours. Valkey: `session:{id}`, 30 minutes; event IDs 24 hours.
- Limits: 64 KB (256 KB unzipped), 50 events, 10 metadata keys and 1 KB; per session 120 event and 30 store requests per minute; per IP 20 new sessions and 5 admin logins per minute.
- 25 features in 7 groups (5, 3, 2, 6, 3, 5, 1).
- Gates: active, ≥ 5 activity events, ≤ 2 actions, ≥ 60 s apart; none at SESSION_END.
- Bands 0.65 / 0.70 / 0.80; demo mode 0.30 / 0.45 / 0.60, 3 events, 3 actions, 20 s, no holdout.
- 14 actions: 3 high, 5 medium, 6 low. Coupon 5% up to Rs. 300, 30 min, one a week, cart ≥ Rs. 1,499. Free shipping from Rs. 999, else Rs. 79. Pay later from Rs. 3,000 (demo store). Saved cart link 7 days.
- Webhooks: outbox, HMAC-SHA256, 5 tries over about 2.5 hours.

---

<a id="r3"></a>
### 1.3 stud_3: Sections 4.5, 4.7 and 5.1 to 5.6

<a id="r3-a"></a>
#### 1.3.A Your sections of the report

| Section | Pages | Contents |
|---|---|---|
| 4.5 Model training and serving | 10 to 11 | The dataset, the split, the three models, no class weights, the ONNX export, the 50 ms limit, the rules-v1 fallback, a store's own model (REES46 base, fine-tuning, upload, challenger) |
| 4.7 Choosing the action | 12 | Fixed rules, the random test, the learning mode (situations, 1/p weights, expected purchases, prior, switching rule, 5% tries), replay on logs, the earlier Thompson sampling |
| 5.1 Experimental setup and dataset | 15 | The simulator, the five personas (**Table 5.1**), the two simulator versions, the December dataset |
| 5.2 Model comparison | 16 | **Table 5.2**, the random baseline, the threshold-0.5 numbers, feature importance, the ONNX check, the mid-term comparison, the per-persona warning |
| 5.3 Calibration and thresholds | 16 to 17 | Brier and ECE, the reliability curve (**Figure 5.1a**), the threshold study (**Figure 5.1b**) |
| 5.4 Holdout experiment | 17 to 18 | The planned experiment, its result, the true effect, the model against the fallback rules (**Table 5.3**) |
| 5.5 Real shopper data and a model per store | 18 to 19 | REES46, the base model, the demo store results, the data-scarcity study (**Table 5.4**), the pause experiment |
| 5.6 Choosing the action: policy experiments | 19 | Six selection modes on the same shoppers (**Table 5.5**), what won and why, the replay checks, the cost of learning |

<a id="r3-b"></a>
#### 1.3.B Detailed understanding of your sections

##### 4.5 Model training and serving (pages 10 to 11)

**Where the training data comes from.** The simulator (Section 5.1) uses the real API and logs the persona and the planned outcome of every session. After the sessions finish, the **dataset builder** replays every finished session and, after each **model event** (11 of the 17 event types), writes **one row**: the 25 features of the events seen so far, and the label of the whole session (1 abandoned, 0 converted).

- *Why one row per model event, not one per session?* In a live store we must predict **during** the session, from a partial history. So we train on snapshots of partial histories.
- **No label leakage.** PURCHASE and SESSION_END never create a row, and the session status is never a feature, so the answer cannot sneak into the inputs. (A row written right after PURCHASE would make the problem trivial and the model useless live.)

**The split.** The rows are split **70 / 15 / 15** with `GroupShuffleSplit` on the **session ID**, so all rows of one session stay in **one** set. Rows of the same session are very similar; if they were in both training and test, the test score would look better than it really is.

**The three models**

| Model | Settings | In simple words |
|---|---|---|
| Logistic regression | Standard scaling | A straight-line (linear) model that turns a weighted sum of features into a probability. Our baseline |
| Random forest [9] | 200 trees, maximum depth 10, at least 5 samples per leaf | Many decision trees, each trained on a random sample of rows and random subsets of features; the forest averages them ("bagging") |
| XGBoost [10] | 300 trees of depth 5, learning rate 0.05, row and column sampling 0.9 | Trees built one after another, each fixing the mistakes of the earlier ones ("boosting"), with regularisation |

We used these **fixed, standard settings** and did **not** run a hyperparameter search.

**No class weights.** At the mid-term we trained with **balanced class weights**. In our data abandonment is already the **bigger** class (61% of rows), and the weighting pushed every score about **0.1 below the real abandonment rate**. That is a problem for fixed score bands, so we removed the weights.

**Export to ONNX.** The model with the best **validation PR-AUC** is exported to ONNX. The export **stops with an error** if the ONNX and Python probabilities differ by 10⁻⁴ or more on 2,000 rows. (The real difference was at most 2.7 × 10⁻⁷.)

**Serving inside the Go API**

- Each prediction runs with ONNX Runtime **in its own goroutine**, and the request waits **at most 50 ms**.
- The result goes into a **channel with a buffer of one**. If the model finishes late, it can still drop its value into the buffer and exit, instead of getting stuck forever waiting for someone to read it (that would leak goroutines).
- If there is **no model**, the call **fails** or the **time runs out**, the API uses **rules-v1**:

| Signal | Added to the starting score of 0.20 |
|---|---|
| an IDLE event | +0.20 |
| 60 seconds without activity | +0.15 |
| leaving the checkout | +0.20 |
| removing an item from the cart | +0.10 |
| 2 minutes or more in the checkout | +0.10 |
| 2 minutes of browsing without viewing a product | +0.10 |

  The result is kept between 0.05 and 0.95. The policy always treats a fallback score as low (Section 4.6).
- Every stored prediction records the **model version**, **how long it took** and **whether the fallback was used**.

*Why the time limit (Clipper [23], tail latency [24]):* a rare slow call should not make the shopper wait. In all our load tests the fallback count was 0.

**A store's own model**

1. **Base model on real shoppers.** An XGBoost model trained on the public REES46 dataset [40]. Its sessions are cut at **gaps of one hour** and turned into the **same 25 features** (REES46 records no searches and no checkout steps, so those features carry no information there).
2. **Fine-tuning** with `sites/finetune.py`. It trains **two** models on the store's own sessions: one **from scratch** and one that **continues boosting from the base model** [41] (it keeps the base model's trees and adds new trees that learn from the store's data). It keeps the one with the better **validation PR-AUC**.
3. **Calibration only if it helps.** Platt scaling [17] is kept only if it **lowers the validation Brier score**.
4. **The store's own thresholds** from a threshold study like the one in Section 5.3.
5. **Upload.** The script uploads the model through the admin API, which **loads it once to check it**, **refuses unknown features** and stores it in PostgreSQL.
6. **Rollout.** The store can make it **active**, or test it as a **challenger** on a share of new sessions. Each session keeps one model for the whole visit. Going back to the old model is **one setting**.

##### 4.7 Choosing the action (page 12)

When the policy (Section 4.6, stud_2) has several possible actions, the store's **selection mode** picks one. Every decision logs the possible actions, the choice and the **probability (propensity)** of that choice.

| Mode (name on the Settings page) | How it picks | Logged probability (k = number of options) |
|---|---|---|
| Fixed rules ("Fixed rules"), the default | The first possible action in the order of Table 4.2 | 1 |
| Random test ("Random test") | Any possible action, or "show nothing", with equal chance | 1 / k |
| Learning mode ("Learning from your rules") | Starts from the rules' choice; switches only when another action is very likely to sell more; tries a random option in 5% of decisions | 0.95 + 0.05 / k for its main choice; 0.05 / k for any other option |

In the random test and the learning mode, **"show nothing" is one of the options**, because showing nothing is a real choice: some shoppers buy anyway, and an action can also annoy.

**How the learning mode works, step by step**

1. **Situations.** Every decision belongs to a situation: the shopper's **stage** (browsing, cart or checkout) and **behaviour** (going straight ahead, comparing or hesitating).
2. **Pairwise comparison with the rules.** In each situation, it compares every other possible action with the **rules' choice**, using every logged decision in that situation in which **both** actions were possible.
3. **Weights of 1/p.** Each decision is weighted by 1/p, where p is the logged probability of its action [34]. An action chosen rarely counts more each time it was chosen, so the comparison stays fair.
4. **Purchases against what was expected.** Each purchase is counted against the purchase rate of shoppers with a **risk score in the same tenth** and the **same trigger event**. Shoppers who would have bought anyway add less noise.
5. **A careful start.** Until there is evidence, both actions count as **equal, worth ten decisions each** (a prior).
6. **The chance that it sells more.** From the weighted gains and their spread, it estimates the gain of the other action over the rules' choice and the chance that this gain is above zero (a normal approximation).
7. **The switching rule.** It switches only when an action is at least **1 − 0.05/m** likely to sell more, where m is the number of actions compared. For five actions that is 99%. If several pass, it takes the one with the largest gain. *Why divide by m?* The more actions you compare, the more likely one looks better by pure luck. Raising the bar with m (a Bonferroni-style correction) keeps the chance of a false switch at about 5% overall.
8. **Keep learning.** In **5%** of decisions it tries an option at random.

**Checking other policies on the logs.** Because each decision stores the possible actions, the choice and its probability, the evaluation scripts can replay other policies on the logs with **inverse propensity scoring (IPS)**, its **self-normalised** form (SNIPS) [35] and the **doubly robust** estimator [36].

**The earlier version** learned with **Thompson sampling** [33]. Section 5.6 explains why we replaced it.

##### 5.1 Experimental setup and dataset, and Table 5.1 (page 15)

**The simulator** (`ml/simulator`) creates shoppers that use the store **through the real HTTP API**, so their requests go through the same code as a real browser. Each simulated shopper belongs to one of five personas:

- **Window shoppers** look around and rarely buy.
- **Focused buyers** go almost straight to the checkout.
- **Comparers** open many products.
- **Cart abandoners** fill the cart and leave.
- **Checkout hesitators** reach the checkout and then pause or leave.

**The planned outcome.** Before a session starts, the simulator decides whether the shopper **plans to buy**, using the persona's purchase probability. This is the ground truth we later compare with.

**Two versions of the simulator** (the actions need an effect, or there would be nothing to measure):

| Version | Used in | How shoppers react to actions |
|---|---|---|
| First | Sections 5.2 to 5.4 | One click probability per persona. A shopper who planned to leave but clicked then bought with probability 0.15 |
| Second | Section 5.6 | Each persona has its own click probability **for each action** and its own chance of buying after a click. A focused buyer who ignores a high-priority dialog leaves instead of buying in 5% of cases. 70% of leaving shoppers show exit intent first |

**We chose all these values ourselves**, so the experiments test whether the system can **find and use** an effect we built in, not whether the effect exists in real life.

**Table 5.1, the personas**

| Persona | Share | Purchase probability | Click probability (first version) | Strongest actions in the second version (click / buy after click) |
|---|---|---|---|---|
| Window shopper | 0.30 | 0.03 | 0.25 | Coupon 0.35 / 0.10 |
| Focused buyer | 0.20 | 0.85 | 0.50 | Delivery date 0.40 / 0.15 |
| Comparer | 0.20 | 0.45 | 0.45 | Compare help 0.50 / 0.25, cheaper product 0.45 / 0.30 |
| Cart abandoner | 0.15 | 0.15 | 0.35 | Coupon 0.60 / 0.40, free-shipping progress 0.55 / 0.35 |
| Checkout hesitator | 0.15 | 0.30 | 0.40 | Help chat 0.60 / 0.35, trust 0.50 / 0.30 |

A useful check: the planned purchase rate is 0.30×0.03 + 0.20×0.85 + 0.20×0.45 + 0.15×0.15 + 0.15×0.30 ≈ **33.7%**. The holdout group's overall conversion in the holdout experiment was **33.8%**, which matches. (The holdout group sees no actions, so it should convert at the planned rate.)

**Where we measured:** unless stated otherwise, on one laptop (Intel Core i7-1185G7, Windows 11 with WSL 2).

**The December dataset:** 3,000 simulated sessions (random seed 2026) → **60,652 rows**, one per model event; **61.1%** of rows belong to abandoned sessions. Split by session: **2,100** training sessions (42,107 rows), **450** validation sessions (9,315 rows) and **450** test sessions (9,230 rows).

##### 5.2 Model comparison, and Table 5.2 (page 16)

These models were trained **before** the `exit_intents` feature was added, so they use the other **24 features**. The API gives every model only the features named in its metadata.

**Table 5.2** (positive class: abandoned; precision, recall and F1 at a threshold of 0.5):

| Model | Split | ROC-AUC | PR-AUC | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| Logistic regression | Validation | 0.641 | 0.714 | 0.636 | 0.925 | 0.754 |
| Logistic regression | Test | 0.625 | 0.692 | 0.630 | 0.920 | 0.748 |
| Random forest (selected) | Validation | 0.686 | 0.743 | 0.642 | 0.919 | 0.756 |
| Random forest (selected) | Test | 0.670 | 0.725 | 0.640 | 0.915 | 0.753 |
| XGBoost | Validation | 0.687 | 0.742 | 0.648 | 0.898 | 0.753 |
| XGBoost | Test | 0.665 | 0.722 | 0.642 | 0.885 | 0.745 |

**How to read it**

- **Choosing the model:** the random forest had the best **validation** PR-AUC (0.743); XGBoost was almost the same (0.742); both clearly beat logistic regression (0.714). We choose on validation, never on test, so the test numbers stay a fair final check.
- **ROC-AUC in simple words:** pick one abandoned and one converted session at random; ROC-AUC is the chance that the model gives the abandoned one the higher score. 0.5 is a coin toss, 1.0 is perfect. Ours is 0.670 on test.
- **PR-AUC in simple words:** how precise the model stays as it tries to catch more and more of the abandoned sessions. A random ranking scores the **share of positives**: 59.8% of test rows are abandoned, so random = 0.598 [13]. Ours is 0.725: a **real but moderate** improvement.
- **At threshold 0.5** the model flags most rows: it catches **5,047 of 5,515** abandoned test rows (recall 0.915) but also flags **2,844 of 3,715** converted rows (precision 0.640, F1 0.753). That is why the policy uses **higher thresholds**. As a confusion matrix: 5,047 true positives, 468 false negatives, 2,844 false positives, 871 true negatives.
- **Most important features:** `searches_per_minute` (0.148), `search_count` (0.129), `session_duration_sec` (0.100), `events_per_minute` (0.081).
- **ONNX matches Python:** the largest difference is 2.7 × 10⁻⁷.
- **The mid-term model:** its test ROC-AUC was 0.739, but on a much smaller split (154 test sessions). On the **new** test sessions it reaches only **0.661**. So the lower numbers now come from **harder data**, not a worse model.
- **The per-persona warning:** inside one persona the ROC-AUC is only **0.50 to 0.60**, close to chance. Most of the skill comes from **recognising the persona** (for example the many searches of a window shopper), not from spotting hesitation inside a persona. This follows from how our simulator decides the outcome (at random within a persona), and it is the clearest warning against reading these numbers as real-world accuracy [39].

##### 5.3 Calibration and thresholds, and Figure 5.1 (pages 16 to 17)

The policy compares scores with **fixed thresholds**, so the scores must **mean what they say**.

- **Brier score** = the average of (score − real outcome)². Lower is better. The selected model: **0.217**, against **0.241** for always predicting the base rate [15].
- **ECE (expected calibration error)** = split the scores into 10 equal bins, compare the average score with the real abandonment rate in each bin, and take the weighted average gap. **0.035**, against **0.083** for the mid-term model [16]. So the scores are, on average, about 3.5 percentage points from reality.
- **Figure 5.1a, the reliability curve:** for each score bin, the average predicted score (x-axis) against the real abandonment rate (y-axis). A perfectly calibrated model lies on the diagonal. Most rows have scores between 0.4 and 0.9, and there the curve stays **close to the diagonal**.
- So we did **not** add a calibration step such as Platt scaling or isotonic regression [14].

**The threshold study.** At the mid-term the thresholds (0.40, 0.65, 0.80) were set by hand. This time:

1. We replayed the **validation sessions** through the policy gates for **37 sets of thresholds**: the low threshold from 0.40 to 0.75 and the medium threshold from 0.65 to 0.85, in steps of 0.05. That is 8 × 5 = 40 pairs, minus the 3 where the low threshold would be above the medium one, leaving 37. (The high threshold stayed 0.80.)
2. For each set we measured the share of **abandoning** sessions that would get at least one action and the share of **converting** sessions that would get one.
3. We picked the set with the highest **Youden's J** = (abandoning reached) − (converting reached), **at session level** [19].

**Figure 5.1b** plots abandoning sessions reached against converting sessions reached, one line per medium threshold. The best set is the one furthest above the diagonal.

| Thresholds | Abandoning reached (validation) | Converting reached (validation) | Youden J (test) | Actions per session (test) |
|---|---|---|---|---|
| 0.40 / 0.65 / 0.80 (old) | 96.5% | 63.0% | 0.303 | 1.41 |
| **0.65 / 0.70 / 0.80 (new)** | **92.3%** | **50.3%** | **0.399** | **1.15** |

In simple words: the new thresholds still reach about 92% of the leavers but disturb far fewer buyers: 12.7 points fewer converting sessions for only 4.2 points fewer abandoning ones. They became the defaults in the API.

##### 5.4 Holdout experiment, and Table 5.3 (pages 17 to 18)

**Why a separate experiment?** In the 3,000-session training run, with the default **10% holdout**, treated sessions with a decision converted at 25.6% and holdout sessions at 21.8%, but with only **179 holdout sessions** the difference was **not significant (p = 0.26)**.

**The design, fixed before the run** (so we could not choose the analysis after seeing the data [29]):

- **When:** 3 December, **before the 14 actions existed**, with the **four message types** of the first policy and the **first version** of the simulator. It tests the model, the thresholds and our way of measuring.
- **Setup:** the API with the new model and thresholds, a **50% holdout**, **5,000** simulated sessions (seed 4040).
- **Main metric:** the conversion rate of sessions with **at least one decision**, treated against holdout. (Sessions that never reach a decision are treated the same in both groups and only add noise. Holdout sessions also get a decision, just never shown, so we compare like with like.)
- **Tests:** a two-sided **two-proportion z-test** and **Fisher's exact test** at α = 0.05 [30].
- **Sample size:** the effect we had programmed was about **4.5 points**; about **1,400 sessions with a decision in each group** give roughly **80% power** (an 80% chance of detecting an effect that size if it is there).

**The result**

| Group | Sessions with a decision | Converted | Conversion |
|---|---|---|---|
| Treated | 1,643 | 390 | 23.7% |
| Holdout | 1,527 | 262 | 17.2% |

- **Difference: +6.6 percentage points** (95% CI 3.8 to 9.4; z = 4.58; p = 4.7 × 10⁻⁶). Fisher's exact test gives the same p-value.
- **The true effect** from the simulator's log: **111 treated sessions (6.8% of 1,643)** were turned into purchases by a click, and none in the holdout group. **We measured 6.6, the truth was 6.8.** This is the main point: our measurement works.
- **All finished sessions:** the difference shrinks to **2.1 points (p = 0.12)**, not significant, because about a third of the sessions never get a decision and dilute the effect.

**Table 5.3, the model against the fallback rules** (the same experiment without a model file, so every score came from rules-v1):

| Measure | Model | Fallback rules |
|---|---|---|
| Sessions with an intervention decision | 63.4% | 18.5% |
| Planned abandoners / buyers reached | 78.1% / 33.1% | 20.0% / 15.6% |
| Interventions per session | 0.90 | 0.29 |
| Treated sessions turned into purchases | 111 | 26 |
| Lift for sessions with a decision | **+6.6 points (p < 0.001)** | **+1.1 points (p = 0.73)** |

With a threshold of 0.65 the rules fire only when **several signals add up**, such as inactivity together with leaving the checkout. They reached **97.5% of the checkout hesitators** but **none** of the cart abandoners or window shoppers, and their gain was not significant. So **most of the 6.6 points come from the model**.

##### 5.5 Real shopper data and a model per store, and Table 5.4 (pages 18 to 19)

- **REES46** [40]: a public dataset of view, cart and purchase events from a large multi-category online store. We **streamed** the start of its October 2019 file without keeping a copy. Its **2.4 million events** gave **40,000 sessions** (every session with a cart, plus 10% of the browsing sessions with at least three views) and **679,206 feature rows**.
- **The base model:** XGBoost, which **stopped early at 137 trees** (training stops when the validation score stops improving). Test **ROC-AUC 0.692, PR-AUC 0.881, ECE 0.004**. The PR-AUC looks high only because **80%** of these rows are abandoned, so a random guess already gets about 0.80.
- **On our demo store** (19,380 simulated sessions):

| Model | ROC-AUC | PR-AUC | Notes |
|---|---|---|---|
| REES46 base model alone | 0.518 | 0.626 | Close to chance: the shops are very different |
| Trained on the store's sessions only | 0.709 | 0.791 | ECE 0.008 |
| REES46 base, fine-tuned on the store | 0.707 | 0.789 | Equal to store-only |

  *Why the base model fails alone:* real shoppers pause much more (3.4 idle periods per session against 1.0 in our simulator), and REES46 has no searches or checkout steps, while our store's model relies a lot on searches.
- The pipeline therefore picked the **store-only model**, without Platt scaling, with thresholds of **0.75, 0.85 and 0.85**. In our local setup it was uploaded through the admin API and served the demo store. **The live deployment still uses the random forest** of Section 5.2.

**Table 5.4, when does pretraining help?** Test PR-AUC with only part of the store's training sessions (mean of three random draws below 100%):

| Store training sessions | Store data only | REES46 base, fine-tuned |
|---|---|---|
| 271 (2%) | 0.732 | **0.741** |
| 678 (5%) | 0.763 | **0.771** |
| 1,356 (10%) | 0.776 | **0.779** |
| 3,391 (25%) | 0.785 | 0.785 |
| 6,783 (50%) | 0.789 | 0.787 |
| 13,566 (100%) | 0.791 | 0.789 |

So pretraining on real shoppers helps while the store has **fewer than about 1,500 sessions**, and makes no difference after that. The gain is small because REES46 is a very different shop.

**Was it only the pauses?** We made the simulator take its pauses from the **244,897 pauses** between product views in REES46 (median 31 s). Idle periods per session rose from 1.0 to **4.0** (REES46: 3.4) on the same 8,000 shoppers, but the base model's ROC-AUC rose only from **0.521 to 0.534**. So the shops differ mainly in **what** the shoppers do, not in **how long** they wait.

##### 5.6 Choosing the action: policy experiments, and Table 5.5 (page 19)

**Why:** with the second version of the simulator, the best action depends on the shopper (a cart abandoner responds best to a coupon, a checkout hesitator to the help chat). So the choice of action matters.

**Setup:** every selection mode ran on the **same 10,000 simulated shoppers** (seed 2027), with the random forest, a **10% holdout** and the old fixed pauses. The simulator knows each shopper's planned outcome, so we can count **exactly** how many purchases the interventions added or lost. Since every run met the same shoppers, two runs can be compared **shopper by shopper with a bootstrap**.

**Table 5.5**

| Selection mode | Purchases added per 100 treated sessions (95% CI) | Purchases per 100 decisions |
|---|---|---|
| Random test | +2.06 (1.76 to 2.36) | 1.89 |
| Thompson sampling, started from a random test | +2.68 (2.33 to 3.02) | 2.33 |
| Thompson sampling from zero | +2.43 (2.11 to 2.76) | 2.12 |
| **Fixed rules** | **+3.35 (2.97 to 3.73)** | **3.02** |
| Learning from the rules, from zero | +3.22 (2.84 to 3.59) | 2.96 |
| **Learning from the rules, after random tests of 54,207 decisions** | **+3.70 (3.31 to 4.09)** | **3.32** |

**What it means**

- **Fixed rules beat Thompson sampling** by 0.70 (started from a random test) and 0.91 (from zero) purchases per 100 sessions (p < 0.001). Thompson sampling did learn, but **too slowly**: the effect of an action is a few points on purchase rates of 20 to 40%. So we **replaced** it with the learning mode, which starts from the rules.
- **Learning from zero** never switched in 10,000 sessions and stayed **0.10** behind the rules: the cost of its 5% tries.
- **After five random tests on other shoppers (54,207 decisions)**, the learning mode beat the fixed rules on the same shoppers by **0.27 purchases per 100 sessions (95% CI 0.10 to 0.44, p = 0.002)**. It switched in **5.6%** of decisions, for example to the delivery date instead of shipping information for hesitating shoppers at the checkout, and its **two wrong switches out of ten** cost only 0.01 per 100 decisions.
- **Checking on the logs works, roughly.** Replaying the random logs had predicted **3.39** purchases per 100 decisions, close to the **3.32** measured. On a smaller run, IPS, SNIPS and doubly robust put the rules at **21.1%, 21.5% and 21.3%**, against **23.3%** measured: useful but a little low.
- **The random tests were expensive.** Worth 1.9 purchases per 100 decisions against 3.0 for the rules, they cost about **590 purchases**, which a gain of 0.3 per 100 decisions pays back only after about **200,000 decisions**. Even the best action for each situation would be worth about **4.5** per 100 decisions, and the ideal action for each persona **4.9**.
- **Conclusion: a large store can afford to learn, while a small store should keep the rules.**

<a id="r3-c"></a>
#### 1.3.C How to explain your part of the report

**Opening (after stud_2's handover, about 15 seconds).**
> I will explain how the risk score is produced and how one action is chosen, and then the experiments: the simulator, the model results, calibration and thresholds, the holdout experiment, the real REES46 data and the comparison of ways to choose the action.

**Section 4.5 (about 1 minute).**
> We build the training data by replaying every finished session and writing one row after each model event, with the features so far and the session's final label. That teaches the model to judge a partial visit, which is what it sees live. We never write a row after PURCHASE or SESSION_END, so the answer cannot leak in. The split is by session, so one session's rows are never in both training and test. We trained logistic regression, a random forest and XGBoost with fixed settings, without class weights because they pushed the scores about 0.1 too low. The best model by validation PR-AUC is exported to ONNX, and the export checks that ONNX and Python agree. In Go, each prediction runs in its own goroutine with a 50 millisecond limit; if it is late or missing, simple rules give the score. A store can also get its own model: a base model on real REES46 shoppers, fine-tuned on the store's sessions, uploaded through the admin API and tested as a challenger.

**Section 4.7 (about 1 minute).**
> When several actions are possible, the store chooses how one is picked. Fixed rules take the first in the table. A random test picks any option, including showing nothing, with equal chance. The learning mode starts from the rules' choice. In each situation, defined by the shopper's stage and behaviour, it compares each other action with the rules' choice on past decisions, weighting each decision by one over its logged probability and counting purchases against what a similar shopper would have done anyway. It switches only when another action is at least 1 minus 0.05 over m likely to sell more, so about 99 percent for five actions, and it tries something random 5 percent of the time. Because every decision logs its probability, we can also replay other policies on the logs.

**Sections 5.1 to 5.3 (about 1 minute 30 seconds).**
> We had no real store, so our simulator creates shoppers of five personas who use the real API, and decides in advance whether each one plans to buy. That planned outcome is our ground truth. The December dataset has 3,000 sessions and about 60,000 rows. In Table 5.2 the random forest and XGBoost are almost tied and both beat logistic regression; we chose the random forest by validation PR-AUC. A random ranking would get 0.5 ROC-AUC and 0.598 PR-AUC, so our 0.670 and 0.725 are real but moderate. One honest warning: inside one persona the model is close to chance, so it mainly recognises shopper types. Calibration is good: the ECE is 0.035, down from 0.083, so a score of 0.7 means about 70 percent, which the fixed thresholds need. We then tested 37 threshold sets and picked 0.65, 0.70 and 0.80 by Youden's J, which reach 92 percent of leavers and far fewer buyers than before.

**Section 5.4 (about 1 minute).**
> Our first holdout was too small, so we planned a separate experiment and fixed the analysis before running it: 5,000 sessions, half held out, the z-test and Fisher's test. Treated sessions with a decision converted at 23.7 percent, the holdout at 17.2 percent, a gain of 6.6 points with p below 0.001. The simulator's log says the true effect was 6.8 points, so the measurement works. With the fallback rules instead of the model the gain was only 1.1 points and not significant, because the rules reached only 20 percent of planned leavers.

**Sections 5.5 and 5.6 (about 1 minute 15 seconds).**
> From the public REES46 data we built 40,000 real sessions and a base model with a ROC-AUC of 0.69. On our store it was close to chance alone, because the shops are very different, but as a starting point it helped while the store had fewer than about 1,500 sessions, as Table 5.4 shows. Finally, Table 5.5 compares six ways of choosing the action on the same 10,000 shoppers. The fixed rules beat a random test and Thompson sampling, because purchases are a slow, noisy signal. Our learning mode beat the rules by 0.27 purchases per 100 sessions, but only after random tests of 54,207 decisions that cost about 590 purchases. So a small store should keep the rules. All these effects were programmed by us in the simulator, so they show that our method works, not how real shoppers behave.

**Handover to stud_4.**
> That is the evidence that the model and the decisions work. stud_4 will show how the system behaves in practice: storage and failures, speed under load, the free deployment and the tests.

<a id="r3-d"></a>
#### 1.3.D Viva questions and answers on your report sections

##### Basic questions

**Q: Which three models did you compare, and which did you choose?**
A: Logistic regression, a random forest and XGBoost. We chose the random forest because it had the best validation PR-AUC (0.743), with XGBoost almost the same (0.742).

**Q: What is your test ROC-AUC and PR-AUC?**
A: 0.670 and 0.725 for the random forest on 450 test sessions (9,230 rows). A random guess would get 0.5 and 0.598.

**Q: How many sessions and rows are in your dataset?**
A: 3,000 simulated sessions (seed 2026), 60,652 rows, 61.1% from abandoned sessions; split 2,100 / 450 / 450 sessions.

**Q: What are your five personas?**
A: Window shopper (30%, buys 3%), focused buyer (20%, 85%), comparer (20%, 45%), cart abandoner (15%, 15%) and checkout hesitator (15%, 30%).

**Q: What was the result of the holdout experiment?**
A: +6.6 percentage points for sessions with a decision (23.7% treated against 17.2% holdout, 95% CI 3.8 to 9.4, p = 4.7 × 10⁻⁶), against a true effect of 6.8 points in the simulator.

##### Conceptual questions

**Q: Why one row per model event instead of one row per session?**
A: In a live store we must predict **during** the session, from a partial history. So we train on snapshots: after each model event we take the features from the events so far and give them the label of the whole session.

**Q: What is label leakage, and how did you prevent it?**
A: When information about the answer sneaks into the inputs, so the model looks good in testing but fails live. We never create a row from PURCHASE or SESSION_END, and the session status is never a feature.

**Q: Why split by session with GroupShuffleSplit?**
A: Rows from the same session are very similar. If some were in training and others in test, the model would partly "remember" the session and the test score would be too optimistic. Grouping by session ID keeps all of a session's rows in one set.

**Q: What is calibration, and why does it matter more than AUC for you?**
A: Calibration means the scores match reality: of all sessions scored about 0.7, about 70% really end without a purchase. Our policy uses fixed thresholds (0.65, 0.70, 0.80). With a badly calibrated model, the bands would not mean what we think, even if the ranking (AUC) were good.

**Q: Why did removing class weights improve calibration?**
A: Class weights give the smaller class more importance. In our data abandonment is already the bigger class (61%), and the weighting pushed every score about 0.1 below the real rate. Without weights the scores match reality much better (ECE 0.083 → 0.035).

**Q: Why did you not use Platt scaling or isotonic regression?**
A: Because the scores were already close to reality (ECE 0.035, reliability curve near the diagonal where most rows are). An extra step would add complexity for little gain. For a store's own model, Platt scaling is kept only if it lowers the validation Brier score.

**Q: Explain Youden's J in simple words.**
A: J = the share of leavers we reach minus the share of buyers we disturb. It rewards reaching leavers and punishes disturbing buyers equally. The best threshold set has the highest J.

**Q: Why measure only sessions with a decision in the experiment?**
A: Sessions that never get a decision (for example they leave after 3 events) are treated exactly the same in both groups, so they add only noise. Because holdout sessions also get a decision, just never shown, the two groups are compared like with like.

**Q: What does a p-value of 4.7 × 10⁻⁶ mean?**
A: If the actions had no effect at all, a difference this large would happen by luck only about 5 times in a million. So the result is significant.

**Q: What does the 95% confidence interval of 3.8 to 9.4 mean?**
A: The true difference is very likely between 3.8 and 9.4 points. The whole range is above zero, so the effect is clearly positive.

**Q: What is power, and why 80%?**
A: Power is the chance of detecting a real effect of a given size. 80% is the usual target. With about 1,400 sessions with a decision per group, we had about 80% power for a 4.5-point effect.

**Q: What is a multi-armed bandit?**
A: Imagine a row of slot machines that pay out at different, unknown rates. Every time you play one, you learn a little about it, but you lose the chance to play a better one. You must balance **exploring** (trying to learn) and **exploiting** (playing the one that looks best). Choosing which action to show is the same problem, because you only see the result of the action you actually showed.

**Q: What is Thompson sampling, and why did you replace it?**
A: For each action it keeps a belief about its success rate. Each time, it draws a random guess from every belief and picks the action with the highest guess, so actions that look good are chosen more, but uncertain ones still get tried [33]. In our tests it learned too slowly: the actions differ by only a few points on purchase rates of 20 to 40%, so it kept showing weaker actions for a long time, and the fixed rules beat it (Table 5.5). So we built a learning mode that **starts** from the rules.

**Q: Why weight by 1/p?**
A: Because different actions were chosen with different probabilities. If an action was chosen with probability 0.25, each of its results stands for four decisions. Without the weighting, the actions the mode already likes would look better just because they were shown more often. This is inverse propensity scoring [34].

**Q: Why count purchases "against what was expected"?**
A: Some shoppers buy anyway. If we just counted purchases, an action that happened to be shown to easy buyers would look good. Subtracting the expected purchase rate for a shopper with a similar risk score and the same trigger event removes much of that noise, so fewer decisions are needed to see a real difference.

**Q: Why "1 − 0.05/m"?**
A: The more actions you compare, the more likely one of them looks better by luck. Dividing 0.05 by the number of comparisons (a Bonferroni-style correction) keeps the overall chance of a false switch at about 5%. For five actions the bar is 99%.

**Q: Why 5% tries?**
A: So the mode keeps learning after it has picked a favourite. The cost is small: from zero, the learning mode stayed only 0.10 purchases per 100 sessions behind the rules.

**Q: What are IPS, SNIPS and doubly robust?**
A: Three ways to estimate from the logs how another policy would have done, without running it. **IPS** weights each logged result by 1/p [34]. **SNIPS** divides by the sum of the weights, which makes it more stable [35]. **Doubly robust** adds a model of the reward and uses the weights only to correct that model's errors [36]. On our logs all three put the rules at 21.1% to 21.5%, against 23.3% measured: useful but a little low.

**Q: What is transfer learning here, and what does "continued boosting" mean?**
A: Transfer learning reuses a model trained on one domain (REES46 shoppers) for another with less data (a new store) [41]. With XGBoost, continued boosting keeps the base model's trees and adds new trees trained on the store's data, so the store's model starts from what the base model learned.

##### Technical questions

**Q: How exactly is the 50 ms limit implemented?**
A: The model runs in its own goroutine and sends its result into a channel. The request waits for either the result or a 50 ms timer, whichever comes first. The channel has room for one value, so a late model call can still drop its result and exit instead of getting stuck.

**Q: What are the rules of rules-v1?**
A: Start at 0.20; add 0.20 for an IDLE event, 0.15 for 60 seconds without activity, 0.20 for leaving the checkout, 0.10 for removing an item, 0.10 for 2 minutes or more in the checkout, 0.10 for 2 minutes of browsing without viewing a product; keep the result between 0.05 and 0.95.

**Q: How do you check that the ONNX model gives the same answers as Python?**
A: The export compares the ONNX and Python probabilities on 2,000 rows and stops with an error if any difference reaches 10⁻⁴. The real largest difference was 2.7 × 10⁻⁷.

**Q: How did you choose the hyperparameters?**
A: We used fixed, standard settings and compared three types of model. We did not do a hyperparameter search. The REES46 base model used early stopping, which stopped at 137 trees. A search is a fair point for improvement, but on our data the random forest and XGBoost were already almost tied.

**Q: How do you retrain or update the model?**
A: Offline: build the dataset, train, and export to ONNX. The default model is built into the API image. A store's own model is uploaded through the admin API, checked by loading it once, and stored in PostgreSQL. The store makes it active or tests it as a **challenger**, and going back is one setting. Every prediction records which model version made it.

**Q: What is a challenger model?**
A: A new model that is tested on a share of the new sessions (for example 10%) while the active model serves the rest. Each session keeps one model for the whole visit. If the challenger does better, the store makes it active.

**Q: You have 25 features but the live model uses 24. Why?**
A: The `exit_intents` feature was added after the random forest was trained. Each model file lists the features it was trained on, and the API gives every model only those features. So old and new models both work, and exit intent still counts through the policy, which raises the band.

**Q: How did you get 37 threshold sets?**
A: The low threshold from 0.40 to 0.75 (8 values) and the medium from 0.65 to 0.85 (5 values) in steps of 0.05 make 40 pairs; 3 pairs have the low threshold above the medium one, which makes no sense, so 37 remain.

**Q: How did you compute the confidence intervals in Table 5.5?**
A: With a bootstrap: we draw the 10,000 shoppers again and again at random, with replacement, recompute the result each time, and take the middle 95% of those results. Because every mode met the same shoppers, we can also bootstrap the **difference** between two modes shopper by shopper, which gives tighter intervals.

**Q: How did you build REES46 sessions?**
A: We streamed the start of the October 2019 file without keeping a copy, grouped each user's events and started a new session after a gap of one hour. We kept every session with a cart and 10% of the browsing sessions with at least three views, which gave 40,000 sessions and 679,206 rows with the same 25 features.

##### Questions about choices

**Q: Why not deep learning?**
A: Our features are tabular, the data is small and mostly simulated, and tree models are fast (microseconds per prediction), easy to export to ONNX and reasonably calibrated. Sequence models (GRU, LSTM) are in our future work, to be used only if the gain is worth the extra inference time.

**Q: Why choose by PR-AUC and not ROC-AUC or accuracy?**
A: PR-AUC is more informative when one class is bigger [13], and it focuses on how well we find abandoned sessions. Accuracy at one threshold would hide the trade-off, and our policy does not use 0.5 anyway.

**Q: Is 0.5 the threshold you use?**
A: No. 0.5 is only used to report precision, recall and F1. The policy uses 0.65 / 0.70 / 0.80.

**Q: Why random forest and not XGBoost, if they are almost the same?**
A: We fixed the rule "best validation PR-AUC" before looking at the test set, and the random forest won by 0.001. Random forests are also known to give reasonably calibrated scores [14]. XGBoost is used for the REES46 base model because it supports continued boosting.

**Q: Why a z-test and Fisher's test, both?**
A: The z-test uses a normal approximation; Fisher's exact test is exact for a 2 × 2 table (group × converted or not). Both gave the same answer, which makes the result more trustworthy.

**Q: Why a 50% holdout in the experiment but 10% normally?**
A: A 50/50 split gives the most statistical power for a given number of sessions. In normal running, 10% is enough to keep measuring while most shoppers still get help.

##### How your part connects to the others

**Q: How do the thresholds from your study reach the live system?**
A: They became the API's default thresholds, which the policy (stud_2, Section 4.6) uses for the bands. They are also environment variables on the server, so they can be changed without changing code.

**Q: What does your model receive from stud_2's part, and what does it return?**
A: It receives the features named in its metadata (24 for the live random forest), computed in Go from the session state. It returns the probability that the session ends without a purchase, or the fallback score with a flag.

**Q: Where do your experiments get their data?**
A: From the decision logs: every decision is saved with the possible actions, the choice, its probability and the outcome, through NATS into PostgreSQL (stud_4, Section 4.9). The simulator also logs each shopper's persona and planned outcome.

##### Scenario, tricky and cross-questioning

**Q: Why is the AUC lower than at the mid-term (0.739)?**
A: The mid-term number came from an older, much smaller test split of only 154 sessions. On the **new** test sessions, the mid-term model reaches only 0.661, and its ECE is 0.083. Our new model gets 0.670 with an ECE of 0.035. So on the same data the new model is better. The old number was too optimistic.

**Q: 0.67 seems low. Is the model useful?**
A: It is a moderate improvement over chance, and we say so clearly. For our policy, calibration matters more than a high AUC, and the calibration is good. Also, inside a persona the outcome is random by design, which puts a ceiling on how well any model can do on our data. In the experiment, the model reached 78% of planned leavers against 20% for the rules.

**Q: Why are the search features the most important?**
A: Window shoppers search a lot and almost never buy (3% in the simulator), so searching is a strong sign of that persona. This also confirms that the model mostly recognises the persona.

**Q: What about class imbalance?**
A: In our store the classes are 61% and 39%, which is only mildly imbalanced. We pick the model by PR-AUC and we do not use class weights, because they spoiled the calibration.

**Q: Isn't the experiment circular? You measure an effect you put in yourselves.**
A: Yes, and that is on purpose. The goal was to check that the system and the analysis can find a known effect correctly. Like testing a thermometer in water of known temperature, you need a known value to check against. A real effect needs real shoppers.

**Q: 23.7 − 17.2 = 6.5, so why do you say 6.6?**
A: The percentages are rounded. The exact values are 390 / 1,643 = 23.74% and 262 / 1,527 = 17.16%, and the difference is 6.58, which rounds to 6.6.

**Q: How big is that in relative terms?**
A: 6.6 / 17.2 is about 38% more conversions than the holdout, but only in the simulator.

**Q: You planned for a 4.5-point effect but the true effect was 6.8. Why?**
A: The 4.5 was our estimate of the programmed effect **before** the run, used only to choose the sample size. The 6.8 is the real count from the simulator log **after** the run. A larger true effect only makes it easier to detect.

**Q: Why are the groups not exactly equal (1,643 against 1,527)?**
A: Each session is assigned at random with a 50% chance, so the sizes differ a little by chance, and only sessions with a decision are counted.

**Q: The holdout experiment used the old four messages. Is it still valid?**
A: It tested the model, the thresholds and our measurement, and those did not change. The 14 actions were then compared in the policy experiments (Section 5.6) with the second version of the simulator.

**Q: Why did the REES46 model fail on your store? Isn't transfer learning a failure here?**
A: The two shops are very different: different products, much longer pauses, and no searches or checkout steps in REES46, while our model relies a lot on searches. So the base model alone does not transfer. As a **starting point** it still helps a store with little data, and the pipeline automatically keeps whichever model is better, so it costs nothing when it does not help.

**Q: Isn't a bandit supposed to beat fixed rules? Why did Thompson sampling lose?**
A: Only with enough data. Purchases are rare and noisy, and the actions differ by only a few points, so Thompson sampling needs many decisions before it knows which action is better, and meanwhile it shows weaker actions. The rules are a sensible choice from day one. That is why our learning mode **starts** from the rules.

**Q: 0.27 per 100 sessions is tiny. Was it worth it?**
A: It is small but significant (p = 0.002). Whether it is worth it depends on the store's size: it pays back the random tests only after about 200,000 decisions. That is exactly our conclusion: only a large store can afford to learn.

**Q: How do you know the random tests cost 590 purchases?**
A: The simulator knows the planned outcome of each shopper, so it can count the purchases each decision added. Over the 54,207 test decisions, the random test added about 1.1 fewer purchases per 100 decisions than the rules would have (1.9 against 3.0), which is about 590.

**Q: Why not a more advanced bandit?**
A: With a rare, noisy reward like a purchase, any learner needs tens of thousands of decisions. A simple comparison per situation is easy to check, and the store can read it on the Learning page. Learning from faster signals, like clicks, is our future work.

**Q: What would this mean in money?**
A: We cannot say. The effects are simulated.

<a id="r3-e"></a>
#### 1.3.E Key facts and numbers in your sections

**Key numbers:** see the "Model", "Calibration", "Thresholds", "Holdout experiment", "REES46" and "Policy experiments" rows of [Appendix A](#apx-a). The ten most important: 0.670 / 0.725 (test), 0.598 (random PR-AUC), ECE 0.035 (was 0.083), Brier 0.217 (0.241), 37 sets, J 0.303 → 0.399, +6.6 against 6.8 true, +1.1 for rules, ~1,500 sessions, +0.27 after 54,207 decisions (~590 purchases).

---

<a id="r4"></a>
### 1.4 stud_4: Sections 4.9 to 4.11, 5.7 to 5.10 and Chapter 6

<a id="r4-a"></a>
#### 1.4.A Your sections of the report

| Section | Pages | Contents |
|---|---|---|
| 4.9 Background storage and failure handling | 13 | Four NATS subjects, the persistence worker, `ON CONFLICT DO NOTHING`, the sweeper, what happens when Valkey or NATS fails |
| 4.10 Admin dashboard and monitoring | 13 to 14 | The admin token, the site selector, the Overview, Session, Learning, Settings and Model pages, **Figure 4.3**, Prometheus and Grafana |
| 4.11 Packaging and deployment | 14 | Multi-stage Dockerfiles, CGO and ONNX Runtime with a SHA-256 check, Docker Compose, the five free plans, secrets, the production start-up checks |
| 5.7 System performance | 19 to 20 | The k6 load test, **Table 5.6**, the ONNX thread problem, memory, the Go benchmarks, the burst test |
| 5.8 Live deployment | 20 | The checks of 3 December, live latency, the cold start and how the SDK handled it, the final deployment of 7 December |
| 5.9 Testing | 21 | **Table 5.7** (five test suites), npm audit, govulncheck, the secrets check |
| 5.10 Discussion and threats to validity | 21 | The answers to RQ1 to RQ6, the three limits |
| Chapter 6 Conclusion and Future Work | 22 | 6.1 Conclusion (and the biggest lesson); 6.2 the six future-work items |

<a id="r4-b"></a>
#### 1.4.B Detailed understanding of your sections

##### 4.9 Background storage and failure handling (page 13)

**The background path.** The API never writes to PostgreSQL while a shopper waits. Instead, every accepted event, session change, prediction and decision is **published to NATS** on one of **four subjects**:

| NATS subject | What it carries | Saved in |
|---|---|---|
| `mira.events.raw` | Every accepted event | the events table |
| `mira.events.session` | A snapshot of the session after each batch (its status and summary) | the sessions table |
| `mira.predictions` | Every risk score, with the model version, the time it took and whether the fallback was used | the predictions table |
| `mira.interventions` | Every decision (possible actions, choice, probability, band, reason) and later its outcome (shown, clicked, dismissed) | the interventions table |

- **The persistence worker** runs in the same process as the API. It subscribes to the four subjects as a **NATS queue group**, so each message is handled by exactly one worker, and writes it to PostgreSQL.
- **Up to three attempts** per write (it waits 0.2 s and then 0.8 s between tries), because a short database hiccup should not lose data.
- **`ON CONFLICT DO NOTHING`.** If the same message arrives twice (for example after a retry), the second insert is ignored, so it never creates a duplicate row. (Together with the `SETNX` check in the API, duplicates are blocked twice.)
- *Why NATS and not a direct write:* publishing to NATS takes microseconds; a database write took 6 to 13 ms at p95 in our load tests, and much longer when the database is busy. The shopper never waits for it.

**The sweeper** runs once a minute and closes sessions that have finished:

| Situation | New status |
|---|---|
| A PURCHASE was received | converted |
| 30 minutes without any activity | abandoned |
| 2 minutes after SESSION_END | abandoned (unless it bought) |

*Why wait 2 minutes after SESSION_END?* It gives a late batch (for example a PURCHASE sent just before the page closed, or events from another open tab) time to arrive, so the session is not marked abandoned too early.

**If Valkey or NATS fails, shopping should not stop:**

- **NATS down:** the NATS client keeps up to **8 MB** of messages in a buffer while it reconnects, then sends them.
- **Valkey down:** the duplicate check and the rate limits let requests through (Section 4.3), and the lost session state is rebuilt from PostgreSQL by replaying the session's events.
- **Two failure tests** stop and restart the **real** Valkey and NATS services and check that the API keeps working and no events are lost.
- **A bug the failure tests found:** in Docker, requests became **very slow while Valkey was down**, because the Valkey client tried to connect several times before giving up. It now makes **one attempt**, and a unit test counts the attempts so the problem cannot come back.

##### 4.10 Admin dashboard and monitoring, and Figure 4.3 (pages 13 to 14)

- **Access.** The admin area needs its **own token, valid for eight hours**, issued after a login. The admin credentials are kept in **environment variables** on the server, never in the code. Logins are rate-limited (5 per IP address per minute).
- **Site selector.** One dashboard serves many stores; the selector switches every page to one store.
- **The pages:**

| Page | What it shows |
|---|---|
| Overview | Sessions, conversions, interventions, risk scores, the outcome of each action, and the treated and holdout groups |
| Session | One session in detail: its events, the live state, the risk over time, and a **decision log** with the band, the reason, the risk, how the action was chosen and with what probability, and the outcome (Figure 4.3b) |
| Learning | For every situation, how each action did against the rules' choice and the holdout group, and the chance that it sells more; the store can restart learning from now |
| Settings | The store's actions, links, coupons, pay-later rule, trust message, webhooks and selection mode |
| Model | The models of the store, which one is active, and the share of sessions for a challenger |

- **Figure 4.3** (page 14): **(a)** a free-shipping card in the demo store; **(b)** the decision log of the same session in the dashboard. It was taken on a local run with the **low threshold lowered to 0.05**, so that a card appears after a few clicks. (Say this if asked: it is a screenshot set-up, not the normal thresholds.)
- **Monitoring.** **Prometheus** collects the API's metrics, such as **latency percentiles**, the **fallback rate** and the **NATS backlog**, and **Grafana** shows them as dashboards in the Docker Compose stack. (On the live site, the metrics port is **not reachable from outside**, which was checked on 3 December.)

##### 4.11 Packaging and deployment (page 14)

**Docker.**

- Both applications have **multi-stage Dockerfiles**: a first stage with all the build tools compiles the code, and a small final stage contains only what is needed to run it. The image is smaller and has fewer things that can have security problems.
- The API image compiles Go with **CGO** (Go calling C code) against **ONNX Runtime**, which is a C/C++ library.
- ONNX Runtime is taken from **Microsoft's official Python wheel** and checked with a **SHA-256 hash**, because the GitHub download link returned a **404 error** on our first deployment. The hash check makes sure the file is exactly the one we expect.
- **One Docker Compose file** starts the whole system with one command: PostgreSQL, Valkey, NATS, the API, the web app, **Mailpit** (catches test e-mails, for example saved carts), **Prometheus**, **Grafana** and, if wanted, **k6** for load tests.

**The live system uses free plans only:**

| Part | Provider | Notes |
|---|---|---|
| Web app (store and dashboard) | Vercel | |
| Go API (Docker container) | Render, Singapore | Free plan: 512 MB, 0.15 CPU, stops after about 15 idle minutes |
| PostgreSQL | Neon | Same AWS region as the API |
| Valkey (Redis protocol) | Upstash Redis | Same AWS region as the API |
| NATS | Synadia Cloud | One connection on the free plan |

*Why the same region?* Every batch reads and writes Valkey, so the API should be close to it; network time between regions would add tens of milliseconds.

**Secrets** were entered **only in the providers' dashboards**, never in the repository.

**The API refuses to start in production if:**

- the JWT secret is shorter than **32 characters**;
- the admin password is shorter than **10 characters**;
- CORS allows **any origin** or **localhost**;
- the database connection does not use **TLS** (encryption).

It also adds **standard security headers** to every response. *Why refuse to start?* A weak setting in production is a mistake that is easy to make and hard to notice. Failing loudly at start-up catches it before any shopper uses the system.

##### 5.7 System performance, and Table 5.6 (pages 19 to 20)

**How we tested:** **k6**, with **50 virtual shoppers for two minutes** after **one minute of ramp-up**, with **ten events per request**. Three runs: natively in WSL, with the whole Compose stack in Docker Desktop, and the Docker test of the final version (run on 6 December on a team member's Apple Silicon laptop with the demo store's XGBoost model).

**Table 5.6** (latencies in ms; p50 / p95 / p99 unless marked):

| Measurement | Native (WSL) | Docker Compose | Docker, final version | Target |
|---|---|---|---|---|
| Requests (failed) | 8,286 (0%) | 8,282 (0%) | 8,264 (0%) | no failures |
| k6 latency, p50 / p95 / max | 1.93 / 3.07 / 46.1 | 2.10 / 3.26 / 14.2 | 2.30 / 5.20 / 19.9 | p95 below 100 |
| Events API inside the server | 1.5 / 2.7 / 3.9 | 1.70 / 2.72 / 3.54 | 2.1 / 5.0 / 7.8 | p95 below 100 |
| Model inference | 0.16 / 0.31 / 0.50 | 0.16 / 0.30 / 0.51 | 0.09 / 0.56 / 1.25 | p95 below 20 |
| Database write p95 (background) | 10.0 | 12.8 | 5.6 | none |
| Fallbacks, NATS backlog | 0, 0 | 0, 0 | 0, 0 | none |

**How to read it**

- **k6 latency** is measured by the load generator (the whole request, including the local network). **Events API inside the server** is measured by the API itself. **Model inference** is only the ONNX call.
- **All runs are far below the targets:** about 3 to 5 ms at p95 against 100 ms, and below 1 ms against 20 ms. No request failed, the fallback was never used, and NATS never had a backlog.
- **The database write** (10 to 13 ms) happens **in the background**, so it is not part of the shopper's wait. This is the design rule of Section 4.1 working.

**The ONNX thread story.** The first Docker run used **2.7 CPU cores for only 39 requests per second** (p95 7.17 ms). The cause: ONNX Runtime gave each model a **pool of threads that kept spinning** while waiting for work. Our models score **one row at a time**, so many threads bring no benefit. Each session now uses **one thread**, and the repeated run used **0.16 of a core and 95 MiB**. That matters on a free plan with **0.15 of a CPU**.

**The final version** used **116 to 137 MiB**, because it keeps **two models and the catalogue** in memory, and its k6 p95 stayed between **5.0 and 6.3 ms over four runs** without failed requests.

**Go benchmarks** (time for one operation):

| Operation | Our laptop | Final version, Apple Silicon |
|---|---|---|
| Calculating the features | 632 ns | about 0.3 µs |
| A policy decision | 127 ns | about 0.4 µs (rules), 0.6 µs (learning) |
| A prediction | 27.2 µs | about 5.7 µs |

(1 µs = one millionth of a second = 0.001 ms; 1 ns = 0.001 µs.)

**Burst test:** about **975 events per second** queued about **15,000 messages** in NATS, which the persistence worker wrote within about **70 seconds**. So a sudden spike piles up in NATS and is written later; the shopper's requests are not slowed.

##### 5.8 Live deployment (page 20)

We did **not** load-test the live system, because the free plans have limits, but on **3 December** we checked how it behaves:

| Check | Result |
|---|---|
| Health endpoint | All services reported up |
| CORS | Only the Vercel origin was accepted |
| Requests without a token, wrong logins | 401 |
| Metrics port | Not reachable from outside |
| Playwright shop tests against the live site | Passed; one intervention test failed **only because its session fell into the 10% holdout group**, which the admin page confirmed |
| Events API median (48 events) | 6.0 ms |
| Inference | 0.20 ms median, 0.76 ms at p99 |
| Round trip from our laptop | about 110 to 240 ms (mostly network distance to Singapore) |

**The cold start.** Render stops the free service after about **15 idle minutes**. The first request after **18 idle minutes** took **13.6 s**; the next took **0.17 s**. The SDK handled it correctly: its first batch got a **409** because the sweeper had closed the old session; it opened a **new session** and sent its queued events **again**, so **no events were lost**. (This is the case for which stud_2 explained why the 409 check comes before duplicate marking.)

**Final deployment.** On **7 December** we deployed the final commit to Render and Vercel and checked the store and the admin pages again. The live demo store still uses the **random forest** from Section 5.2.

##### 5.9 Testing, and Table 5.7 (page 21)

All tests passed on **7 December**, after the last changes.

| Suite | Size | What it checks | Result |
|---|---|---|---|
| Go unit tests | 14 packages | Validation, state, tokens, limits, features and the Go/Python parity, fallback, the real model, policy and selection, shop, sites, webhooks, production settings | All pass |
| Integration | 20 tests | Storage, duplicates, errors and limits, predictions, decisions and outcomes, exit intent, selection modes, site keys, orders and coupons, saved carts, model upload, a partner site with webhooks, admin access | All pass |
| Failure tests | 2 tests | Valkey stopped; NATS stopped and restarted | Pass |
| End-to-end (Playwright) | 11 tests | Ordering, offline delivery, intervention click and dismiss, exit-intent coupon at checkout, add-ons, saved cart, help chat, mira.js on another store, admin pages | All pass |
| Python | 26 tests | Simulator, REES46 and GA4 importers, policy replay and report | All pass |

**Security checks:** **npm audit** found no known vulnerabilities on 7 December; **govulncheck** found nothing on 3 December; a check of the later commits found **no committed secrets**.

*The difference between the levels:* a **unit test** checks one small piece of code alone; an **integration test** checks several parts together with the real PostgreSQL, Valkey and NATS; a **failure test** stops a real service in the middle; an **end-to-end test** drives a real browser (Playwright) through the store like a user.

##### 5.10 Discussion and threats to validity (page 21)

**The answers to the six research questions:**

| RQ | Answer |
|---|---|
| RQ1 | The random forest and XGBoost are almost tied, both beat logistic regression, and the selected model is well calibrated (ECE 0.035) |
| RQ2 | The thresholds 0.65, 0.70 and 0.80 reach about 92% of the abandoning sessions while leaving about half of the converting ones alone |
| RQ3 | The planned experiment found a gain of 6.6 points, close to the 6.8 points built into the simulator, and most of it comes from the model |
| RQ4 | A REES46 base model helps a store only while it has fewer than about 1,500 sessions, and alone it does not transfer to a very different shop |
| RQ5 | The fixed rules beat a random test and Thompson sampling, and learning from the rules beats them only after a large random test |
| RQ6 | Every latency target is met with a wide margin, and inference stays below 1 ms even on the free cloud plan |

**The three limits (threats to validity):**

1. **Synthetic data and programmed effects.** Every store session comes from our own simulator, and the effects of the actions exist only because we put them there. The experiments show that the system can **measure and use** such effects, not that real shoppers react in the same way.
2. **A slow signal.** Purchases are rare and noisy, so learning which action works needs tens of thousands of decisions, which limits the learning mode to large stores.
3. **One machine and delivery guarantees.** The load generator ran **next to** the API, so the local numbers leave out network delay. **Core NATS delivers each message at most once**, so a message still in memory when the API stops is lost; **NATS JetStream** would close this gap.

*What "threats to validity" means:* the reasons why a result might not mean what it seems to mean. Stating them is a sign of an honest evaluation, not a weakness.

##### Chapter 6. Conclusion and Future Work (page 22)

**6.1 Conclusion.**

- **What we built:** a complete system that follows a shopping session while it is happening, estimates the risk that it will end without a purchase and decides whether one of **14 retention actions** is worth showing. Events go from a browser SDK (or the mira.js script of another store) to a Go API, which keeps the state in Valkey, calculates 25 features, scores them with the store's ONNX model within **50 ms** and applies a policy with risk bands, limits, a holdout group and three ways of choosing the action. Data is stored in the background through NATS, and everything runs on free cloud plans.
- **What the second half of the semester added:** scores reliable enough for fixed thresholds (ECE 0.035); thresholds chosen by a study; a planned experiment that finds the effect built into our simulator; the single message turned into a **retention platform** with orders, coupons, saved carts and webhooks for many stores; a base model on 40,000 real REES46 sessions that helps a store with fewer than about 1,500 sessions; and four ways of choosing the action compared on the same shoppers. Learning on top of the rules beat the fixed rules only after a large random test, which shows that purchases alone teach slowly.
- **The biggest lesson:** most of the work in a real-time machine learning system is **not in the model**. It is in keeping the features the same in two languages, handling failures, choosing thresholds and measuring effects honestly.

**6.2 Future work: the six items, with why each one matters**

| Item | What | Why |
|---|---|---|
| Pilot with real users | Let volunteers use the deployed store, collect sessions that do not come from the simulator and fine-tune the store's model on them from the REES46 base | Our biggest limit is simulated data |
| Uplift modelling | With enough treated and holdout data, target the shoppers whose outcome **can change**, not those with the highest risk, for example with T- or X-learners [31] | A high-risk shopper may leave whatever we show; uplift aims at the persuadable ones |
| Faster learning | Learn from signals that arrive sooner than a purchase, such as clicks, and count purchases made in a later visit | So the learning mode needs a smaller random test |
| Automatic retraining | Retrain a store's model on a schedule, check it and start it as a challenger without manual steps | Shopper behaviour changes over time |
| Sequence models | Compare the tree models with a GRU or LSTM on raw event sequences [6], [8], and switch only if the gain is worth the extra inference time | The order of events may carry signal that counts and times miss |
| Durable messaging and scaling | Move the storage subjects to NATS JetStream [22] and support several API instances, with the sweeper on only one of them | Fixes the at-most-once limit and allows more traffic |

*Terms:* a **T-learner** trains two models (one on treated, one on untreated shoppers) and takes the difference; an **X-learner** is a refinement that works better when one group is much smaller. A **GRU** is a simpler cousin of the LSTM.

<a id="r4-c"></a>
#### 1.4.C How to explain your part of the report

**Opening (after stud_3's handover, about 15 seconds).**
> I will cover how the system runs in practice: background storage and failures, the dashboard, packaging and deployment, then performance, the live checks and the tests, and finally the answers to our research questions, the limits and the conclusion.

**Sections 4.9 to 4.11 (about 1 minute 15 seconds).**
> The API never writes to the database while a shopper waits. It publishes every event, session change, prediction and decision to one of four NATS subjects, and a worker in the same process writes them to PostgreSQL, with up to three attempts and ON CONFLICT DO NOTHING so a repeated message never becomes a duplicate row. A sweeper closes sessions: converted after a purchase, abandoned after 30 minutes of inactivity or two minutes after the page closed. If NATS fails, the client buffers 8 megabytes while it reconnects; if Valkey fails, the state is rebuilt from PostgreSQL. Two failure tests stop the real services; they found that requests became very slow while Valkey was down, which we fixed. The admin dashboard has its own token and pages for the overview, each session's decision log, learning, settings and models, and Prometheus and Grafana show the metrics. Both apps are packaged with multi-stage Dockerfiles, the whole stack starts with one Compose file, and the live system runs on five free plans. In production the API refuses to start with weak secrets, open CORS or a database connection without TLS.

**Sections 5.7 to 5.9 (about 1 minute 15 seconds).**
> Our k6 load test ran 50 virtual shoppers for two minutes. In all three setups, the p95 latency was between about 3 and 5 milliseconds against a target of 100, inference was below one millisecond against 20, no request failed and the fallback was never used. The test also found a real problem: ONNX Runtime threads were spinning and used 2.7 CPU cores; with one thread per session it dropped to 0.16 of a core, which matters on a free plan with 0.15. We did not load-test the free cloud, but we checked it: the security checks, the shop tests, a median of 6 milliseconds for the events API, and the cold start of 13.6 seconds, during which the SDK lost no events. Table 5.7 lists five test suites, from Go unit tests to Playwright tests in a real browser, all passing on 7 December, and npm audit and govulncheck found nothing.

**Section 5.10 and Chapter 6 (about 1 minute).**
> Section 5.10 answers the six research questions in one line each and names three limits: all store data and effects come from our simulator, purchases are a slow learning signal, and our local tests ran on one machine with core NATS, which delivers at most once. In conclusion, we built a complete real-time system, made its scores reliable, measured its effect honestly and deployed it for free. The biggest lesson is that most of the work is not in the model but in keeping features the same, handling failures, choosing thresholds and measuring honestly. Our first item of future work is a pilot with real users, followed by uplift modelling, faster learning, automatic retraining, sequence models and durable messaging.

**Closing the report discussion.**
> That completes the report. We are happy to answer any questions.

<a id="r4-d"></a>
#### 1.4.D Viva questions and answers on your report sections

##### Basic questions

**Q: What are the four NATS subjects?**
A: `mira.events.raw` for events, `mira.events.session` for session changes, `mira.predictions` for risk scores and `mira.interventions` for decisions and their outcomes.

**Q: What does the sweeper do?**
A: Once a minute it closes finished sessions: converted after a PURCHASE, abandoned after 30 minutes without activity or 2 minutes after SESSION_END.

**Q: Where is the system deployed?**
A: Web app on Vercel; Go API as a Docker container on Render in Singapore; PostgreSQL on Neon and Valkey on Upstash Redis in the same AWS region; NATS on Synadia Cloud. All free plans.

**Q: What is k6?**
A: An open-source load-testing tool. You write a small script that describes what a virtual user does, and k6 runs many of them at once and measures the latency and the errors.

**Q: What are your load-test results in one line?**
A: About 3 to 5 ms at p95 for the events API (target 100 ms), below 1 ms for inference (target 20 ms), zero failed requests, zero fallbacks and no NATS backlog, in all three setups.

**Q: How many tests do you have?**
A: Go unit tests in 14 packages, 20 integration tests, 2 failure tests, 11 Playwright end-to-end tests and 26 Python tests. All passed on 7 December.

##### Conceptual questions

**Q: Why NATS between the API and the database?**
A: So that the shopper never waits for the database. Publishing takes microseconds; a database write took 10 to 13 ms at p95 locally, and longer when the database is busy. NATS also absorbs bursts: about 15,000 queued messages were written within about 70 seconds.

**Q: What does "at most once" mean, and why is it a limitation?**
A: Core NATS sends each message once and does not store it. If the API stops while a message is still in its memory, that message is lost. For our project the risk is small, but for a real store we would move the storage subjects to NATS JetStream, which stores messages until they are confirmed (future work).

**Q: What is a queue group?**
A: A set of subscribers sharing one subject, so that each message goes to only one of them. If we ran several workers, each message would still be written once.

**Q: Why rebuild the state from PostgreSQL instead of keeping it only in Valkey?**
A: Valkey is a fast cache, and its data can expire or be lost (for example on a restart of a free plan). PostgreSQL has every event, so replaying a session's events rebuilds exactly the same state, because applying events is deterministic and uses event time.

**Q: Why do the failure tests matter?**
A: They test what really happens when a service fails, not what we think happens. They found a real bug: requests were very slow while Valkey was down, because the client tried to connect several times. We changed it to one attempt and added a unit test.

**Q: Why multi-stage Docker builds?**
A: The build stage needs compilers and tools; the running service does not. Copying only the compiled program and its libraries into a small final image makes it smaller, faster to deploy and safer.

**Q: What is CGO, and why do you need it?**
A: CGO lets Go call C code. ONNX Runtime is a C/C++ library, so the Go API uses CGO to call it. That is also why the image needs the ONNX Runtime shared library, which we take from Microsoft's official Python wheel and check with SHA-256.

**Q: Why p95 and p99 instead of the average?**
A: The rare slow requests are what users notice [24]. p95 says 95 of 100 requests are faster; p99 says 99 of 100. The average hides the slow ones.

**Q: What are "threats to validity"?**
A: The reasons why a result might not mean what it seems to mean. Ours are: the data and effects are simulated, purchases are a slow signal, and the load test ran on one machine with at-most-once messaging.

**Q: What is the biggest lesson of the project?**
A: Most of the work in a real-time ML system is not in the model. It is in keeping the features the same in two languages, handling failures, choosing thresholds and measuring effects honestly.

##### Technical questions

**Q: How exactly did you run the load test?**
A: k6 with 50 virtual shoppers for two minutes after one minute of ramp-up, ten events per request, against the API running natively in WSL, in the full Docker Compose stack, and in Docker for the final version on an Apple Silicon laptop. Prometheus gave the server-side numbers.

**Q: What was the ONNX thread problem?**
A: By default ONNX Runtime gave each model a pool of threads that kept spinning while waiting for work, so the first Docker run used 2.7 CPU cores for only 39 requests per second. Our models score one row at a time, so extra threads bring nothing. With one thread per session it used 0.16 of a core and 95 MiB.

**Q: Why did memory rise in the final version?**
A: It keeps two models (the active one and a possible challenger) and the store's catalogue in memory, so it used 116 to 137 MiB, still well below the free plan's 512 MB.

**Q: Why did a request take 13.6 s on the live site?**
A: That is the cold start of Render's free plan: the service is stopped after about 15 idle minutes, and the first request has to wait for the container to start. The next request took 0.17 s. A paid plan keeps the service running.

**Q: Why did one Playwright test fail on the live site?**
A: Its session fell into the 10% holdout group, so the decision was saved but not shown, as designed. The admin page confirmed it. It was not a bug.

**Q: Why is the live round trip 110 to 240 ms if the API takes 6 ms?**
A: Most of that time is the network between our laptop and the server in Singapore, and the free plan's shared resources. The time inside the server is what our target measures.

**Q: What does the production start-up check do?**
A: In production the API refuses to start if the JWT secret is shorter than 32 characters, the admin password shorter than 10, CORS allows any origin or localhost, or the database connection does not use TLS. A unit test checks these rules.

**Q: How do you monitor the live system?**
A: The API exposes Prometheus metrics (latency percentiles, the fallback rate, the NATS backlog), shown in Grafana in the Compose stack. On the live site the metrics port is closed to the outside, and we use the health endpoint and the admin dashboard.

**Q: What does the health endpoint report?**
A: The model version and whether NATS, PostgreSQL and Valkey are up. (Live on 10 December: the random forest model, and all three services up.)

##### Security questions (for the whole team)

**Q: What security measures are there?**
A: A public site key with a list of allowed addresses for each store. A signed session token (JWT, 4 hours) for every batch, and a separate admin token (8 hours). Rate limits (per session 120 event requests and 30 store requests per minute; per IP 20 new sessions and 5 admin logins per minute). Size limits (64 KB body, 256 KB after decompression, 50 events, 10 metadata keys). Signed webhooks. Standard security headers. In production the API refuses to start with a weak JWT secret or admin password, open CORS, or a database connection without TLS. Dependencies are checked with `govulncheck` and `npm audit`.

**Q: Where are the passwords and keys?**
A: Only in the hosting providers' settings (environment variables). They were never committed to the repository, and a check of the commits found no secrets.

**Q: Can someone flood the API with fake events?**
A: Every batch needs a valid session token, and the rate limits cap requests per session and new sessions per IP address. Size limits stop very large or "zip bomb" bodies. A determined attacker with many IP addresses could still create noise; a real store would add a bot filter.

**Q: What if the admin password is guessed?**
A: Admin logins are limited to 5 per IP per minute, the password must be at least 10 characters in production, and the admin token expires after 8 hours.

##### Scaling questions (for the whole team)

**Q: How would you scale this to many more users?**
A: Run several API instances behind a load balancer (the session state is already in Valkey, not inside one server), move the storage messages to NATS JetStream so nothing is lost, run the sweeper on only one instance, and use paid database and Redis plans. This is in our future work.

**Q: What is the bottleneck today?**
A: The free plan itself: 0.15 of a CPU, 512 MB of memory and the cold start. The code is fast (microseconds per feature, decision and prediction); the database writes are in the background.

**Q: Why should the sweeper run on only one instance?**
A: If two sweepers ran, both could try to close the same session at the same time. One sweeper keeps it simple.

##### Scenario and tricky questions

**Q: You did not load-test the live system. How do you know it works under load?**
A: We chose not to, because the free plans have limits and a load test could break their rules. We load-tested the same Docker image locally, and checked the live system with real requests: a median of 6 ms for the events API and 0.20 ms for inference. The local load test leaves out network delay, which we list as a limit.

**Q: Your tests ran on 7 December. Has anything changed since?**
A: No code has changed. The deployed commit is the latest commit on the main branch, and the live health check is fine.

**Q: Why did govulncheck run on 3 December but npm audit on 7 December?**
A: govulncheck checks the Go dependencies, and the Go module files (go.mod and go.sum) did not change after 3 December; npm audit was run again after the last web changes. Both found nothing.

**Q: If NATS is down for longer than the 8 MB buffer, what happens?**
A: Once the buffer is full, new messages cannot be published and are lost for storage, though shopping still works because the live state is in Valkey. JetStream and a larger buffer would reduce this risk.

**Q: Why are only two failure tests enough?**
A: They cover the two services on the fast path (Valkey and NATS). PostgreSQL is only written in the background, so a database failure delays storage but does not stop shopping; the worker retries each write.

**Q: Is the project production-ready?**
A: The engineering is close: tests, failure handling, security checks, monitoring and a deployment. What is missing for a real store: real-user validation, JetStream, several instances, and a privacy notice.

<a id="r4-e"></a>
#### 1.4.E Key facts and numbers in your sections

**Key facts**

- 4 NATS subjects; 3 write attempts; 8 MB reconnect buffer; sweeper every minute (30 min idle, 2 min after SESSION_END).
- Admin token 8 hours; 5 admin logins per IP per minute.
- Production refuses to start: JWT secret < 32, admin password < 10, open CORS or localhost, no TLS.
- k6: 50 virtual shoppers, 2 minutes, 1 minute ramp-up, 10 events per request.
- Table 5.6: p95 3.07 / 3.26 / 5.20 ms (k6); inference p95 0.31 / 0.30 / 0.56 ms; 0 failures, 0 fallbacks, 0 backlog.
- ONNX threads: 2.7 cores → 0.16 core, 95 MiB; final version 116 to 137 MiB, p95 5.0 to 6.3 ms over four runs.
- Benchmarks: 632 ns features, 127 ns decision, 27.2 µs prediction (laptop).
- Burst: ~975 events/s, ~15,000 messages, written in ~70 s.
- Live: median 6.0 ms (48 events), inference 0.20 ms median, 0.76 ms p99, round trip 110 to 240 ms, cold start 13.6 s after 18 idle minutes (then 0.17 s).
- Tests: 14 packages, 20, 2, 11, 26.

---

<a id="r5"></a>
### 1.5 Report-wide questions (any of you may be asked)

These questions are about the report **as a whole**, so the panel may ask any of you. Each answer names the **owner**, who should take over if the first answer is not enough.

<a id="r5-a"></a>
#### 1.5.A Questions about the report's structure and format

**Q: Why does the report have these six chapters?**
A: They follow the structure the notice asks for: introduction, literature survey, problem statement, work done and methodology, experiments and evaluation, conclusion and future work, then references. *(Owner: stud_1.)*

**Q: How do the chapters connect?**
A: Chapter 1 says why the problem matters and lists six objectives. Chapter 2 shows what others did and the gap. Chapter 3 turns the goal into a precise problem with fixed targets (Table 3.1) and six research questions. Chapter 4 builds one part of the system for each duty in Section 3.1. Chapter 5 tests the targets and answers the research questions (Section 5.10). Chapter 6 sums up and lists what is still open. *(Owner: stud_1, with stud_4 for the end.)*

**Q: How long is the report, and how many tables, figures and references does it have?**
A: 29 pages in the PDF: the cover, four front pages (numbered i to iv) and 24 numbered pages of chapters and references. 12 tables, 4 figures and 42 references in IEEE style. Every content page has the running header "MIRA Stream: Cart Abandonment Interceptor" at the top and its page number at the bottom. *(Owner: stud_1.)*

**Q: Why is there no list of figures, list of tables or acknowledgement?**
A: The sections the notice asks for do not include them, and we used the page limit for content. Every table and figure has a number and a caption, and the text refers to each one. *(Owner: stud_1.)*

**Q: How did you check the report for plagiarism?**
A: We wrote the report in our own words and cite every idea we used. We ran a similarity check, and we will submit the official check required by the department. (Say only the results you have actually received.) *(Owner: stud_1.)*

**Q: Who wrote which chapter?**
A: Answer honestly, with each person's real part. The split in this guide is about who **explains** each part, not a claim about who wrote it.

<a id="r5-b"></a>
#### 1.5.B Questions that link one chapter to another

**Q: Where do you show that each objective was met?**
A: Objective 1 (store and SDK): Sections 4.2, 4.8, tests in 5.9. Objective 2 (Go API, Valkey, NATS, PostgreSQL): 4.3, 4.4, 4.9. Objective 3 (features in Go and Python): 4.4 and the parity test in Table 5.7. Objective 4 (models, ONNX, store's own model): 4.5, 5.2, 5.3, 5.5. Objective 5 (policy, actions, selection): 4.6, 4.7. Objective 6 (experiments, load test, deployment): 5.4, 5.6, 5.7, 5.8. *(Owner: stud_1.)*

**Q: Where do you check each target in Table 3.1?**
A: Latency and inference in Table 5.6 (stud_4); event delivery and failures in Table 5.7 and Section 4.9 (stud_4); feature consistency in Section 4.4 and Table 5.7 (stud_2 and stud_4); the attention limits and the coupon rules in Table 5.7 (stud_2 explains the rules, stud_4 the tests); measurability in Sections 5.4 and 5.6 (stud_3); hosting cost in Section 5.8 (stud_4).

**Q: Where are the research questions answered?**
A: All six in Section 5.10, in one sentence each (stud_4). The evidence is in Sections 5.2 to 5.8: RQ1 and RQ2 in 5.2 and 5.3, RQ3 in 5.4, RQ4 in 5.5, RQ5 in 5.6 (all stud_3), and RQ6 in 5.7 and 5.8 (stud_4).

**Q: Where in the literature does each design choice come from?**
A: Table 2.1 (stud_1). For example, the 50 ms limit with a fallback from Clipper [23], p95 and p99 from Dean and Barroso [24], the parity test from Sculley et al. [25], event time from the Dataflow model [21], the holdout and fixed analysis from Kohavi [27] and Johari [29], logged propensities from Li [32] and Horvitz-Thompson [34], personas from Moe [3], and the base model from transfer learning [41].

**Q: Section 1.5 says "bugs found in testing were fixed". Which bugs?**
A: Two examples are in the report: ONNX Runtime threads that kept spinning and used 2.7 CPU cores (Section 5.7), and very slow requests while Valkey was down because the client tried to connect several times (Section 4.9). Also the broken ONNX Runtime download, replaced by Microsoft's official wheel with a SHA-256 check (Section 4.11). *(Owner: stud_4.)*

**Q: Which numbers in the report come from real shoppers?**
A: Only the REES46 results in Section 5.5: 40,000 sessions, the base model's ROC-AUC 0.692, PR-AUC 0.881, ECE 0.004, and the 244,897 pauses. Everything about our store comes from the simulator. The latency numbers are real measurements of our system. *(Owner: stud_3.)*

**Q: Which model is described where?**
A: The random forest that runs live: Sections 4.5 and 5.2 (24 features). The REES46 base model and the store-only model: Section 5.5. The store-only XGBoost was used in our local setup and in the final Docker load test (Section 5.7). *(Owner: stud_3.)*

**Q: The policy experiments say "with the old fixed pauses". What does that mean?**
A: The pause experiment in Section 5.5 made the simulator take its pauses from REES46. The policy experiments in Section 5.6 ran with the simulator's original, fixed pauses, so that their results are comparable with the earlier runs. *(Owner: stud_3.)*

<a id="r5-c"></a>
#### 1.5.C Consistency and "gotcha" questions about the report

**Q: Table 3.1 asks for "no events lost", but core NATS can lose a message. Isn't that a contradiction?**
A: The requirement is about the path from the browser to the API: the SDK keeps events in its queue and resends them, and duplicates are dropped. Our tests showed no lost events, including the cold start on the live site. The remaining gap is on the storage side: a message still in the API's memory when the process stops can be lost, which we state as a limit in Section 5.10 and fix with JetStream in future work. *(Owner: stud_4.)*

**Q: Your thresholds were chosen on validation data. Did you look at the test set?**
A: Only to report the final numbers (Youden J 0.303 → 0.399, actions per session 1.41 → 1.15). The choice itself used the validation sessions. *(Owner: stud_3.)*

**Q: In Table 5.2 the precision is about 0.64 for all models. Why is the ranking different?**
A: Precision, recall and F1 are at one threshold (0.5), where every model flags most rows. ROC-AUC and PR-AUC look at all thresholds, and there the tree models are clearly better than logistic regression. *(Owner: stud_3.)*

**Q: Figure 4.3 shows a card after a few clicks, but your policy needs 5 events and a score of 0.65. Is the figure fake?**
A: No. The caption says it was taken on a local run with the low threshold lowered to 0.05, so that a card appears after a few clicks. It shows what a card and the decision log look like, not the normal thresholds. *(Owner: stud_4.)*

**Q: Section 5.8 says one test failed on the live site. Why do you still say all tests pass?**
A: That test failed only because its session fell into the 10% holdout group, so the action was correctly not shown; the admin page confirmed it. All suites in Table 5.7 passed on 7 December. *(Owner: stud_4.)*

**Q: Why are there two different ROC-AUC values for the mid-term model (0.739 and 0.661)?**
A: 0.739 was measured at the mid-term on an older, smaller test split of 154 sessions. 0.661 is the same model on the new test sessions. Our new model gets 0.670 on those. *(Owner: stud_3.)*

**Q: The learning mode beat the rules by 0.27, but Table 5.5 shows 3.70 − 3.35 = 0.35. Which is right?**
A: Both numbers are in the report, and they measure slightly different things. 3.70 and 3.35 are separate runs, each with its own confidence interval. The 0.27 (95% CI 0.10 to 0.44, p = 0.002) is the paired comparison on the same shoppers, computed shopper by shopper with the bootstrap, which is the number we use for the claim. *(Owner: stud_3.)*

**Q: Why do you say "about 1,500 sessions" when Table 5.4 shows 1,356 and 3,391?**
A: Pretraining still helps at 1,356 sessions (0.779 against 0.776) and makes no difference at 3,391 (0.785 both). So the point where it stops helping lies a little above 1,356; "about 1,500" is a rounded way to say it. *(Owner: stud_3.)*

---

<a id="apx"></a>
## Appendices (shared by everyone)

<a id="apx-a"></a>
### Appendix A. Numbers in the report

The "Owner" column says which student explains the number in the report; everyone should recognise all of them.

| Topic | Number | Owner |
|---|---|---|
| Cart abandonment (Baymard, 50 studies) | a little over 70% | stud_1 |
| Targets | events API p95 < 100 ms; model p95 < 20 ms | stud_1 |
| Objectives, requirements, research questions | 6 objectives; 8 requirements in Table 3.1; 6 research questions (RQ1 to RQ6) | stud_1 |
| Demo store | 40 products, 5 categories; free shipping from Rs. 999, otherwise a Rs. 79 fee; simulated payment; no accounts | stud_2 |
| Event types | 17 (11 are model events; 11 are activity events) | stud_2 |
| SDK | queue 200, batch ≤ 50, send at 10 events or every 5 s, gzip > 1 KB, 3 tries, IDLE after 30 s, EXIT_INTENT at most once per 30 s | stud_2 |
| Tokens | session JWT 4 h; admin token 8 h | stud_2 (session), stud_4 (admin) |
| Limits | body 64 KB (256 KB unzipped); metadata 10 keys, 1 KB; per session 120 event and 30 store requests/min; per IP 20 new sessions and 5 admin logins/min | stud_2 |
| Valkey | key `session:{id}`, 30-min expiry; event IDs kept 24 h | stud_2 |
| Features | 25, in 7 groups of 5, 3, 2, 6, 3, 5 and 1 (the live random forest uses 24) | stud_2 |
| Personas | 5: window shopper 30% (buys 3%), focused buyer 20% (85%), comparer 20% (45%), cart abandoner 15% (15%), checkout hesitator 15% (30%) | stud_3 |
| Planned purchase rate | about 33.7% (holdout in the experiment: 33.8%) | stud_3 |
| Dataset | 3,000 sessions (seed 2026), 60,652 rows, 61.1% abandoned; split 2,100 / 450 / 450 sessions (42,107 / 9,315 / 9,230 rows) | stud_3 |
| Models | LR (standard scaling); RF 200 trees, depth 10, ≥ 5 per leaf; XGBoost 300 trees, depth 5, learning rate 0.05, sampling 0.9 | stud_3 |
| Test results (RF) | ROC-AUC 0.670, PR-AUC 0.725 (random 0.5 and 0.598); validation PR-AUC 0.743 (XGBoost 0.742, LR 0.714) | stud_3 |
| At threshold 0.5 | precision 0.640, recall 0.915, F1 0.753; 5,047 of 5,515 abandoned rows caught, 2,844 of 3,715 converted rows flagged | stud_3 |
| Feature importance | searches_per_minute 0.148, search_count 0.129, session_duration_sec 0.100, events_per_minute 0.081 | stud_3 |
| Calibration | Brier 0.217 (baseline 0.241); ECE 0.035 (was 0.083) | stud_3 |
| ONNX vs Python | max difference 2.7 × 10⁻⁷ (export fails at 10⁻⁴ on 2,000 rows) | stud_3 |
| Mid-term model | ROC-AUC 0.739 on 154 test sessions; 0.661 on the new test sessions | stud_3 |
| Thresholds | 0.65 / 0.70 / 0.80 from 37 sets (old: 0.40 / 0.65 / 0.80) | stud_3 (study), stud_2 (use) |
| Threshold study | validation reach 92.3% abandoning / 50.3% converting (old 96.5% / 63.0%); test Youden J 0.303 → 0.399; actions per session 1.41 → 1.15 | stud_3 |
| Gates | active; ≥ 5 activity events; ≤ 2 actions; ≥ 60 s apart; none at SESSION_END; 10% holdout | stud_2 |
| Exit intent | band to medium after a product view, to high with a cart | stud_2 |
| Demo mode | 0.30 / 0.45 / 0.60; 3 events; 3 actions; 20 s; no holdout | stud_2, stud_4 |
| Model time limit | 50 ms, then the rules-v1 fallback | stud_3 |
| Fallback rules-v1 | start 0.20; idle +0.20; 60 s inactive +0.15; leave checkout +0.20; remove item +0.10; ≥ 2 min checkout +0.10; 2 min without product view +0.10; clip 0.05–0.95; always treated as low | stud_3 |
| Actions | 14: high 3 (help chat, coupon, save cart), medium 5 (assistance, trust, cheaper alternative, low stock, pay later), low 6 (free-shipping progress, shipping info, delivery estimate, social proof, recommendation, reminder) | stud_2 |
| Coupon | single use; 5% up to Rs. 300; 30 min; one per shopper per week; daily budget; cart ≥ Rs. 1,499 by default | stud_2 |
| Other conditions | cheaper ≥ 20%; low stock ≤ 10 units; social proof ≥ 3 carts in 7 days; pay later from Rs. 3,000 (demo store); saved cart link 7 days | stud_2 |
| Webhooks | HMAC-SHA256; outbox; 5 tries over about 2.5 h | stud_2 |
| Selection modes, logged probability | rules 1; random 1/k; learning 0.95 + 0.05/k for its main choice, 0.05/k for another option (k = number of options) | stud_2, stud_3 |
| Learning mode | prior of 10 decisions each; switch at ≥ 1 − 0.05/m (99% for five actions); 5% tries | stud_3 |
| Holdout experiment | 5,000 sessions, 50% holdout, seed 4040, run on 3 December; planned for a 4.5-point effect with about 80% power | stud_3 |
| Result | 23.7% (390/1,643) vs 17.2% (262/1,527); +6.6 points; 95% CI 3.8–9.4; z = 4.58; p = 4.7 × 10⁻⁶ | stud_3 |
| True effect | 6.8 points (111 sessions) | stud_3 |
| All finished sessions | +2.1 points, p = 0.12 | stud_3 |
| Reach | planned leavers 78.1%, planned buyers 33.1%; 63.4% of sessions with a decision; 0.90 interventions per session | stud_3 |
| Rules only | +1.1 points, p = 0.73; reached 20.0% of planned leavers (97.5% of checkout hesitators) | stud_3 |
| Earlier 10% run | 25.6% vs 21.8%, 179 holdout sessions, p = 0.26 | stud_3 |
| REES46 | 2.4 million events → 40,000 sessions, 679,206 rows; base XGBoost 137 trees, ROC-AUC 0.692, PR-AUC 0.881 (80% abandoned), ECE 0.004 | stud_3 |
| On the demo store | 19,380 sessions; base alone 0.518 / 0.626; store-only 0.709 / 0.791 (ECE 0.008); fine-tuned 0.707 / 0.789; thresholds 0.75 / 0.85 / 0.85 | stud_3 |
| Data scarcity | 271 sessions: 0.741 fine-tuned vs 0.732; no difference from about 1,500 sessions | stud_3 |
| Pauses | 244,897 REES46 pauses, median 31 s; idle periods 1.0 → 4.0 (REES46 3.4); base ROC-AUC 0.521 → 0.534 | stud_3 |
| Policy experiments | 10,000 shoppers, seed 2027, purchases added per 100 treated sessions: random +2.06; Thompson after a random test +2.68; Thompson from zero +2.43; rules +3.35; learning from zero +3.22; learning after 54,207 decisions +3.70 | stud_3 |
| Learning vs rules | +0.27 (95% CI 0.10–0.44, p = 0.002), paired on the same shoppers; switched in 5.6% of decisions | stud_3 |
| Rules vs Thompson | +0.70 and +0.91 (p < 0.001) | stud_3 |
| Cost of learning | random tests about 590 purchases; payback after about 200,000 decisions; best per situation about 4.5, ideal per persona 4.9 per 100 decisions | stud_3 |
| Checks on the logs | replay 3.39 vs 3.32 measured; IPS / SNIPS / DR 21.1 / 21.5 / 21.3% vs 23.3% | stud_3 |
| Storage | 4 NATS subjects; 3 write attempts; NATS reconnect buffer 8 MB; sweeper: 30 min idle or 2 min after SESSION_END | stud_4 |
| Load test | 50 virtual shoppers, 1 min ramp-up + 2 min, 10 events per request (about 39 requests/s, about 390 events/s), 0 failures (8,286 / 8,282 / 8,264 requests) | stud_4 |
| Latency p95 | 3.07 ms (WSL), 3.26 ms (Docker), 5.20 ms (final version); inference 0.31 / 0.30 / 0.56 ms | stud_4 |
| Final version | 116–137 MiB; p95 5.0–6.3 ms over 4 runs | stud_4 |
| ONNX thread fix | 2.7 cores (39 requests/s) → 0.16 core; p95 7.17 → 3.26 ms; 95 MiB | stud_4 |
| Benchmarks | laptop: features 632 ns, policy 127 ns, prediction 27.2 µs; final version on Apple Silicon: 0.3 µs, 0.4 µs (rules) / 0.6 µs (learning), 5.7 µs | stud_4 |
| Burst | about 975 events/s; about 15,000 messages queued, written within about 70 s | stud_4 |
| Free plan | 512 MB memory, 0.15 CPU, one NATS connection, sleeps after about 15 min | stud_4 |
| Production start-up checks | JWT secret ≥ 32 characters; admin password ≥ 10; no open CORS or localhost; database over TLS | stud_4 |
| Live | events API median 6.0 ms (48 events); inference median 0.20 ms (p99 0.76 ms); cold start 13.6 s after 18 idle minutes (then 0.17 s); round trip 110–240 ms | stud_4 |
| Deployed | final commit live on Render and Vercel on 7 December (commit 5c7fa3a on `main`) | stud_4 |
| Tests | Go unit tests in 14 packages, 20 integration, 2 failure, 11 end-to-end (Playwright), 26 Python; all passing on 7 December | stud_4 |
| Report | 29 pages (cover + 4 front pages numbered i to iv + 24 numbered pages), 6 chapters, 42 references, 12 tables, 4 figures | stud_1 |

<a id="apx-b"></a>
### Appendix B. Glossary (A to Z)

- **A/B test, controlled experiment:** randomly split users into groups that get different treatments, then compare the outcomes. Our holdout experiment is one.
- **Abandoned session:** a session that ends without a purchase (label 1).
- **Action, retention action, intervention:** one short thing shown to a shopper, such as a delivery date or a coupon. We have 14.
- **Activity event:** a real shopping action (SESSION_START, page and product views, search, product click, cart and checkout events, PURCHASE). The policy waits for 5 of them.
- **API:** the program that receives requests and sends answers. Ours is written in Go.
- **At most once:** a delivery guarantee: each message is sent once and not stored, so it can be lost but never duplicated. Core NATS works this way.
- **AUC:** "area under the curve", a single number that summarises a ROC or PR curve.
- **Bagging and boosting:** two ways to combine many trees. Bagging (random forest) trains trees independently on random samples and averages them. Boosting (XGBoost) trains trees one after another, each fixing the earlier mistakes.
- **Bandit (multi-armed bandit):** the problem of choosing between options when you learn only about the option you chose. Choosing which action to show is one.
- **Base model, fine-tuning, transfer learning:** a model trained on a big dataset (REES46) and then trained further on a store's own data. Transfer learning is the general idea of reusing a model in a new setting.
- **Base rate:** the overall share of positives. Always guessing it gives a Brier score of 0.241 here.
- **Batch:** up to 50 events sent in one request.
- **Bonferroni correction:** when you make m comparisons, require each to pass a stricter level (here 0.05/m) so that the overall chance of a false result stays about 5%. Our learning mode's switching rule, 1 − 0.05/m, follows this idea.
- **Bootstrap:** draw the data again and again at random with replacement to see how much a result varies. It gives a confidence interval.
- **Brier score:** the average of (predicted probability − real outcome)². Lower is better.
- **Calibration:** whether the scores match reality. Of all sessions scored around 0.7, about 70% should end without a purchase.
- **Card and dialog:** a card is a small message in a corner (low and medium actions). A dialog is a message in the middle of the page (high actions).
- **CGO:** the part of Go that lets Go code call C code. The API uses it to call ONNX Runtime, which is a C/C++ library.
- **Challenger model:** a new model tested on a share of new sessions while the active model serves the rest.
- **Class weights:** a training option that gives the smaller class more importance. We removed it because it pushed our scores too low.
- **Clickstream:** the sequence of clicks and actions of a visitor.
- **Cold start:** the delay when a sleeping free server has to start again (13.6 s for us).
- **Confidence interval (95%):** a range that very likely contains the true value.
- **Confusion matrix:** a 2 × 2 table of correct and wrong predictions. At 0.5 on the test rows: 5,047 abandoned rows caught, 468 missed, 2,844 converted rows wrongly flagged, 871 correctly not flagged.
- **Continued boosting:** training more XGBoost trees on top of an existing model's trees, so the new model starts from what the old one learned. Used to fine-tune the REES46 base model.
- **Conversion:** a session that ends with a purchase (label 0).
- **CORS, origin:** a browser rule about which websites may call an API. Each store has its own list of allowed addresses (origins).
- **Database transaction:** a group of database changes that are saved all together or not at all. Each order is one transaction.
- **Demo mode:** a store setting for live demos: bands 0.30 / 0.45 / 0.60, 3 events, 3 actions, 20 s, no holdout.
- **Docker, Docker Compose:** Docker packs an app with everything it needs so it runs the same everywhere. Compose starts several containers together.
- **Doubly robust estimator:** a way to evaluate a policy on logs that combines a model of the reward with 1/p weights.
- **Early stopping:** stop adding trees (or training rounds) when the validation score stops improving. The REES46 base model stopped at 137 trees.
- **ECE (expected calibration error):** the weighted average gap between the predicted and the real rate over 10 score bins.
- **EMI, pay later:** paying in monthly instalments. The pay-later action shows the store's EMI offer.
- **Event, event time:** one shopper action, with the time it happened in the browser. We always compute with event time, not server time.
- **Exit intent:** the mouse leaves the window at the top, or the tab is hidden. It raises the risk band.
- **Exploration:** trying an option that does not look best, to keep learning (5% of decisions in our learning mode).
- **Failure test:** a test that stops a real service (Valkey or NATS) in the middle of a run and checks that the system keeps working.
- **Fallback (rules-v1):** simple hand-made scoring rules, used if the model is missing, fails or is too slow.
- **Feature, feature contract, parity test:** a feature is a number describing the session. The contract is the shared definition in `schemas/features.json`. The parity test checks that Go and Python give the same values.
- **Fisher's exact test:** an exact test that two proportions differ, for a 2 × 2 table.
- **F1:** a single score that balances precision and recall.
- **Gate:** one of the policy's checks before any action (active session, enough events, budget, cooldown).
- **Goroutine:** a very light thread in Go.
- **govulncheck, npm audit:** tools that check whether the code's dependencies have known security vulnerabilities (govulncheck for Go, npm audit for the web app).
- **GroupShuffleSplit:** a scikit-learn tool that splits data at random but keeps all rows of one group (here, one session) in the same set.
- **GRU, LSTM, RNN:** neural networks that read sequences. An RNN keeps a memory of earlier steps; an LSTM and a GRU are versions that remember for longer (the GRU is simpler). In our future work.
- **gzip:** a standard compression format. The SDK compresses bodies over 1 KB.
- **HMAC-SHA256:** a signature made with a shared secret key. The store uses it to check that a webhook really came from us.
- **Holdout group:** sessions for which the decision is made and saved but never shown. 10% normally, 50% in the experiment.
- **IDLE event:** sent after 30 seconds without input. It is a sign of hesitation.
- **Integration test:** a test that runs several parts together with the real PostgreSQL, Valkey and NATS.
- **Inverse propensity scoring (IPS):** weighting each logged result by one over the probability of its choice, so that other policies can be evaluated fairly on the same logs. SNIPS is the self-normalised version.
- **Isotonic regression:** a calibration method that fits a step-shaped, never-decreasing curve to a model's scores. We did not need it.
- **JWT:** JSON Web Token, a signed token. Ours use HS256 (a signature with a secret key).
- **k6:** a load-testing tool that simulates many users.
- **Label leakage:** when information about the answer sneaks into the inputs. We prevent it (no rows from PURCHASE or SESSION_END, status never a feature).
- **Latency:** how long a request takes.
- **Learning mode:** our selection mode that starts from the rules' choice and switches only when another action is very likely to sell more ("Learning from your rules" on the Settings page).
- **Logistic regression:** a simple linear model for probabilities, our baseline.
- **Mailpit:** a small tool in the Docker Compose stack that catches the test e-mails (for example saved carts) so they can be read without sending real mail.
- **mira.js:** the one-file version of our SDK that another store adds with a script tag and its site key.
- **MLP:** multilayer perceptron, a basic neural network of layers of connected units (used by Sakar et al.).
- **Model event:** one of the 11 event types that trigger a new score.
- **Multi-stage Dockerfile:** a Dockerfile that builds the program in one stage (with compilers) and copies only the result into a small final image.
- **NATS, JetStream:** NATS is a light message system. JetStream is the NATS layer that stores messages so none are lost.
- **NATS queue group:** a set of subscribers that share one subject, so each message is handled by only one of them. Our persistence worker subscribes this way.
- **NATS subject:** the "address" a message is published to. We use four: `mira.events.raw`, `mira.events.session`, `mira.predictions`, `mira.interventions`.
- **Neon, Upstash, Synadia Cloud, Render, Vercel:** the five free cloud services (PostgreSQL, Redis-compatible store, NATS, the API host, the web host).
- **Next.js:** a React framework for websites. Our store and admin dashboard use it.
- **ON CONFLICT DO NOTHING:** a PostgreSQL rule that ignores an insert if the row already exists, so a repeated message never creates a duplicate.
- **ONNX, ONNX Runtime:** ONNX is a standard file format for ML models. ONNX Runtime runs such a file fast from many languages, including Go.
- **Outbox:** a database table where webhooks wait until they are delivered, so none are lost when the store's server is down.
- **p50, p95, p99:** the time under which 50%, 95% or 99% of requests finish. p50 is the median.
- **Peeking:** checking a running experiment again and again and stopping when it looks good. It causes false positives.
- **Percentage points:** the plain difference between two percentages (23.7% − 17.2% ≈ 6.6 points), not a relative percentage.
- **Persistence worker:** the part of the API process that reads the NATS messages and writes them to PostgreSQL.
- **Persona:** a type of simulated shopper.
- **Platt scaling:** a calibration step that fits a sigmoid to a model's scores. We use it for a store's own model only if it helps.
- **Playwright:** a tool that drives a real browser automatically, used for our end-to-end tests.
- **Policy:** the rules that turn a score into a decision.
- **Power:** the chance of detecting a real effect of a given size. 80% is the usual target.
- **Precision and recall:** precision is, of the sessions we flag, how many really abandon. Recall is, of those that really abandon, how many we flag.
- **Prometheus, Grafana:** Prometheus collects metrics. Grafana shows them as charts.
- **Propensity:** the probability with which a decision chose its action. We log it for every decision.
- **PR-AUC:** the area under the precision-recall curve. Random equals the share of positives (0.598 here).
- **p-value:** if there were no real difference, the chance of seeing a difference at least this large by luck. Below 0.05 is called significant.
- **Ramp-up:** the start of a load test, when the number of virtual users grows gradually (one minute in ours).
- **Random forest:** many decision trees trained on random samples and features, then averaged.
- **Random test:** our selection mode that picks any possible action, or nothing, with equal chance.
- **Rate limit:** a cap on how many requests are allowed per minute.
- **REES46:** a public dataset of real shoppers' views, carts and purchases from a large online store.
- **Reliability curve:** a plot of the average predicted score against the real rate in each bin. A well-calibrated model stays close to the diagonal.
- **Research question (RQ):** one of the six questions in Section 3.4 that the experiments answer (Section 5.10).
- **Risk score, risk band:** the model's probability of no purchase, and the band it falls in (low, medium, high).
- **ROC-AUC:** the chance that a random abandoned session scores higher than a random converted one. 0.5 is random.
- **SDK:** software development kit. Here, our small browser library that records and sends events.
- **Selection mode:** how one action is picked when several are possible: fixed rules, a random test or the learning mode.
- **Session, session state:** one visit, and its running summary (counters, cart, times) kept in Valkey.
- **SETNX:** "set if not exists", a Valkey/Redis command. We use it to detect duplicate event IDs.
- **SHA-256 hash:** a fingerprint of a file. We check the ONNX Runtime download against a known hash so we know it is exactly the expected file.
- **Sim-to-real gap:** results from a simulator may not hold in the real world, because a model can learn details of the simulator that do not exist in reality.
- **Simulator:** our Python program that pretends to be shoppers and uses the real API.
- **Site, site key:** a store that uses MIRA, and its public key.
- **Situation:** in the learning mode, the shopper's stage (browsing, cart, checkout) and behaviour (going straight ahead, comparing, hesitating).
- **Sweeper:** a background job that closes finished sessions as converted or abandoned.
- **T-learner, X-learner:** uplift methods. A T-learner trains one model on treated and one on untreated people and takes the difference; an X-learner refines this when one group is much smaller.
- **Thompson sampling:** a bandit method that picks each action with the probability that it is the best one. Our earlier version used it.
- **Threats to validity:** the reasons why a result might not mean what it seems to mean (Section 5.10).
- **Threshold:** a cut-off score (0.65, 0.70, 0.80).
- **TLS:** encryption for network connections (the "s" in https).
- **Training/serving skew:** when the features computed for training differ from those computed live, so the model gets inputs it never learned from.
- **Unit test:** a test of one small piece of code on its own.
- **Uplift modelling:** predicting how much an action would **change** a person's outcome, instead of just their risk.
- **Valkey:** an open-source, Redis-compatible in-memory data store.
- **Virtual user (virtual shopper):** in k6, a small script that behaves like one user. We ran 50.
- **Webhook:** a message our API sends to a store's own server when something happens.
- **WSL:** Windows Subsystem for Linux, which runs Linux inside Windows.
- **XGBoost:** a popular boosted-trees library.
- **Youden's J:** true positive rate − false positive rate. Here: abandoning sessions reached − converting sessions reached.
- **z-test (two-proportion):** a test of whether two percentages differ more than chance would explain.
