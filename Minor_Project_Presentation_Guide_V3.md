# MIRA Stream: PPT Explanation, Presentation and Viva Preparation Guide (Version 2)

**Project:** Dynamic Micro-Session Intent and Cart Abandonment Interceptor (MIRA Stream: Real-Time Behavioural Analytics and Adaptive Intervention Platform for E-Commerce)
**Presentation:** `MiraStream_BTP1_EndSem_Presentation.pptx` (12 slides, with speaker notes; the `.pdf` is the same deck)
**For:** the four presenters, called **stud_1**, **stud_2**, **stud_3** and **stud_4** in this guide
**Updated:** 10 December 2026

This guide is only about the **presentation**. It is written so that you do not need to open the PowerPoint while you prepare. For every slide it gives:

1. **Where it is in the PPT:** the slide number, the title, the layout (what is on the left, right, top and bottom), and who presents it.
2. **What the slide says:** the actual text, tables and numbers of the slide, copied from the deck, with charts given as data tables and diagrams and screenshots described in detail.
3. **What it means:** the explanation of every point, number and visual, in simple words, and how it connects to the rest of the project.
4. **How to present it:** a ready-to-speak script (it follows the speaker notes in the deck) with the transition to the next slide.
5. **Questions and answers:** the questions a professor is likely to ask about that slide and the technology behind it, with answers you can say aloud.

Numbers in square brackets, like [6], are reference numbers. They are the same on the slides and in the report. Where a slide summarises a part of the report, the report section is named in brackets (for example "report, Section 5.4") so that you know where the full details are.

<a id="how-to-use"></a>
## How to use this guide

**Find your slides.** Write the real names next to the labels:

| Label | Slides | Speaking time | What your slides cover | Real name (fill in) |
|---|---|---|---|---|
| stud_1 | 1, 2, 3, 4 | about 4:30 | Title, the problem and objectives, the literature, the work done since the mid-term | |
| stud_2 | 5, 6 | about 3:30 | The system architecture, the policy and the 14 actions | |
| stud_3 | 7, 8 | about 3:15 | The model results, real shopper data, the two experiments | |
| stud_4 | 9, 10, 11, 12 | about 3:45 | Performance, deployment and tests, the live demo, the conclusion, the references | |

**Read in this order.**

1. [Part 0](#p0): the twelve slides at a glance and how they connect.
2. [Common Core](#cc): the whole project in simple words, which every slide depends on. **Every student reads all of it.**
3. Your own section in [Part 1](#p1): for each of your slides, its content, its explanation, your script and its questions.
4. The other students' slide content (the "B" sections), so that you can answer a follow-up about any slide.
5. The [deck-wide questions](#s5), the [common viva questions](#cc-9) and the appendices ([numbers](#apx-a), [glossary](#apx-b), [questions only your group can answer](#apx-c)).

**Practise the scripts in your own words.** They are a guide to what to say and in which order, not a text to learn by heart.

<a id="contents"></a>
## Contents

- [How to use this guide](#how-to-use)
- [Part 0. The slides at a glance](#p0)
  - [0.1 The twelve slides and who presents them](#p0-1)
  - [0.2 How the slides tell one story](#p0-2)
- [Common Core. The whole project for all four students](#cc)
  - [CC.1 The project in one sentence](#cc-1)
  - [CC.2 The project in one minute](#cc-2)
  - [CC.3 The story of one visit](#cc-3)
  - [CC.4 The three big ideas, and the one honest point](#cc-4)
  - [CC.5 How the system works: the three paths](#cc-5)
  - [CC.6 The technologies, and why we chose each one](#cc-6)
  - [CC.7 How the slides connect](#cc-7)
  - [CC.8 Words you must know](#cc-8)
  - [CC.9 Common viva questions (any of you may be asked)](#cc-9)
- [Part 1. Slide-by-slide preparation for each student](#p1)
  - [1.1 stud_1: Slides 1 to 4](#s1)
    - [1.1.A Your slides](#s1-a)
    - [1.1.B Slide content and detailed explanation](#s1-b)
      - [Slide 1. Title](#slide-1)
      - [Slide 2. Introduction and Problem Statement](#slide-2)
      - [Slide 3. Literature Survey](#slide-3)
      - [Slide 4. Work Done After the Mid-Term Evaluation](#slide-4)
    - [1.1.C How to explain and present your slides](#s1-c)
    - [1.1.D Viva questions triggered by your slides](#s1-d)
    - [1.1.E Key terms, numbers and caveats for your slides](#s1-e)
  - [1.2 stud_2: Slides 5 and 6](#s2)
    - [1.2.A Your slides](#s2-a)
    - [1.2.B Slide content and detailed explanation](#s2-b)
      - [Slide 5. System Architecture](#slide-5)
      - [Slide 6. Intervention Policy and the 14 Actions](#slide-6)
    - [1.2.C How to explain and present your slides](#s2-c)
    - [1.2.D Viva questions triggered by your slides](#s2-d)
    - [1.2.E Key terms, numbers and caveats for your slides](#s2-e)
  - [1.3 stud_3: Slides 7 and 8](#s3)
    - [1.3.A Your slides](#s3-a)
    - [1.3.B Slide content and detailed explanation](#s3-b)
      - [Slide 7. Model Results and Real Shopper Data](#slide-7)
      - [Slide 8. Experiments: Does It Help, and Which Action?](#slide-8)
    - [1.3.C How to explain and present your slides](#s3-c)
    - [1.3.D Viva questions triggered by your slides](#s3-d)
    - [1.3.E Key terms, numbers and caveats for your slides](#s3-e)
  - [1.4 stud_4: Slides 9 to 12, including the live demo](#s4)
    - [1.4.A Your slides](#s4-a)
    - [1.4.B Slide content and detailed explanation](#s4-b)
      - [Slide 9. Performance, Deployment and Testing](#slide-9)
      - [Slide 10. Demo](#slide-10)
      - [Slide 11. Conclusion and Future Work](#slide-11)
      - [Slide 12. References and Thank You](#slide-12)
    - [1.4.C How to explain and present your slides](#s4-c)
    - [1.4.D Viva questions triggered by your slides](#s4-d)
    - [1.4.E Key terms, numbers and caveats for your slides](#s4-e)
  - [1.5 Deck-wide questions (any of you may be asked)](#s5)
    - [1.5.A Questions about the deck and the talk](#s5-a)
    - [1.5.B Follow-up questions that move between slides](#s5-b)
- [Appendices (shared by everyone)](#apx)
  - [Appendix A. Numbers behind the slides](#apx-a)
  - [Appendix B. Glossary (A to Z)](#apx-b)
  - [Appendix C. Questions only your group can answer](#apx-c)

---

<a id="p0"></a>
## Part 0. The slides at a glance

<a id="p0-1"></a>
### 0.1 The twelve slides and who presents them

| Slide | Title on the slide | Presenter | Time | Main message in one line |
|---|---|---|---|---|
| 1 | Dynamic Micro-Session Intent and Cart Abandonment Interceptor (title slide) | stud_1 | 0:30 | Who we are, and the idea in one sentence |
| 2 | Introduction and Problem Statement | stud_1 | 1:30 | Most carts are abandoned, a full cart is weak evidence, so act during the visit, fast |
| 3 | Literature Survey | stud_1 | 1:15 | Each part is well studied; no small open system joins them all |
| 4 | Work Done After the Mid-Term Evaluation | stud_1 | 1:15 | From a prototype on one laptop to a measured, deployed retention platform |
| 5 | System Architecture | stud_2 | 1:45 | One batch, five steps, a few milliseconds; the database is off the request path |
| 6 | Intervention Policy and the 14 Actions | stud_2 | 1:45 | Gates, bands and conditions decide **whether** and **what**; showing nothing is allowed |
| 7 | Model Results and Real Shopper Data | stud_3 | 1:30 | A moderate but well-calibrated model; real data helps only small stores |
| 8 | Experiments: Does It Help, and Which Action? | stud_3 | 1:45 | The measurement finds the known effect; simple rules are hard to beat |
| 9 | Performance, Deployment and Testing | stud_4 | 1:00 | Far below the latency targets, deployed for free, fully tested |
| 10 | Demo | stud_4 | 1:45 | The system working live, from click to decision log |
| 11 | Conclusion and Future Work | stud_4 | 0:45 | What we built, what is honest about it, what comes next |
| 12 | References | stud_4 | 0:15 | Sources, links, thanks and questions |
| | **Total** | | **15:00** | |

**What every slide looks like.** All slides use a maroon, ochre and grey theme. Every slide except the title has its title in maroon at the top with a thin maroon line under it, the footer "MIRA Stream | BTP-1 End-Semester Evaluation" at the bottom left, and the slide number at the bottom right. Tables have a maroon header row. In the charts, maroon is used for the main result (ROC-AUC, the treated group) and ochre or grey for the comparison.

<a id="p0-2"></a>
### 0.2 How the slides tell one story

The talk is one story in four steps, and each step needs the one before it:

1. **Why** (slides 1 to 4, stud_1): the problem, what others did, what we set out to build and how fast it must be, and what changed since the mid-term. Slide 4 is a preview: each of its rows is explained later in the talk (rows "Data and model", "Experiment", "Choosing the action" and "Real data" on slides 7 and 8; "Retention actions" and "Many stores" on slides 5 and 6; "Deployment" on slide 9).
2. **How it works** (slides 5 and 6, stud_2): how one batch of events becomes a decision, and how the policy decides whether to act and what to show.
3. **Does it work** (slides 7 and 8, stud_3): how good and how well calibrated the risk score is, and what the two experiments found.
4. **Does it hold up for real, and what next** (slides 9 to 12, stud_4): speed, deployment, tests, the live demo, the conclusion, the limits and the future work.

**Where one topic appears on more than one slide**

| Topic | Introduced on | Explained in detail on |
|---|---|---|
| The latency targets (100 ms and 20 ms at p95) | Slide 2 | Slide 9 (measured: 3.07 to 5.20 ms and 0.30 to 0.56 ms) |
| The 50 ms model limit and the rules-v1 fallback | Slide 3 (Clipper [23]) | Slide 5 (fourth point); the fallback's effect alone (+1.1 points) on slide 8 |
| The thresholds 0.65 / 0.70 / 0.80 | Slide 4 (37 sets) | Slide 6 (how the policy uses them) and slide 7 (how they were chosen) |
| Calibration (ECE 0.083 → 0.035) | Slide 3 (calibration papers), slide 4 | Slide 7 |
| The holdout group | Slide 3 (Kohavi [27]), slide 4 | Slide 6 (10% of sessions) and slide 8 (the 5,000-session experiment, 50% holdout) |
| The three selection modes | Slide 4 | Slide 6 (what each mode does) and slide 8 (which one adds the most purchases) |
| REES46 and fine-tuning | Slide 3, slide 4 | Slide 7 (right side) |
| NATS and PostgreSQL in the background | Slide 5 | Slide 9 (deployment) and slide 11 (the limitation: core NATS can lose a message) |
| The simulator and its five personas | Slide 3 (Moe [3]), slide 5 (bottom row) | Slide 7 (per-persona result) and slide 8 (the caveat in italics) |
| Real users | Slide 4 ("Still open") | Slide 11 (limitations, and the pilot as future work) |

**Ideas every student must be able to explain in two sentences**, whatever their slides: the story of one visit ([CC.3](#cc-3)), the 25 features in their seven groups (slide 5), the thresholds 0.65 / 0.70 / 0.80 (slide 6), the 14 actions by band (slide 6), the 10% holdout group (slide 6), and the honest limit that all our store data is simulated (slides 4, 8 and 11).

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

Follow one shopper through the system. Once you understand this table, you understand the project. The last column says on which slide the step appears, and who presents it.

| Step | What the shopper does | What happens inside MIRA Stream | Shown on slide (presenter) |
|---|---|---|---|
| 1 | Opens the store | The SDK (our small JavaScript library in the store) asks the API for a **session token**. The request carries the store's public **site key**, and the API checks that the page comes from one of that store's allowed addresses. 10% of new sessions are secretly put in the **holdout** group, and the session is given a model version (the store's model, or a "challenger" model that is being tested). | Slide 5, browser box and step 1 (stud_2) |
| 2 | Looks at three products | The SDK records events like PAGE_VIEW, PRODUCT_VIEW and PRODUCT_CLICK. It sends them in a **batch** every 5 seconds, or as soon as 10 are waiting. | Slide 5, browser box (stud_2) |
| 3 | (in the background) | For each batch the Go API checks the token and the limits, removes duplicate events and updates the **session state** in Valkey (fast in-memory storage). If the batch has a "model event", it calculates the **25 features** and gets one **risk score** from the model. No action yet: the policy waits for at least 5 activity events. | Slide 5, steps 1 to 4 (stud_2); the model on slide 7 (stud_3) |
| 4 | Adds a product to the cart | ADD_TO_CART. Features like `cart_items` and `cart_value` change. The cart is still below the free-shipping amount of Rs. 999. | Slides 5 and 6 (stud_2); the cart in the slide 10 screenshot (stud_4) |
| 5 | Opens the checkout, then moves the mouse up towards the tab bar, as if to close the tab | CHECKOUT_START, then **EXIT_INTENT**: the mouse left the window at the top. (A shopper who just stops for 30 seconds sends **IDLE** instead.) Both are model events, so the session is scored again. | Slide 6, exit intent (stud_2); slide 10, demo step 2 (stud_4) |
| 6 | (in the background) | Suppose the score is 0.62, just below the lowest band (0.65). But this is an exit intent with items in the cart, so the policy raises the band to **high**. The limits are fine, so it lists the actions that are possible right now, in a fixed order. With **fixed rules** it takes the first one, here the offer of the store's **help chat**, because the shopper is in the checkout. The answer goes back **in the same response**. | Slide 6 (stud_2); the selection modes compared on slide 8 (stud_3) |
| 7 | Sees the offer | A high-band action appears as a **dialog** in the middle of the page. A low or medium one would be a small **card** in a corner. If this session is in the holdout group, the decision is saved but **nothing is shown**. | Slide 6, note under the table (stud_2); slide 10 screenshot (stud_4) |
| 8 | Clicks it or closes it | INTERVENTION_CLICKED or INTERVENTION_DISMISSED is saved. An action the shopper has already seen or dismissed is not shown again in this session. | Slide 10, demo step 4 (stud_4) |
| 9 | Buys, or leaves | An order goes through our API in one database transaction, and PURCHASE marks the session **converted** at once. Otherwise a background job (the **sweeper**) marks it **abandoned** after 30 minutes without activity, or 2 minutes after the tab closes. If the store asked for it, its own server is told through a signed **webhook** (for example, "a session with a cart was abandoned"). | Slides 4 and 5: orders, webhooks, sites (stud_1, stud_2); the sweeper is behind slide 9 (stud_4) |
| 10 | (always, in the background) | Every event, prediction and decision is published to **NATS**. A worker writes it to **PostgreSQL**. The shopper never waits for the database. Each decision also stores which actions were possible and the probability of the one chosen. | Slide 5, NATS → Worker → PostgreSQL (stud_2) |
| 11 | (offline, later) | From the stored sessions (and the REES46 data) we build datasets, train models and export them to **ONNX** files. A store's own model is uploaded through the admin page and made active, or tested as a challenger on a share of new sessions. | Slide 5, bottom row (stud_2); slide 7 (stud_3) |

<a id="cc-4"></a>
### CC.4 The three big ideas, and the one honest point

1. **Predict.** A model gives a risk score in well under a millisecond, and its scores are **calibrated**: a score of 0.7 really means about 70% of such sessions end without a purchase.
2. **Decide.** A **policy** with three risk bands, strict limits and **14 actions**, each with its own condition, decides what to show. It is allowed to show **nothing**. The store chooses how one action is picked: **fixed rules**, a **random test** or a **learning mode**.
3. **Measure.** A **holdout group** and experiments planned in advance tell us whether the actions change anything. Every decision also logs the probability of its choice, so other ways of choosing can be checked later on the same logs.

**The honest point that every student must always remember:** all our store data comes from our own simulator. Real shoppers enter only through the public REES46 dataset. Our results prove that the system and our way of measuring work. They do not prove a real business effect. If a professor pushes on this, agree calmly. It is written in our report, our slides and our conclusion.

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
### CC.7 How the slides connect

These are the points where one slide depends on another. Know the ones that touch your slides, so you can explain the link yourself when a professor follows a question from one slide to the next.

| Link | From | To | What passes between them |
|---|---|---|---|
| The goal and the targets | Slide 2 (stud_1): 100 ms and 20 ms at p95 | Slide 9 (stud_4) | The load test measures exactly these two targets: 3.07 to 5.20 ms and 0.30 to 0.56 ms |
| The 25 features | Slide 5 (stud_2): computed in Go from the session state | Slide 7 (stud_3): the model's inputs, computed in Python for training | The parity test proves both give the same numbers |
| The risk score | Slide 7 (stud_3): the model; slide 5: the 50 ms limit and the rules-v1 fallback | Slide 6 (stud_2): the policy compares it with the thresholds | A probability between 0 and 1, plus whether the fallback was used |
| The thresholds 0.65 / 0.70 / 0.80 | Slide 7 (stud_3): the threshold study (37 sets, Youden's J) | Slide 6 (stud_2): the policy's bands | The policy uses the bands that the study chose |
| The possible actions and their probabilities | Slide 6 (stud_2): which actions are possible, and the three selection modes | Slide 8 (stud_3): which mode adds the most purchases | Every decision logs the possible actions, the choice and its probability; the experiments and replays use these logs |
| The holdout group | Slide 6 (stud_2): 10% of sessions never see an action | Slide 8 (stud_3): the holdout experiment, with a 50% holdout | A fair comparison group |
| Storage in the background | Slide 5 (stud_2): the API publishes to NATS | Slides 9 and 11 (stud_4): deployment on Synadia Cloud and Neon; the limitation that core NATS can lose a message | Messages on four NATS subjects, written to PostgreSQL by the worker |
| The demo | Slides 5 and 6 (stud_2): SDK, policy, actions; slide 7 (stud_3): the score | Slide 10 (stud_4) | What the panel sees on screen and in the decision log |
| The limits | Slide 4 ("Still open"), slide 7 (per-persona AUC), slide 8 (programmed effects) | Slide 11 (stud_4): Limitations | The honest limits in the conclusion |

<a id="cc-8"></a>
### CC.8 Words you must know

The full glossary is in [Appendix B](#apx-b). These are the most important words; each one appears on the slides named in brackets.

- **Session** *(slides 2, 5)*: one visit by one anonymous shopper, from opening the site until they buy or leave.
- **Event** *(slide 5)*: one action, with a time, for example "viewed product 12". There are 17 event types.
- **Batch** *(slide 5)*: a group of up to 50 events sent together in one request.
- **SDK** *(slides 2, 5)*: our small JavaScript library inside the store pages. It records events and sends them. Another store can use the same code as one file, **mira.js**.
- **API** *(slide 5)*: our Go server. It receives the batches and answers them.
- **Feature** *(slides 2, 5)*: a number that describes the session so far, for example "searches per minute". We use 25.
- **Risk score** *(slides 6, 7)*: the model's probability (0 to 1) that the session will end **without** a purchase.
- **Threshold / risk band** *(slides 6, 7)*: cut-off scores. Below 0.65 nothing is shown. 0.65 to 0.70 is low, 0.70 to 0.80 medium, 0.80 and above high.
- **Exit intent** *(slides 6, 10)*: the mouse leaves the window at the top, or the tab is hidden. The SDK sends EXIT_INTENT, and the policy raises the band.
- **Intervention or action** *(slides 4, 6)*: one short thing shown to the shopper. There are 14, from a cart reminder or a delivery date to a single-use coupon or the store's help chat.
- **Policy** *(slide 6)*: the rules that decide whether to show an action, and which one.
- **Selection mode** *(slides 6, 8)*: how one action is picked when several are possible: fixed rules, a random test or the learning mode.
- **Holdout group** *(slides 6, 8)*: randomly chosen sessions for which the system makes its decision but never shows it. They are the fair comparison group.
- **Conversion / abandonment** *(slides 2, 8)*: the session ends with a purchase / without a purchase.
- **Site** *(slides 4, 5)*: a store that uses MIRA, with its own key, settings and, if it wants, its own model. Our demo store is one site.
- **p95** *(slides 2, 9)*: 95 out of 100 requests are faster than this time.
- **Persona** *(slides 3, 5, 7)*: a type of simulated shopper. We have five.
- **REES46** *(slides 3, 4, 7)*: a public dataset of real shoppers' views, carts and purchases from a large online store.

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
A: "Stream" because the shopper's actions reach the server as a continuous stream of events and are handled as they arrive. None of our documents spell out "MIRA". Agree on one answer as a group before the day ([Appendix C](#apx-c)) and give the same answer every time.

**Q: The notice says "Car Abandonment". Which is right?**
A: "Cart" is right: putting things in an online shopping cart and leaving without paying. "Car" is a typing mistake in the notice. Our report and slides use "Cart".

#### About the data and the honesty of the results

**Q: Isn't the whole evaluation circular? You built the simulator and then measured it.**
A: The model and the experiment results describe our simulator, not real shoppers, and we say this on the slides and in the report. What the simulation does prove is that the engineering works (latency, reliability, correct features, no lost events) and that our measurement methods recover a known effect correctly: we measured +6.6 points when the simulator's own log says the true effect was +6.8. It is like testing a thermometer in water whose temperature you already know. *(Details: stud_3.)*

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
A: Answer from the fill-in sheet in [Appendix C](#apx-c). Each person names their real main parts in one sentence. Do not claim work you did not do. It is fine to say "I present this part; it was built mainly by [name], and I worked on [your part]".

**Q: What was the hardest part?**
A: The report names the real difficulties: keeping the features the same in two languages, handling failures, choosing thresholds and measuring effects honestly. Concrete examples are the ONNX threads wasting CPU in Docker, requests becoming slow while Valkey was down, and finding out that a bandit needs far more data than we expected. Each of you should also be ready to describe the hardest part of **your own** work ([Appendix C](#apx-c)).

**Q: What would you do differently if you started again?**
A: Plan the experiments and the calibration check from the start, instead of after the mid-term, and look for a way to collect at least a small amount of real user data earlier. (Change this to your own honest answer.)

**Q: What did you learn from this project?**
A: The main lesson in our conclusion: most of the work in a real-time machine learning system is **not in the model**. It is in keeping the features the same in two languages, handling failures, choosing thresholds and measuring effects honestly. Each of you should add one personal lesson from your own part.

**Q: Is the project finished? What would BTP-2 be?**
A: The system is complete and deployed, but one thing is open: testing with real shoppers. BTP-2 would start with the future-work list: a pilot with real users, with the store's model fine-tuned from the REES46 base, then uplift modelling and faster learning signals once there is enough real data. *(Details: stud_4.)*

---

<a id="p1"></a>
## Part 1. Slide-by-slide preparation for each student

For each student: **A** lists your slides; **B** gives, slide by slide, where the content is in the PPT, the actual content of the slide and what it means; **C** is your speaking script with the transitions; **D** has the questions each slide can trigger, with answers, including the technology behind it; **E** explains the key terms and numbers on your slides and the caveats you must be able to defend.

<a id="s1"></a>
### 1.1 stud_1: Slides 1 to 4

<a id="s1-a"></a>
#### 1.1.A Your slides

| Slide | Title | Time |
|---|---|---|
| 1 | Title | 0:30 |
| 2 | Introduction and Problem Statement | 1:30 |
| 3 | Literature Survey | 1:15 |
| 4 | Work Done After the Mid-Term Evaluation | 1:15 |
| | **Your block** | **4:30** |

<a id="s1-b"></a>
#### 1.1.B Slide content and detailed explanation

<a id="slide-1"></a>
##### Slide 1. Title

**Where it is in the PPT:** Slide 1 of 12, the title slide (no slide number is printed on it). Presented by stud_1, about 0:30.

###### What the slide says (actual content)

*Top of the slide:* the NSUT logo on the left, with the heading **NETAJI SUBHAS UNIVERSITY OF TECHNOLOGY (EAST CAMPUS)** and, under it, *Department of Computer Science and Engineering*, then a thin line and **B.Tech. Project (BTP-1) End-Semester Evaluation**.

*Centre:*

> **Dynamic Micro-Session Intent and Cart Abandonment Interceptor**
> *MIRA Stream: Real-Time Behavioural Analytics and Adaptive Intervention Platform for E-Commerce*

| Submitted by: | Under the guidance of: |
|---|---|
| Yash Bhola (2023UCB6030) | Dr. Ram Shringar Raw |
| Anuj Sharma (2023UCB6040) | Department of Computer Science and Engineering |
| Kunal Parewa (2023UCB6045) | |
| Keshav Dubey (2023UCB6059) | |

*Bottom:* B.Tech. (CSDA), Semester VII | December 2026

**Layout:** the university block at the top, the registered title in large bold type with the MIRA Stream subtitle in italics under it, then two columns (students on the left, supervisor on the right), and the programme and date at the bottom.

###### What it means

**What the title means, word by word**

- **Dynamic:** it changes during the visit. A new score is computed after every important action.
- **Micro-session:** one short visit by one anonymous shopper. We do not use months of customer history.
- **Intent:** what the shopper is likely to do, buy or leave.
- **Cart abandonment:** putting things in the cart and leaving without paying.
- **Interceptor:** the system steps in with one small action before the shopper leaves.

**The subtitle** names the system, **MIRA Stream**. "Real-time behavioural analytics" means we analyse the shopper's behaviour while it happens. "Adaptive intervention" means the action depends on the risk, on what the shopper is doing and, in the learning mode, on what has worked before. "Stream" fits because the shopper's actions reach the server as a continuous stream of events.

<a id="slide-2"></a>
##### Slide 2. Introduction and Problem Statement

**Where it is in the PPT:** Slide 2 of 12, "Introduction and Problem Statement". Presented by stud_1, about 1:30. Layout: on the left, "The problem", ending with our goal and the speed targets. On the right, our six objectives.

###### What the slide says (actual content)

*Left column, heading "The problem":*

- About 70% of online shopping carts are abandoned [1]
- But many shoppers use the cart only to save items or compare prices [2], so a discount pop-up for everyone wastes money and annoys people
- Stores usually react after the visit, with an e-mail, and only for logged-in customers
- **Our goal:** while the shopper is still on the site, estimate the risk that the visit ends without a purchase, and decide in the same request whether one short action is worth showing
- It has to be fast: p95 below 100 ms for the events API and below 20 ms for the model

*Right column, heading "Objectives" (numbered):*

1. Demo store and a browser SDK that sends shopper events in batches without losing them
2. Go API that keeps the live state of each session and saves all data in the background
3. 25 behaviour features, calculated the same way in Go and in Python
4. Three classifiers compared; the best one runs through ONNX, and each store can train its own model
5. A policy with 14 retention actions, limits and a holdout group; the action chosen by rules, a random test or learning
6. Measure the effect with planned experiments, load test the system and deploy it on free cloud plans

###### What it means

**What each point on the left means**

- **"About 70% of online shopping carts are abandoned [1]."** The Baymard Institute combined the results of 50 studies. The average abandonment rate is a little over 70%. So out of 10 people who add something to the cart, about 7 leave without paying.
- **"Many shoppers use the cart only to save items or compare prices [2]."** Kukar-Kinney and Close found this in a survey of shoppers. So a full cart does not always mean "this person wants to buy and needs help". If you give everyone a discount pop-up, you give money to people who would have bought anyway, and you annoy people who were only looking.
- **"Stores usually react after the visit, with an e-mail."** The usual fix is a reminder e-mail the next day. It works only for logged-in customers, because the store needs an e-mail address. Anonymous visitors get nothing.
- **"Our goal."** During the visit, after each batch of events, estimate the risk that the visit ends without a purchase, and decide **in the same request** whether one short action is worth showing. Showing nothing is also a valid decision.
- **"It has to be fast."** An action helps only while the shopper is still on the page. We set two targets at the start and never changed them: the events API must answer in under **100 ms at p95**, and the model in under **20 ms**. About 0.1 second is the usual limit for something to feel instant to a person. "p95 below 100 ms" means 95 out of every 100 requests must be faster than 100 ms. We use p95 instead of the average because a few slow requests are what make a website feel slow [24].

**The six objectives on the right, in simple words**

1. A **demo store** (40 products in five categories, search, product and compare pages, a cart and a checkout with a simulated payment) and a **browser SDK** that sends the shopper's events in batches without losing them.
2. A **Go API** that keeps the live state of each session in Valkey and saves all data to PostgreSQL in the background.
3. **25 behaviour features**, calculated in exactly the same way in Go (for the live server) and in Python (for training).
4. **Three classifiers** compared. The best one runs through **ONNX** with a time limit and a fallback, and each store can train **its own model**, starting from real shopper data.
5. A **policy with 14 retention actions**, risk bands, limits and a holdout group, and three ways of choosing the action: **rules, a random test or learning**.
6. **Measure the effect** with planned experiments, **load test** the system and **deploy** it on free cloud plans.

*How to use the slide:* the left side is a story (problem → twist → current fix → our goal → speed). The right side is a checklist; the rest of the talk delivers each item, so you can point at it and say "you will see each of these in the next slides".

<a id="slide-3"></a>
##### Slide 3. Literature Survey

**Where it is in the PPT:** Slide 3 of 12, "Literature Survey". Presented by stud_1, about 1:15. Layout: a table with eight topics, the main papers, and what we used from each. At the bottom, the **gap**.

###### What the slide says (actual content)

| Topic | Main papers | What we used in our project |
|---|---|---|
| Why carts are abandoned | Kukar-Kinney & Close [2]; Moe [3] | A full cart alone is weak evidence; five shopper types (personas) in our simulator |
| Purchase intent from clicks | Sakar et al. [6]; Requena et al. [7] | Session-level features; act only for likely leavers |
| Calibration and thresholds | Niculescu-Mizil & Caruana [14]; Guo et al. [16]; Youden [19] | Brier score and ECE; Youden's J to pick the thresholds |
| Serving with a time limit | Clipper [23]; Dean & Barroso [24] | 50 ms limit with a rule fallback; look at p95 and p99 |
| Online experiments | Kohavi et al. [27]; Johari et al. [29] | Holdout group; analysis fixed before the run |
| Choosing the action | Li et al. [32]; Chapelle & Li [33]; Horvitz & Thompson [34]; Dudík et al. [36] | Log the probability of every choice; learning mode; replay of the logs |
| Simulated users | RecSim [37]; Virtual-Taobao [38] | Simulator that uses our real API; results may not carry over [39] |
| Real data and transfer | REES46 data [40]; Pan & Yang [41] | Base model on real shoppers, fine-tuned for each store |

> **Gap:** each topic is well studied on its own, but we did not find a small, open system that joins all of them, including a policy that can also decide not to show anything. We did not try to invent a new algorithm.

###### What it means

**Each row explained**

| Topic | What the papers found | What we did with it |
|---|---|---|
| Why carts are abandoned | **Kukar-Kinney & Close [2]:** the cart is often a place to keep items while researching or planning. **Moe [3]:** store visits can be grouped into buying, browsing, searching and knowledge-building visits, with very different chances of buying. | A full cart alone is weak evidence. Our simulator has **five shopper types (personas)**, an idea taken from Moe. |
| Purchase intent from clicks | **Sakar et al. [6]:** a real-time system that uses session-level numbers (pages visited, time on product pages) with an MLP and an LSTM, and shows content only to visitors likely to leave. **Requena et al. [7]:** intent can be predicted even from short, simplified browsing sequences. | We use **session-level features**, and we act **only for likely leavers**. Sakar et al. is the paper **closest to our idea**. |
| Calibration and thresholds | **Niculescu-Mizil & Caruana [14]:** boosted trees push scores away from 0 and 1, while random forests are often reasonably calibrated. **Guo et al. [16]:** the expected calibration error (ECE). **Youden [19]:** the J statistic for choosing a threshold. | We check calibration with the **Brier score and ECE**. We choose thresholds with **Youden's J**. |
| Serving with a time limit | **Clipper [23]:** a model-serving system that meets its latency targets partly by not waiting for slow models. **Dean & Barroso [24]:** the rare slow responses decide how fast a system feels, so measure the tail (p95, p99), not just the average. | A **50 ms limit** on the model with a **rule-based fallback**. We report **p95 and p99**. |
| Online experiments | **Kohavi et al. [27]:** randomised controlled experiments are the most reliable way to know whether a change causes a difference. **Johari et al. [29]:** if you keep checking a running test and stop when it looks significant, you get many false positives ("peeking"). | A **holdout group**, and the analysis **fixed before the run**. |
| Choosing the action | **Li et al. [32]:** chose news articles with a contextual bandit and checked it offline on logs of random choices. **Chapelle & Li [33]:** Thompson sampling works well in practice. **Horvitz & Thompson [34]:** weight each result by one over the probability of its choice (inverse propensity scoring). **Dudík et al. [36]:** the doubly robust estimate adds a model of the reward. | Every decision **logs the probability of its choice**. Our **learning mode** uses these weights, and the logs can be **replayed** to check other ways of choosing. |
| Simulated users | **RecSim [37]** and **Virtual-Taobao [38]** simulate users to test systems. **Zhao et al. [39]** warn about the "sim-to-real gap": something that works in a simulator may not work in reality. | Our simulator uses the **real API**. We clearly say that results **may not carry over** to real users. |
| Real data and transfer | **REES46 [40]:** a public dataset of real view, cart and purchase events. **Pan & Yang [41]:** transfer learning, reusing a model from one domain in another that has less data. | A **base model on real shoppers**, fine-tuned for each store. |

**The gap in simple words:** each of these topics is well studied on its own. But we did not find a **small, open, complete system** that joins them all: collecting events in the browser, live session state, a calibrated model within a time limit, a policy that can also decide to do nothing and logs what it could have done, and experiments that measure the result. That is what we built. **We did not invent a new algorithm**, and we say so.

**Other papers in the report that are not on this slide:** Moe & Fader [4] (buying across many visits), Van den Poel & Buckinx [5] (clickstream predicts purchase), Hidasi et al. [8] (RNNs on anonymous sessions), Swaminathan & Joachims [35] (the self-normalised estimator), Kafka [20], the Dataflow model [21], NATS [22], Sculley et al. [25] (hidden technical debt in ML), Gutierrez & Gérardy [31] (uplift), and the background references for our tools and metrics. The 26 references on the slides are listed with one line each under [slide 12](#slide-12).

*How to read the table quickly:* the rows follow the order of our system, from the shopper to the decision to the measurement. Read across: **paper → finding → what we did**. The third column is the important one, because it shows that each design choice has a reason.

<a id="slide-4"></a>
##### Slide 4. Work Done After the Mid-Term Evaluation

**Where it is in the PPT:** Slide 4 of 12, "Work Done After the Mid-Term Evaluation". Presented by stud_1, about 1:15. Layout: a table with seven areas (what we did and the result), and "Still open: testing with real shoppers" under it.

###### What the slide says (actual content)

| Area | What we did | Result |
|---|---|---|
| Data and model | New dataset of 3,000 simulated sessions; retrained without class weights; thresholds from a study of 37 sets | ECE 0.083 → 0.035; Youden J 0.303 → 0.399 |
| Experiment | Planned holdout test with 5,000 sessions, and the same run with the fallback rules only | +6.6 points with the model; +1.1 (not significant) without it |
| Retention actions | 14 actions with their own conditions, exit intent, orders and coupons, saved carts, delivery dates, a help chat | Unit, integration and end-to-end tests |
| Many stores | Sites with public keys, allowed origins, settings, product feeds, signed webhooks and the mira.js script | Integration test with a partner site |
| Choosing the action | Fixed rules, a random test and a learning mode, with the probability of every choice logged | Compared on 10,000 simulated shoppers |
| Real data | Base model on 40,000 REES46 sessions, fine-tuning per store, model upload and challenger tests | Helps a store with fewer than about 1,500 sessions |
| Deployment | Docker images; five free cloud services; bugs found in testing fixed, with new tests | Live at mira-stream.vercel.app |

> **Still open:** testing with real shoppers. All store data so far comes from our simulator; real shoppers enter only through the REES46 dataset.

###### What it means

**Where we were at the mid-term:** all modules worked on one laptop. Nothing was deployed, the policy could show only four kinds of message, the model was judged only by ROC-AUC and PR-AUC, and the thresholds (0.40 / 0.65 / 0.80) were set by hand.

**Each row explained**

- **Data and model.** The simulator now logs each shopper's persona and planned outcome. We made a new dataset of 3,000 simulated sessions and retrained the model **without class weights** (explained on slide 7). The **calibration error (ECE) went from 0.083 to 0.035**, so the scores now match reality much better. Instead of choosing thresholds by hand, we tested **37 threshold sets** and picked **0.65 / 0.70 / 0.80**. On the test sessions, Youden's J went **from 0.303 to 0.399** (higher is better).
- **Experiment.** We planned a holdout experiment with 5,000 simulated sessions. With the model, the effect was **+6.6 percentage points**. With only the fallback rules, it was **+1.1 points, which is not significant**.
- **Retention actions.** The four messages became **14 actions**, each with its own condition. The SDK now sends **exit intent**. Orders and coupons go through our API, a cart can be saved as a link, the store shows delivery dates, and it has a simple help chat. All of this is covered by unit, integration and end-to-end tests.
- **Many stores.** Other stores can join as **sites**. Each has a public key, a list of allowed addresses (origins), its own settings and product feed, signed **webhooks**, and the **mira.js** script. An integration test runs a partner site end to end.
- **Choosing the action.** Three selection modes: **fixed rules, a random test and a learning mode**, with the probability of every choice logged. We compared them on the same 10,000 simulated shoppers (slide 8).
- **Real data.** A **base model on 40,000 REES46 sessions**, fine-tuning for each store, model upload and challenger tests. It helps a store with **fewer than about 1,500 sessions** (slide 7).
- **Deployment.** Docker images and **five free cloud services**. Bugs found in testing were fixed, each with a new test. Live at **mira-stream.vercel.app**.

**Also in Table 1.1 of the report, but not on the slide:** bugs, build and security. For example, ONNX Runtime threads used CPU even when idle (slide 9), and requests became very slow while Valkey was down. The broken ONNX Runtime download was replaced with Microsoft's official Python wheel, checked with a hash. `govulncheck` and `npm audit` found no known vulnerabilities.

**"Still open" at the bottom:** testing with real shoppers. All store data so far comes from our simulator; real shoppers enter only through the REES46 dataset. Saying this ourselves, early, is much better than having the panel discover it.

*How slide 4 connects to the rest:* each row is a preview. Rows 1, 2, 5 and 6 are presented in detail by stud_3 (slides 7 and 8); rows 3 and 4 by stud_2 (slides 5 and 6); row 7 by stud_4 (slide 9).

<a id="s1-c"></a>
#### 1.1.C How to explain and present your slides

**Slide 1, what to say (about 30 seconds).**
> Good morning. We are Yash, Anuj, Kunal and Keshav, and our project is MIRA Stream. It is registered as "Dynamic Micro-Session Intent and Cart Abandonment Interceptor". The idea is simple: while someone is shopping on a website, we try to guess whether they are about to leave without buying, and if it makes sense, we show them one small, useful action, such as a delivery date or a free-shipping add-on. At the mid-term we had a working prototype on one laptop. Today we will show the final system, our experiments and the live deployment.


**Slide 2, what to say (about 1 minute 30 seconds).**
> Around 70 percent of online carts are abandoned. But a lot of people use the cart just to save things or to compare prices, so showing a discount to everyone is not a good idea. Most stores only react after the visit, by sending an e-mail, and that works only if the customer is logged in. We wanted to act during the visit. So our problem is: for an anonymous session, after each event, estimate the risk that the visit ends without a purchase, and decide in the same request whether to show something or stay quiet. It has to be fast, so we set targets of 100 milliseconds at p95 for the events API and 20 milliseconds for the model. On the right are our six objectives, from the store and the SDK up to the experiments and the deployment.

*Transition to slide 3:*
> Before building this, we looked at what others had done.

**Slide 3, what to say (about 1 minute 15 seconds).**
> We read papers in eight areas. The first two rows are about shopper behaviour and intent prediction: a full cart alone does not mean much, and simple session-level features work well. The calibration papers told us how to check whether a score of 0.7 really means 70 percent, and Youden's J gave us a way to pick thresholds. Clipper and the tail-at-scale paper are the reason for our 50 millisecond limit and for looking at p95 and p99. Kohavi and Johari are behind our holdout experiment. The bandit papers taught us to log the probability of every choice, so that other ways of choosing can be checked on the same logs. The simulator papers warn that results from simulated users may not hold for real users, and the REES46 data and transfer learning let a store start its model from real shoppers. What we did not find was a small, open system that puts all of this together, so that is what we tried to build.

*Transition to slide 4:*
> At the mid-term we had a prototype. This is what we did after it.

**Slide 4, what to say (about 1 minute 15 seconds).**
> This is what changed since the mid-term. First we fixed the basics: a new dataset of 3,000 simulated sessions, a retrained model with a calibration error of 0.035, and thresholds chosen with a proper study. Then we ran a planned experiment. After that the project grew from a single message into a retention platform: 14 actions with their own conditions, coupons, saved carts and a help chat, and other stores can join with their own key, settings and webhooks. A store can choose its action with fixed rules, a random test or a learning mode. We also trained a base model on 40,000 real shopper sessions from the REES46 dataset. Everything is deployed on free plans. The one thing still open is testing with real shoppers.

**Handover to stud_2.**
> So that is the problem and what we did since the mid-term. [stud_2's name] will now show how the system works.


<a id="s1-d"></a>
#### 1.1.D Viva questions triggered by your slides

##### Questions on slide 1

**Q: The notice says "Car Abandonment". Which is right?**
A: "Cart" is right. "Car" is a typing mistake in the notice.

**Q: What does MIRA stand for?**
A: None of our documents spell it out. Give the one answer your group agreed on ([Appendix C](#apx-c)), and give the same answer every time.

**Q: Why "Stream"?**
A: Because the shopper's actions reach the server as a continuous stream of events, and the system handles them as they arrive, not in a daily batch.

**Q: What does "adaptive intervention" mean?**
A: The action is not fixed. It depends on the risk band, on what the shopper is doing (the condition of each action) and, in the learning mode, on what has worked before.

**Q: Explain your project in one sentence.**
A: While an anonymous shopper is still on the site, MIRA Stream estimates after every important action how likely the visit is to end without a purchase, and decides in the same request whether one small, useful action is worth showing, or nothing.

##### Questions on slide 2

**Q: Is this just binary classification?**
A: At its core, yes. The label is 1 (abandoned) or 0 (converted). But we score the session again and again while it is happening, and on top of the model there is a decision layer (the policy and the choice of action) and a measurement layer (the holdout group and the experiments).

**Q: Why not just send reminder e-mails?**
A: E-mails come after the shopper has left, and they need an address. Most visitors are anonymous. The two can work together: one of our actions, "save cart", lets the shopper keep the cart as a link or get it by e-mail, and the demo store then sends one reminder if the shopper asked for it.

**Q: Why do people abandon carts?**
A: From [2]: they use the cart to save items or to compare, they worry about the total cost, or they hope the price will drop later. That is why we do not treat every full cart the same way, and why our actions cover cost (free shipping, coupon, pay later, a cheaper product), doubt (trust, delivery date) and help (assistance, help chat).

**Q: Why 100 ms and 20 ms exactly?**
A: We chose them at the start as clear targets (report, Table 3.1). 100 ms feels instant to a person, and the model gets only a small part of that budget. We actually reach about 3 to 5 ms and well under 1 ms.

**Q: What does p95 mean?**
A: The 95th percentile: 95 out of 100 requests are faster than this value. It shows the slow tail that the average hides.

**Q: What does "in the same request" mean, and why is it important?**
A: The browser sends a batch of events and gets the decision back in the response to that same request. There is no second round trip, so the action can appear while the shopper is still deciding.

**Q: Why "anonymous" sessions only?**
A: Most visitors of a store are not logged in, and they are exactly the ones a reminder e-mail cannot reach. It also means we need no personal data.

**Q: Is the 70% figure for India?**
A: It is an average over 50 studies collected by the Baymard Institute, not a figure for one country. We use it to show the size of the problem, and the report does not claim a figure for India.

**Q: Which objective was the hardest?**
A: Objective 6, measuring the effect honestly, because it needed a planned experiment and a known ground truth. And objective 3, because the same 25 features had to give identical values in two languages. (Then add your own experience from [Appendix C](#apx-c).)

**Q: Did you meet all six objectives?**
A: Yes, each is delivered and tested, with one honest limit: the effect is measured on simulated shoppers, so a real-user pilot is our first item of future work.

**More questions on the technology behind slide 2**

**Q: What is in scope and what is not?**
A: In scope: anonymous shoppers, our demo store with 40 products in five categories, a simulated payment, 14 actions, simulated traffic plus the REES46 dataset, and other stores joining with a script. Out of scope on purpose: uplift models per shopper, sequence models and running the model in the browser. They are in our future work.

**Q: In your problem statement, what does pₜ mean?**
A: The probability, estimated at time t, that the session will end without a purchase, using only the events seen up to time t. The "only up to t" part is important: the model may not use future events, just as in a live store.

**Q: Why is a full cart weak evidence?**
A: Because many shoppers use the cart to save items, research or compare prices [2]. A full cart does not mean "this person wants to buy and needs help". That is why our model uses 25 features, not just the cart, and why the policy has limits and can show nothing.

**Q: Why p95 and not the average latency?**
A: The average hides the slow requests, and a few slow requests are what make a site feel slow [24]. p95 says that 95 out of 100 requests are faster than this time.

**Q: Why did you fix the targets at the start and never change them?**
A: So that we could not move the goalposts after seeing the results. It is the same idea as fixing an experiment's analysis before running it.

**Q: How do you check each of your requirements and targets (report, Table 3.1)?**
A: Latency with a k6 load test of 50 virtual shoppers; inference from the API's own metrics during that test; event delivery with integration and failure tests that stop Valkey and NATS; feature consistency with a parity test; the attention limits with unit tests of the policy gates; the coupon rules with unit and integration tests; measurability with the holdout group and the policy experiments; and hosting cost with the live deployment on free plans.

**Q: Is the Baymard Institute a reliable source for the 70% figure?**
A: It is a well-known research institute on e-commerce usability that combines the results of 50 studies, and it is the figure most papers and industry reports quote. Because it is a web page, we give the date we accessed it.

**Q: Objective 4 says each store can train its own model from real shopper data. Did you achieve it?**
A: Yes, as a pipeline: a REES46 base model, a fine-tuning script that keeps the better of two models, calibration only if it helps, the store's own thresholds, and upload through the admin API (Sections 4.5 and 5.5). It was used in our local setup. The live demo store still uses the random forest from Section 5.2, and the report says so.

**Q: If a store already sends reminder e-mails, why does it need this?**
A: E-mails come after the shopper has left and need an address, and most visitors are anonymous. The two can work together: our "save cart" action lets the shopper keep the cart as a link or get it by e-mail, and the demo store then sends one reminder if the shopper asked for it.

##### Questions on slide 3

**Q: Which paper is closest to your work, and how are you different?**
A: Sakar et al. [6]. They predict in real time whether a visitor will leave and suggest showing content only to likely leavers. They mainly report how well the model predicts on offline data. We built the whole live system around the model: the SDK, live state, a 50 ms time limit with a fallback, calibration, a policy with limits and 14 actions, a holdout group and planned experiments. They used an MLP and an LSTM. We used tree models on 25 hand-made features.

**Q: So what is your contribution or novelty?**
A: Putting all the parts together in one small, open, working system, and evaluating it honestly, including the cases where the clever option did not win (the learning mode beat the simple rules only after a large random test). We are clear that we did not propose a new prediction algorithm.

**Q: What is a bandit?**
A: Think of a row of slot machines ("one-armed bandits"). You want the machine that pays most, but you only learn about a machine by playing it. Choosing which action to show is the same problem: you only see a purchase or no purchase for the action you actually showed.

**Q: What is an LSTM?**
A: A neural network for sequences that can remember earlier steps. We did not use one. It is in our future work.

**Q: Did you read all 42 references?**
A: Be honest. The main papers are the ones on this slide. Some references are documentation for tools and data we used, like NATS, ONNX Runtime, Valkey and the REES46 dataset.

**Q: Why are the reference numbers on the slide not continuous?**
A: The slides use the same numbers as the report, which numbers references in the order they are first cited. The slide shows only some of them.

**Q: What is calibration, in one line?**
A: A model is calibrated when its scores match reality: of the sessions it scores about 0.7, about 70% really end without a purchase.

**Q: What does "peeking" mean?**
A: Checking a running experiment again and again and stopping as soon as it looks significant. It gives far more false positives than the stated 5% [29]. We fixed the plan and the tests before running the experiment.

**Q: What is the sim-to-real gap?**
A: Something that works in a simulator may not work in reality, because the model can learn details of the simulator that do not exist in the real world [39]. It is why we never present our simulated results as business results.

**Q: Why did you not use a neural network like Sakar et al.?**
A: Our features are tabular, the data is small and mostly simulated, and tree models are fast, easy to export to ONNX and reasonably calibrated. Sequence models are in our future work, to be used only if the gain is worth the extra time. (stud_3 can add the model details.)

**Q: Why do you say you did not invent a new algorithm? Isn't that a weakness?**
A: It is honest. The value of our project is in joining the parts into one working, measured system, and the evaluation shows when each part helps and when it does not. Claiming a new algorithm would not be true.

**More questions on the technology behind slide 3**

**Q: Why is calibration so important in your project?**
A: Because the policy compares the score with fixed thresholds like 0.65 and 0.80. If the model said 0.8 when the real chance was 0.6, the bands would mean nothing. Calibration checks that a score of 0.7 really means about 70%. It is also why we removed class weights after the mid-term (stud_3 explains).

**Q: Why Youden's J, and why at session level?**
A: We do not know the exact cost of disturbing a buyer versus missing a leaver, and when costs are unknown, Youden's J (true positive rate minus false positive rate) is a common choice [18], [19]. We apply it per session because an action is shown to a session, not to a single row of features.

**Q: What exactly is the research gap?**
A: Every part is well studied separately: intent prediction, calibration, low-latency serving, experiments, bandits, simulators. What we did not find was a small, complete and open example that puts them together, from browser events to a calibrated model under a time limit, a policy that can stay quiet and logs its choices, and experiments that measure the result. We built that at student scale. We do not claim a new algorithm.

**Q: Isn't "putting things together" just engineering, not research?**
A: It is mainly a systems and evaluation project, and we say so. The research part is the evaluation: six research questions, a planned experiment with a known ground truth, a threshold study, a data-scarcity study and a comparison of four ways to choose the action. Some results are negative, which is also useful: the learning mode helps only after a large random test, and a model from a very different shop does not transfer on its own.

**Q: Why do you cite papers from 1950 and 1952?**
A: They are the original sources of methods we use: Brier [15] for the Brier score, Youden [19] for the J index, and Horvitz and Thompson [34] for inverse probability weighting. In IEEE style we cite the original source of a method.

**Q: What did you take from Kohavi et al. and Johari et al.?**
A: From Kohavi: randomised controlled experiments are the most reliable way to know if a change causes a difference, which is why we have a holdout group. From Johari: do not keep checking a running test and stop when it looks good, because that gives false positives, which is why we fixed the sample size and the tests before the run.

**Q: What is transfer learning, and where do you use it?**
A: Reusing a model trained in one domain in another domain with less data [41]. We train a base model on real REES46 shoppers and fine-tune it on a store's own sessions. stud_3 explains when it helped.

##### Questions on slide 4

**Q: Your mid-term AUC was higher. Did the model get worse?**
A: No. The mid-term number (0.739) came from an older, much smaller test split of 154 sessions. On the new test sessions the mid-term model reaches only 0.661, and the new model 0.670, with a much better calibration (ECE 0.035 against 0.083). stud_3 explains this on slide 7.

**Q: Why did you not test with real users?**
A: We had no real store and no real traffic within the semester. Collecting real user data also needs consent and care with privacy. That is why we used the public REES46 data for real shoppers, and a pilot with volunteers is the first item in our future work.

**Q: Why turn it into a platform? Isn't that a different project?**
A: With only four messages the policy had little to choose from, and a message that only says something does not help much. A real store needs actions that do something: a coupon that works at the checkout, a cart that can be saved, a real delivery date. And a system like this is only useful if more than one store can use it. The core idea, predict, decide and measure, stayed the same.

**Q: What does "ECE 0.083 → 0.035" mean?**
A: The expected calibration error: on average, how far the scores are from the real rates. It fell from about 8 to about 3.5 percentage points, mainly because we removed the class weights.

**Q: What does "Youden J 0.303 → 0.399" mean?**
A: J = share of leavers reached − share of buyers disturbed. With the new thresholds we reach almost as many leavers but disturb far fewer buyers, so J went up.

**Q: How much of this was done after the mid-term?**
A: Everything on this slide. At the mid-term all modules worked on one laptop, nothing was deployed and there were four message types.

**Q: Which of these was the most work?**
A: Answer from your team's real experience. Many teams would say the 14 actions and the multi-store support (many new parts and tests), or the experiments (planning, running and checking them).

**Q: Is the live site the final version?**
A: Yes. The final version was deployed on 7 December, and the deployed code is the latest commit on our main branch. stud_4 shows it in the demo.

**More questions on the technology behind slide 4**

**Q: Slide 4 says "bugs found in testing fixed". Which bugs?**
A: Two examples are in the report: ONNX Runtime threads that kept spinning and used 2.7 CPU cores (Section 5.7), and very slow requests while Valkey was down because the client tried to connect several times (Section 4.9). Also the broken ONNX Runtime download, replaced by Microsoft's official wheel with a SHA-256 check (Section 4.11).

**Q: Why are there two different ROC-AUC values for the mid-term model (0.739 and 0.661)?**
A: 0.739 was measured at the mid-term on an older, smaller test split of 154 sessions. 0.661 is the same model on the new test sessions. Our new model gets 0.670 on those.

<a id="s1-e"></a>
#### 1.1.E Key terms, numbers and caveats for your slides

**Key terms on your slides, explained**

| Term | What it means | Why it matters in our project | Where it appears |
|---|---|---|---|
| **Cart abandonment** | A shopper puts products in the online cart and leaves without paying. The session ends without a purchase (label 1 for the model). | It is the problem we target. About 70% of carts are abandoned [1], but a full cart alone is weak evidence of intent [2]. | Title (slide 1), slide 2 |
| **Anonymous session** | One visit by a shopper who is not logged in, from opening the site until they buy or leave. We know it only by a random ID and a short-lived token (4 hours). | Most visitors are anonymous, so a reminder e-mail cannot reach them. We must act during the visit, and we need no personal data. | Slide 2 ("only for logged-in customers") |
| **p95** | The 95th percentile: 95 out of 100 requests are faster than this time. p50 is the median, p99 the slowest 1%. | The average hides the few slow requests that make a site feel slow [24], so our targets and results use p95. | Slide 2 (targets), slide 3 ([24]), slide 9 (results) |
| **Latency target** | The time limit we set at the start and never changed: events API below 100 ms at p95, model below 20 ms at p95. | An action helps only while the shopper is still on the page; about 0.1 s feels instant. We reach about 3 to 5 ms and well under 1 ms (slide 9). | Slide 2 |
| **SDK** | Software development kit: our small JavaScript library in the store pages. It records 17 event types and sends them in batches of up to 50, with gzip, retries and an offline queue. **mira.js** is the same code as one file for other stores. | It is how the shopper's behaviour reaches the API without losing events. | Slide 2 (objective 1), slide 4 (mira.js), slide 5 |
| **ONNX** | A standard file format for machine-learning models. ONNX Runtime runs such a file fast from many languages, including Go. | We train in Python but serve in Go; ONNX is the bridge. Inference takes well under a millisecond. | Slide 2 (objective 4), slides 5, 9, 11 |
| **Holdout group** | Randomly chosen sessions for which the system makes and saves its decision but never shows it: 10% normally, 50% in the experiment. | It is the fair comparison group. Without it we could not say whether an action changes anything. | Slide 2 (objective 5), slide 3 ([27]), slide 4, slides 6 and 8 |
| **Calibration** | Whether the scores match reality: of all sessions scored about 0.7, about 70% should really end without a purchase. | The policy uses fixed thresholds (0.65 / 0.70 / 0.80), which only make sense if the scores are calibrated [14]. | Slide 3, slide 4, slide 7 |
| **ECE** | Expected calibration error: the weighted average gap between the predicted rate and the real rate over 10 score bins [16]. Lower is better. | It fell from 0.083 to 0.035 after we removed class weights, so the scores became trustworthy. | Slide 3, slide 4, slide 7 |
| **Youden's J** | J = true positive rate − false positive rate [19]. Here: share of abandoning sessions reached − share of converting sessions reached. | We used it to choose the thresholds from 37 candidate sets. J rose from 0.303 to 0.399. | Slide 3, slide 4, slide 7 |
| **Bandit** | The problem of choosing between options when you learn only about the option you chose, like a row of slot machines ("one-armed bandits"). | Choosing which action to show is a bandit problem: we only see the purchase or no purchase for the action actually shown. | Slide 3 (choosing the action), slide 8 |
| **Thompson sampling** | A bandit method that picks each action with the probability that it is the best one [33]. | Our earlier version used it. On slide 8 it lost to the fixed rules because purchases teach slowly. | Slide 3, slide 8 |
| **Inverse propensity scoring (IPS)** | Weighting each logged result by one over the probability with which its action was chosen [34], so other ways of choosing can be evaluated fairly on the same logs. | It is why every decision logs the probability of its choice. Our learning mode and the offline replay use these 1/p weights. | Slide 3 (Horvitz & Thompson [34]), slide 6 |
| **Sim-to-real gap** | Results from a simulator may not hold in the real world, because a model can learn details of the simulator that do not exist in reality [39]. | All our store data is simulated, so we never present our results as business results. | Slide 3, slide 4 ("Still open"), slides 8 and 11 |
| **Transfer learning** | Reusing a model trained in one setting (a big dataset) in another setting with less data [41]. | We trained a base model on 40,000 REES46 sessions and fine-tuned it for a store. It helps only while a store has fewer than about 1,500 sessions. | Slide 3, slide 4, slide 7 |
| **Persona** | A type of simulated shopper, for example "window shopper" or "cart abandoner". We have five, based on Moe's visit types [3]. | The simulator's traffic comes from them, and the model mostly tells them apart (slide 7). | Slide 3, slide 5, slide 7 |

**The numbers on your slides, and what each one means**

| Number | Slide | What it is | Why it matters | What you can and cannot conclude |
|---|---|---|---|---|
| About 70% [1] | 2 | The average cart abandonment rate over 50 studies (Baymard Institute) | Shows the size of the problem | It is a global average, not a figure for India or for our store |
| 100 ms and 20 ms | 2 | The p95 targets for the events API and for the model | They make "act during the visit" concrete | We met both with a big margin on one machine (slide 9); live network time is extra |
| 6 objectives | 2 | What we set out to build and measure | Each later slide delivers one or more of them | All six are delivered and tested; the effect is measured on simulated shoppers only |
| 8 rows of literature | 3 | Eight research areas, one per part of our system | Each design choice has a source | The slide shows the main papers; the report has 42 references |
| 42 references | 12 (and the report) | The full reference list, in IEEE style | Shows the depth of the survey | Only 26 are on slide 12; some references are documentation for tools and data |
| 3,000 sessions | 4, 7 | The new simulated dataset after the mid-term (2,100 train / 450 validation / 450 test) | The model, thresholds and calibration all come from it | It is simulated, so the model's skill describes our simulator |
| ECE 0.083 → 0.035 | 4, 7 | Calibration error before and after retraining without class weights | Fixed thresholds need calibrated scores | A score of 0.7 now means about 70%; this says nothing about how well the model ranks |
| 37 threshold sets | 4, 7 | The candidate (low / medium / high) threshold sets compared in the study | The thresholds are chosen by data, not by hand | They were chosen on validation sessions; the test set was used only to report J |
| 0.65 / 0.70 / 0.80 | 4, 6, 7 | The chosen low / medium / high thresholds (old: 0.40 / 0.65 / 0.80) | Below 0.65 nothing is shown | A store with its own model brings its own thresholds |
| J 0.303 → 0.399 | 4, 7 | Youden's J on the test sessions, old thresholds vs new | We reach almost as many leavers but disturb far fewer buyers | Higher J is better; it does not measure the effect of the actions |
| +6.6 and +1.1 points | 4, 8 | The measured gain in conversion with the model, and with the fallback rules only | Shows the measurement works (true effect 6.8) and that the gain comes from the model | The effects were programmed into the simulator; +1.1 is not significant (p = 0.73) |
| 14 actions | 4, 6 | The retention actions: 3 high, 5 medium, 6 low | The policy has real choices that do something | Each also needs its condition; showing nothing is always possible |
| 10,000 shoppers | 4, 8 | The simulated shoppers on which all selection modes were compared | Same shoppers for every mode, so the comparison is paired and fair | It is a comparison inside our second simulator |
| 40,000 REES46 sessions | 4, 7 | Sessions built from 2.4 million real events in the public REES46 dataset | The only real shoppers in the project | Base model ROC-AUC 0.692; alone it is close to chance (0.518) on our store |
| About 1,500 sessions | 4, 7 | The store size below which fine-tuning the REES46 base helps | Tells a new store when the base model is worth it | Fine-tuning still helped a little at 1,356 sessions (PR-AUC 0.779 against 0.776) and made no difference at 3,391, so "about 1,500" is a rounded estimate of the point where it stops helping |
| Five free services | 4, 9 | Vercel, Render (Singapore), Neon, Upstash, Synadia Cloud | The whole system costs nothing to run | Free plans sleep after about 15 idle minutes (13.6 s cold start) |

**Caveats and limits you must be able to defend**

- **Built versus measured.** We *built* a complete system (all six objectives). What we *measured* on real data is only the REES46 base model. Every result about the store, the model's skill on it and the effect of the actions comes from our simulator. Say "we built" and "we measured on our simulator", never "we proved that shoppers...".
- **Simulated versus real users.** Real shoppers enter only through the REES46 dataset. A pilot with real users is the first item of future work (slide 11), and slide 4 says so under "Still open".
- **Novelty.** We did not invent a new algorithm (slide 3, "Gap"). The contribution is one small, open, working system that joins all the parts, and an honest evaluation that also reports where the clever option did not win.
- **The change in AUC since the mid-term.** The mid-term ROC-AUC (0.739) came from an older, much smaller test split of 154 sessions. On the new test sessions the mid-term model gets only 0.661 and the new model 0.670, with far better calibration (ECE 0.035 against 0.083). So the model did not get worse; the test got harder and fairer.
- **What the improvements mean.** ECE and J improvements mean better-calibrated scores and better thresholds. The +6.6 points means our measurement finds an effect that we built into the simulator; it is not a promise of 6.6 more purchases in a real store.

**Where the panel may push you:** novelty (slide 3), real users (slide 4), and why the AUC dropped since the mid-term (slide 4). The answers are in the caveats above and in [1.1.D](#s1-d); stud_3 has the model details.

---

<a id="s2"></a>
### 1.2 stud_2: Slides 5 and 6

<a id="s2-a"></a>
#### 1.2.A Your slides

| Slide | Title | Time |
|---|---|---|
| 5 | System Architecture | 1:45 |
| 6 | Intervention Policy and the 14 Actions | 1:45 |
| | **Your block** | **3:30** |

<a id="s2-b"></a>
#### 1.2.B Slide content and detailed explanation

<a id="slide-5"></a>
##### Slide 5. System Architecture

**Where it is in the PPT:** Slide 5 of 12, "System Architecture". Presented by stud_2, about 1:45. Layout: a diagram with four areas on the left two-thirds of the slide, and five points on the right.

###### What the slide says (actual content)

*The diagram* (boxes and arrows, drawn here as text; the labels in quotes are exactly as on the slide):

```
 ┌ Browser (Vercel) ───────────┐          ┌ Go API (Render) ──────────────────────┐
 │ [Store pages + MIRA SDK] ───┼─"events"─►  1. Check site key, token, limits     │
 │                             │          │            ↓                          │   "read / write"
 │   17 event types            │          │  2. Drop duplicates, update state  ◄──┼──────────────► [Valkey (session state)]
 │   batches of up to 50       │          │            ↓                          │
 │   gzip, retries and         │          │  3. Calculate 25 features             │
 │   an offline queue          │          │            ↓                          │
 │   (or mira.js on            │          │  4. Risk: the store's ONNX model      │
 │   another store)            │          │            ↓                          │   "publish"
 │ [Card or dialog (or nothing)]◄"reply"──┼─ 5. Policy: one of 14 actions or wait ┼──────────────► [NATS (messages)]
 └─────────────────────────────┘          └───────────────▲───────────────────────┘                     ↓
                                                          │ "model upload"                          [Worker]
 ┌ Offline, in Python ────────────────────────────────────┴──┐                                          ↓
 │ [Simulator (5 personas)] → [Datasets (ours, REES46)] →     │                                     [PostgreSQL]
 │ [Training (LR, RF, XGBoost)] → [ONNX file]                 │
 └────────────────────────────────────────────────────────────┘
```

*The five points on the right:*

- Only the Go API is on the request path. It uses memory, Valkey and the model, never the database
- PostgreSQL is written in the background through NATS, so a slow database does not slow the shopper
- The 25 features are written once in Go and once in Python, and a test checks that they match
- If the model is slow (50 ms limit) or missing, simple rules (rules-v1) give the score
- Other stores join as sites with their own key, settings, products, webhooks and model

**How the diagram is drawn:** four shaded areas. **Browser (Vercel)** on the far left holds two boxes, "Store pages + MIRA SDK" at the top and "Card or dialog (or nothing)" at the bottom, with the SDK's features written between them in grey. **Go API (Render)** in the middle is a column of five numbered boxes joined by downward arrows. On the right, outside the API, are **Valkey** (joined to box 2 by a two-way "read / write" arrow) and a vertical chain **NATS → Worker → PostgreSQL** (joined to box 5 by a "publish" arrow). Along the bottom, **Offline, in Python** is a row of four boxes joined by arrows, and an upward "model upload" arrow runs from the ONNX file into the API. The only arrows that touch the browser are "events" (in) and "reply" (out), which is the visual way of saying that the shopper only waits for the API.

###### What it means

**Walk through the diagram**

1. **Browser (Vercel), on the left.** The store pages run the **MIRA SDK**. The SDK knows **17 event types**, sends batches of up to 50 events, compresses them with gzip, retries failed requests and keeps an offline queue. Another store uses the same code as **mira.js**. The "events" arrow goes to the API. The "reply" arrow comes back with a **card or a dialog, or nothing**.
2. **Go API (Render), in the middle.** It does five things for each batch:
   1. **Check site key, token, limits:** does the session belong to a known store? Is the session token valid? Is the batch too big? Is this session sending too fast?
   2. **Drop duplicates, update state:** skip event IDs it has already seen, and apply the new events to the session's summary, which lives in **Valkey** ("read / write" arrow).
   3. **Calculate 25 features** from that state.
   4. **Risk: the store's ONNX model**, with a **50 ms limit**.
   5. **Policy: one of 14 actions, or wait.** The answer goes back as the "reply".
3. **On the right: Valkey, NATS, Worker, PostgreSQL.** Valkey holds the live session state. The API **publishes** every event, prediction and decision to **NATS** (a message system). A **worker** reads these messages and writes them to **PostgreSQL**, our permanent database.
4. **Offline, in Python, at the bottom.** The **simulator** (5 personas) creates traffic through the real API. The **datasets** come from our simulated store and from **REES46**. We **train** three kinds of model (logistic regression, random forest, XGBoost) and export them as **ONNX files**. The "model upload" arrow shows that a model is uploaded into the API.

**The five points on the right, explained**

- **"Only the Go API is on the request path."** While the shopper waits for an answer, the API uses only memory, Valkey and the model. It never waits for the database.
- **"PostgreSQL is written in the background through NATS."** So a slow database cannot slow down the shopper.
- **"The 25 features are written once in Go and once in Python, and a test checks that they match."** Training uses Python and the live server uses Go. If the two calculated a feature differently, the model would get different inputs live than in training, and its scores would be wrong. A Go test replays a fixed set of events and must get the same values as the Python code.
- **"If the model is slow (50 ms limit) or missing, simple rules (rules-v1) give the score."** The shopper always gets an answer.
- **"Other stores join as sites with their own key, settings, products, webhooks and model."** One API serves many stores, and each store's data and settings are kept apart.

**The same steps in more detail** (report, Figure 4.2, which has ten steps). The five boxes on the slide are a shorter version:

| Slide box | Report steps |
|---|---|
| 1. Check site key, token, limits | (the site key and the page's address are checked once, when the session is created); (2) check the JWT, rate limit, size and gzip limits, and validate the events; (4) if the session is already closed, reply **409** |
| 2. Drop duplicates, update state | (3) load the state from Valkey, or rebuild it from PostgreSQL; (5) drop event IDs already seen (Valkey `SETNX`); (6) sort the events by time, apply them to the state, and publish them to NATS |
| 3. Calculate 25 features | (7) only if the batch contains a model event |
| 4. Risk: the store's ONNX model | (8) the model assigned to this session, with a 50 ms timeout and the rules-v1 fallback |
| 5. Policy: one of 14 actions or wait | (9) gates, band, action (rules, random or learning), holdout; never for a batch with SESSION_END; (10) save the state, publish a snapshot, send the response |

The **order matters**. The API checks whether the session is closed **before** it marks the event IDs as seen. So if a batch is rejected with 409, the SDK can send the same events again under a new session, and they are not wrongly treated as duplicates.

**The 25 features, in seven groups** (not listed on the slide, but often asked):

| Group | Features |
|---|---|
| Engagement (5) | session_duration_sec, event_count, events_per_minute, page_views, click_count |
| Product interest (3) | products_viewed, unique_products, product_repetition |
| Search (2) | search_count, searches_per_minute |
| Cart (6) | cart_items, cart_value, cart_additions, cart_removals, cart_changes, cart_instability |
| Checkout (3) | checkout_started, checkout_duration_sec, checkout_exits |
| Inactivity, exit and recency (5) | idle_count, exit_intents, time_since_last_activity_sec, time_since_product_view_sec, time_since_cart_change_sec |
| Progress (1) | session_stage: 0 browsing, 1 product viewed, 2 items in cart, 3 checkout |

**How to read the diagram as a story:** left to right is the **live path** (milliseconds); right side is the **background path** (seconds); bottom is the **offline path** (hours or days). One sentence for each, and the panel has the whole system.

<a id="slide-6"></a>
##### Slide 6. Intervention Policy and the 14 Actions

**Where it is in the PPT:** Slide 6 of 12, "Intervention Policy and the 14 Actions". Presented by stud_2, about 1:45. Layout: on the left, "When MIRA acts" (gates, risk bands, exit intent, holdout, demo mode) and, under it, "Choosing one action" with the three selection modes. On the right, the 14 actions by band and a note about their conditions.

###### What the slide says (actual content)

*Left, heading "When MIRA acts":*

- **Gates:** session active, at least 5 events, at most 2 actions per session, at least 60 s apart
- **Risk bands:** 0.65 / 0.70 / 0.80 from the threshold study; below 0.65 nothing is shown
- **Exit intent** raises the band: to medium after a product view, to high with items in the cart
- **Holdout:** 10% of sessions; the decision is saved but never shown
- **Demo mode** for showing the live demo: 0.30 / 0.45 / 0.60, 3 events, no holdout

*Right, heading "14 retention actions":*

| Band | Actions |
|---|---|
| High | Help chat, coupon (single-use 5%), save cart |
| Medium | Assistance, trust message, cheaper alternative, low stock, pay later |
| Low | Free-shipping progress, shipping info, delivery estimate, social proof, recommendation, reminder |

*Note under the table:* Each action also needs its condition, for example a cart below free shipping or a similar product that is at least 20% cheaper, and the shopper must not have seen or dismissed it. Low and medium actions appear as a small card, high ones as a dialog.

*Bottom, heading "Choosing one action":*

- **Fixed rules** (default): the first possible action in the order of the table
- **Random test:** any possible action, or nothing, with equal probability
- **Learning mode:** starts from the rules and switches only when another action is very likely to sell more (Slide 8)

###### What it means

**How the policy decides, step by step**

1. **The gates** (checked in order; the first one that fails stops the decision, and the reason is saved):
   - The session must still be **active** ("session closed").
   - **At least 5 activity events** must have been seen ("not enough evidence"). We want to see some behaviour first, and we should not disturb someone who has just arrived. Activity events are the shopping actions: SESSION_START, PAGE_VIEW, PRODUCT_VIEW, SEARCH, PRODUCT_CLICK, the three cart events, the two checkout events and PURCHASE.
   - **At most 2 actions per session** ("budget used"), and **at least 60 seconds** since the last one ("cooldown"). Every action takes some of the shopper's attention.
   - **Nothing when the page is closing** (a batch that contains SESSION_END). The shopper is already leaving.
2. **The risk band.** The score is compared with three thresholds. They came from our threshold study (slide 7):

   | Band | Score |
   |---|---|
   | (none) | below 0.65: nothing is shown ("low risk") |
   | Low | 0.65 to 0.70 |
   | Medium | 0.70 to 0.80 |
   | High | 0.80 and above |

   - **Exit intent raises the band.** If the batch ends with EXIT_INTENT, the band becomes **medium** if the shopper has viewed a product, and **high** if the cart is not empty, even when the score is lower. The reason saved is "exit intent".
   - **A fallback score is always treated as low.** If the score came from the rules-v1 fallback (see below), the band is lowered to low, because the rules are less reliable than the model ("fallback model, conservative").
   - A store that uploads its own model also brings that model's own thresholds.
3. **The possible actions.** The policy goes through the 14 actions in a fixed order and keeps each one that the store has switched on, whose band is not higher than the session's band, whose **condition** holds right now, and that the shopper has **not already seen or dismissed** in this session. If none is left, nothing is shown ("nothing actionable").
4. **Choosing one action** with the store's selection mode (see below).
5. **Holdout.** 10% of sessions are put in the holdout group when they start. For them the decision is still made and saved, but **never shown**. This gives a fair group to compare with.

**The 17 event types:** SESSION_START, PAGE_VIEW, PRODUCT_VIEW, SEARCH, PRODUCT_CLICK, ADD_TO_CART, REMOVE_FROM_CART, CART_UPDATE, CHECKOUT_START, CHECKOUT_EXIT, PURCHASE, IDLE, EXIT_INTENT, SESSION_END, INTERVENTION_SHOWN, INTERVENTION_CLICKED, INTERVENTION_DISMISSED.

**The 11 model events (they trigger a new score):** PAGE_VIEW, PRODUCT_VIEW, SEARCH, PRODUCT_CLICK, ADD_TO_CART, REMOVE_FROM_CART, CART_UPDATE, CHECKOUT_START, CHECKOUT_EXIT, IDLE and EXIT_INTENT. PURCHASE and SESSION_END never trigger a score, because the result is already known. If a batch has several model events, the session gets **one score for the batch**.

**The fallback, rules-v1** (used if there is no model, the model fails, or it takes longer than 50 ms). Start at 0.20, then add:

| Signal | Added |
|---|---|
| an IDLE event | +0.20 |
| 60 seconds without activity | +0.15 |
| leaving the checkout | +0.20 |
| removing an item from the cart | +0.10 |
| 2 minutes or more in the checkout | +0.10 |
| 2 minutes of browsing without viewing a product | +0.10 |

The result is kept between 0.05 and 0.95. Every saved prediction records the model version, how long it took, and whether the fallback was used.

**The 14 actions** (report, Table 4.2), in the order the rules try them. "Band" is the lowest band in which the action can appear: a high-risk session can also get a medium or low action, but a low-risk session never gets a high one.

| Action | Band | Condition | What the shopper sees |
|---|---|---|---|
| Help chat | High | In the checkout | An offer of the store's help chat |
| Coupon | High | Items in the cart, and a coupon is allowed | A single-use 5% code |
| Save cart | High | Items in the cart | The cart saved as a link or by e-mail |
| Assistance | Medium | In the checkout, or comparing products | Help to finish the order, or to compare |
| Trust | Medium | Items in the cart, and the store has a trust message | The store's returns and payment promise |
| Cheaper alternative | Medium | A similar product that is at least 20% cheaper | That product and the saving |
| Low stock | Medium | A viewed product has 10 or fewer units left | The number of units left |
| Pay later | Medium | Cart above the store's EMI minimum | The store's instalment offer |
| Free-shipping progress | Low | Cart below free shipping (Rs. 999) | The amount missing, and add-ons that would reach it |
| Shipping info | Low | Cart already at free shipping | "Free shipping unlocked" |
| Delivery estimate | Low | Items in the cart | Order-by time and delivery dates |
| Social proof | Low | A product that at least 3 carts got in the last 7 days | How many carts it got in seven days |
| Recommendation | Low | A product was viewed | A link to similar products |
| Reminder | Low | Items in the cart | The items waiting in the cart |

Some details you may be asked about:

- **The conditions use real store facts.** The API looks them up in the store's catalogue and orders: add-ons that would reach free shipping, a similar product at least 20% cheaper, a product with 10 or fewer units left, a product that at least 3 carts got in the last 7 days. Nothing is invented.
- **Coupon:** a single-use code tied to the shopper, by default 5% off up to Rs. 300, valid for 30 minutes. A shopper gets at most one a week, within the store's daily budget, and the cart must reach a minimum value (Rs. 1,499 by default). The coupon is redeemed in the same database transaction as the order.
- **Save cart:** the cart becomes a link that works for 7 days. In the demo store the shopper can also get it by e-mail, plus one reminder if they ask for it.
- **Pay later:** the store's EMI message, shown only when the cart is above its EMI minimum (Rs. 3,000 in the demo store).
- **Help chat:** it answers common questions from the store's settings by matching keywords. It does **not** use a language model. In the demo store MIRA only decides **when** to offer the chat, and the store's own chat opens.
- **For a new store,** the coupon, pay later, help chat and save cart actions start switched off, because the store has to set them up first. In our demo store all 14 are on.
- Every decision is saved with a short **reason**, for example "exit intent", "high risk" or "fallback model, conservative", which is shown on the admin page.
- Low and medium actions appear as a **small card in a corner**. High ones appear as a **dialog in the middle** of the page. The browser reports whether the action was shown, clicked or dismissed.

**Choosing one action** (the store picks the mode on its Settings page)

| Mode (name on the Settings page) | How it picks | Probability that is logged (k = number of options) |
|---|---|---|
| Fixed rules ("Fixed rules"), the default | The first possible action in the order of the table | 1 |
| Random test ("Random test") | Any possible action, or "show nothing", with equal chance. With 3 possible actions, each of the 4 options has a 1 in 4 chance. | 1 / k |
| Learning mode ("Learning from your rules") | Starts with the rules' choice and switches only when another action is very likely to sell more. In 5% of decisions it tries an option at random. | 0.95 + 0.05/k for its main choice (about 0.96 with 4 options); 0.05/k for any other option it tries |

The learning mode is explained on slide 8 by stud_3. Because every decision logs the possible actions, the choice and its probability, we can later estimate on the same logs how another way of choosing would have done.

**Demo mode.** A store can switch on demo mode on its Settings page. It uses lower bands (**0.30 / 0.45 / 0.60**), needs only **3 events**, allows **3 actions** per session, waits only **20 seconds** between them, and has **no holdout**. It exists only so that a visitor of the live demo can see an action in a short visit. All our experiments used the normal settings.

**How to read the slide quickly:** left column = **whether** to act (gates, band, exit intent, holdout); right column = **what** to show (the actions by band, their conditions) and **which one** (the selection modes).

<a id="s2-c"></a>
#### 1.2.C How to explain and present your slides

**Opening (from stud_1's handover).**
> Thank you. Let me follow one batch of events through the system.

**Slide 5, what to say (about 1 minute 45 seconds).**
> Here is the architecture. The SDK in the browser, or the mira.js script on another store, collects 17 kinds of events and sends them in batches to the Go API. The API is the only part on the request path. For each batch it checks the site key, the token and the limits, removes duplicates, updates the session state in Valkey, calculates 25 features, gets a risk score from the store's ONNX model within 50 milliseconds and runs the policy. The reply goes back in the same response. Saving to PostgreSQL happens later: the API publishes messages to NATS and a worker writes them to the database. At the bottom is the offline part in Python: the simulator, our dataset and the REES46 dataset, training, and the ONNX file that is uploaded to the API.


*Transition to slide 6:*
> The last box, the policy, is where the decision is made. Let me open it.

**Slide 6, what to say (about 1 minute 45 seconds).**
> The policy decides in two steps. First four gates: the session must be active, at least five events must have been seen, at most two actions per session, and sixty seconds between them. Then the score is put into a risk band. The thresholds 0.65, 0.70 and 0.80 came from our threshold study. Exit intent, when the mouse leaves the window at the top or the tab is hidden, raises the band. Ten percent of sessions are held out, so we always have a fair group to compare with. For the live demo there is a demo mode with lower thresholds and no holdout, so that a visitor can see an action in a short visit. On the right are the 14 actions. Each one also has a condition; for example the free-shipping action needs a cart below the free-shipping amount. By default the first possible action in a fixed order is shown. A store can also run a random test or a learning mode, which we compare on slide 8.

**Handover to stud_3.**
> So the policy needs a risk score it can trust. [stud_3's name] will show how good that score is, and what our experiments found.


<a id="s2-d"></a>
#### 1.2.D Viva questions triggered by your slides

##### Questions on slide 5

**Q: Why Go for the API?**
A: Go is compiled and fast and uses little memory. Its goroutines (lightweight threads) make it easy to handle many requests at once. That matters on a free server with only 0.15 of a CPU and 512 MB of memory. ONNX Runtime can also be used from Go.

**Q: Why not write directly to PostgreSQL?**
A: A database write took about 6 to 13 ms at p95 in our load tests, and much longer if the database is busy or far away. The shopper would wait for it. With NATS, the API publishes a message in microseconds and moves on.

**Q: Why Valkey for the session state?**
A: It keeps data in memory, so reading and writing take well under a millisecond. Each session's state is a small object under the key `session:{id}`, kept for 30 minutes. Valkey is an open-source data store that works like Redis [42]. In the cloud we use Upstash Redis, which speaks the same protocol.

**Q: Why NATS and not Kafka?**
A: Kafka is very reliable but heavy for a small project [20]. Core NATS is light and simple, and it has a free managed plan (Synadia Cloud). The trade-off: core NATS delivers each message **at most once**, so a message still in memory is lost if the API process stops. NATS JetStream would fix this, and it is in our future work.

**Q: How does a model get into the Go API?**
A: The default model is an ONNX file inside the API's Docker image, loaded once at start-up. A store's own model is uploaded through the admin API: the API loads it once to check it, refuses unknown features and stores it in PostgreSQL. The store then makes it active, or tests it as a **challenger** on a share of new sessions. Going back to the old model is one setting.

**Q: How does another store use MIRA?**
A: We create a site for it, with a public key and its allowed addresses. The store adds **mira.js** with one script tag and its key. The script sends the events and shows the pop-up itself, and it also passes every decision to the page as a `mira:intervention` browser event, so the store can show some actions with its own design. The store can also send its product feed, so that conditions like "a cheaper similar product" work, and receive signed webhooks.

**Q: What if Valkey goes down?**
A: Shopping does not stop. The duplicate check and the rate limits let requests through, because Valkey is only a cache and PostgreSQL holds the real data. Lost session state is rebuilt by replaying the session's events from PostgreSQL. A failure test stops the real Valkey and checks this.

**Q: What if NATS goes down?**
A: The NATS client keeps up to 8 MB of messages while it reconnects. A failure test stops and restarts NATS and checks that the events still reach the database.

**Q: What if PostgreSQL goes down?**
A: Shoppers do not notice, because the request path never uses the database. The worker tries each write up to three times. We did not test a long database outage. Because core NATS does not store messages, a long outage could lose some rows. That is part of the "delivery guarantees" limitation.

**Q: What is ONNX?**
A: Open Neural Network Exchange, a common file format for trained models. We train in Python and export to ONNX, and the Go API runs the file with ONNX Runtime, so the model does not need Python at serving time.

**Q: How do you handle duplicate events?**
A: Twice. In the API, each event ID is checked with Valkey `SETNX` (24-hour expiry), so a repeated event is skipped. In the database, inserts use `ON CONFLICT DO NOTHING`, so a message that arrives twice never creates a second row.

**Q: How do you handle late or out-of-order events?**
A: Each batch is sorted by event time before it is applied, and all time features use the event timestamps, never the server clock. The parity test replays the same events in two different orders and must get the same features.

**Q: What happens when the SDK is offline?**
A: The events stay in the queue (up to 200). Each failed request is tried up to 3 times with growing waits. If all tries fail, the events go back to the front of the queue and are sent later. An end-to-end test checks offline delivery.

**Q: What is training/serving skew, and how did you avoid it?**
A: It happens when the features computed during training differ from those computed live, so the model gets inputs it never learned from [25]. We avoid it with one shared definition (`schemas/features.json`), three strict rules (event time, safe ratios, −1 for "not yet"), and a parity test that must give the same values in Go and Python, even when events arrive in a different order.

**Q: Why does the box say "the store's ONNX model"?**
A: Each store (site) can have its own model and thresholds. The demo store uses the default random forest; another store could upload its own fine-tuned model.

**Q: Why is there a 409 in your steps?**
A: 409 means "the session is already closed". The API checks it before marking the event IDs as seen, so the SDK can open a new session and resend the same events without them being dropped as duplicates. This exact case happened on the live site after a cold start, and no events were lost.

**Q: What does the "model upload" arrow mean?**
A: Models are trained offline in Python and exported as ONNX files. The default one is built into the API image; a store's own model is uploaded through the admin API.

**Q: How long does all of this take for one batch?**
A: About 3 to 5 ms at p95 inside the server in our load tests, against a target of 100 ms. stud_4 shows the numbers on slide 9.

**Q: Where does the simulator send its traffic?**
A: To the same HTTP API that a real browser uses, so every simulated session goes through the same code path: checks, state, features, model and policy.

**More questions on the technology behind slide 5**

**Q: What is "event time" and why does it matter?**
A: Event time is when an action happened in the browser; processing time is when the server handles it. Events can arrive late or out of order, for example after a retry, so features computed with the server clock would be wrong. The Dataflow model [21] argues for event time. So every feature uses event timestamps and each batch is sorted by time.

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

**Q: Why is the database kept off the request path?**
A: A database write took about 6 to 13 ms at p95 in our load tests, and much longer if the database is busy or far away. The shopper would wait for it. With NATS, the API publishes a message in microseconds and moves on, and a worker writes to PostgreSQL in the background.

**Q: What is the difference between an activity event and a model event?**
A: Activity events are the real shopping actions (11 types, including SESSION_START and PURCHASE); the policy waits for 5 of them, and `event_count` counts them. Model events are the 11 types that trigger a new score; they include IDLE and EXIT_INTENT but not PURCHASE or SESSION_END, because after those the outcome is already known.

**Q: Why do features use the time of the latest event and not the server clock?**
A: Because events can arrive late, twice or in a different order (retries, slow networks). With the server clock, the same events could give different features depending on when they arrived. With event time, the result depends only on what the shopper did. This follows the Dataflow model [21].

**Q: Why use −1 for "not yet" instead of 0?**
A: 0 seconds since the last product view would mean "just now", which is the opposite of "never". −1 is a value that cannot happen otherwise, so the model can tell the two cases apart.

**Q: Walk me through the five steps of the Go API on slide 5 (the report's Figure 4.2 shows them as ten steps).**
A: Check the JWT, the rate limit, the size and gzip limits, and validate the events; load the state from Valkey or rebuild it from PostgreSQL; refuse a closed session with 409; drop event IDs already seen with SETNX; sort the events by time, apply them to the state and publish them to NATS; if there is a model event, calculate the features and get the score with a 50 ms timeout and the fallback; run the policy (gates, band, action, holdout), but never for a batch with SESSION_END; save the state, publish a snapshot and send the response.

**Q: Why is the 409 check before the duplicate check?**
A: If we marked the event IDs as seen first and then refused the batch because the session was closed, the SDK could never resend those events: under the new session they would look like duplicates and be dropped. Checking the status first means a refused batch leaves no trace, so the SDK can open a new session and send the same events again.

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

**Q: Why Next.js for the store?**
A: It is a React framework that is easy to deploy on Vercel's free plan, and one app can hold both the store and the admin dashboard.

**Q: Why gzip in the SDK?**
A: A batch of 50 events with metadata can be several kilobytes. Compressing bodies over 1 KB saves data on slow mobile connections. The API limits the size after decompression to 256 KB, so a small compressed body cannot explode into a huge one.

**Q: Where does your part hand over to the model, and what comes back?**
A: After the state is updated, if the batch has a model event, the API calculates the 25 features and calls the model assigned to the session (stud_3, Section 4.5). It gets back a probability, or the fallback score if the model is missing, fails or takes more than 50 ms, together with a flag saying whether the fallback was used. The policy then uses that score.

**Q: A shopper adds an item, then the internet drops for two minutes. What happens?**
A: The SDK's request fails, it retries up to three times with growing waits, then puts the events back at the front of the queue. When the connection returns, it sends them. If the session was closed in the meantime, the API replies 409; the SDK opens a new session and resends the same events, which are not treated as duplicates because the 409 check comes first.

**Q: The same batch arrives twice because of a retry. What happens?**
A: Every event ID in the second copy is already in Valkey, so SETNX fails and all events are skipped. The state and features do not change.

**Q: What stops another website from using a store's site key?**
A: The key is public, but the API accepts a new session only if the page's origin is on that store's list of allowed addresses, and a browser always sends the real origin. Every batch then needs the session's signed token.

**Q: What are the rules of rules-v1?**
A: Start at 0.20; add 0.20 for an IDLE event, 0.15 for 60 seconds without activity, 0.20 for leaving the checkout, 0.10 for removing an item, 0.10 for 2 minutes or more in the checkout, 0.10 for 2 minutes of browsing without viewing a product; keep the result between 0.05 and 0.95.

**Q: Why NATS between the API and the database?**
A: So that the shopper never waits for the database. Publishing takes microseconds; a database write took 10 to 13 ms at p95 locally, and longer when the database is busy. NATS also absorbs bursts: about 15,000 queued messages were written within about 70 seconds.

**Q: What is a NATS queue group?**
A: A set of subscribers sharing one subject, so that each message goes to only one of them. If we ran several workers, each message would still be written once.

##### Questions on slide 6

**Q: Why different actions for different bands?**
A: A low risk gets a light, useful nudge, like the free-shipping progress or a delivery date. A high risk, especially at the checkout, gets stronger help: the help chat, a coupon or saving the cart. The action also has to fit what the shopper is doing. A cart reminder makes no sense with an empty cart.

**Q: Why 2 actions and 60 seconds?**
A: To respect the shopper's attention and not become annoying. These are our design choices, and unit tests of the policy gates check them (report, Table 3.1).

**Q: Why does exit intent override the score?**
A: It is the clearest sign that the shopper is leaving **right now**, and there is no second chance. So we raise the band, but only if there is something to save: a product viewed or a cart. The live model was trained before we added the `exit_intents` feature, so this rule is how exit intent counts today.

**Q: Isn't the coupon just a discount for everyone?**
A: No. It appears only in the high band, only with a cart above the minimum, only once a week per shopper, only within the store's daily budget, and it is single-use and valid for 30 minutes. A store can also switch it off.

**Q: How does the coupon work, and how do you stop abuse?**
A: It is a single-use code tied to the shopper, by default 5% off up to Rs. 300, valid for 30 minutes. It is offered only in the high band, only if the cart reaches the minimum (Rs. 1,499 by default), at most once a week per shopper, and only while the store's daily budget allows it. It is redeemed in the same database transaction as the order, so it cannot be used twice.

**Q: Aren't "low stock" and "social proof" pressure tactics?**
A: They can be if the numbers are fake. Ours come from the store's real stock (10 or fewer units left) and real carts (at least 3 in seven days), and the store can switch them off.

**Q: Can a shopper see the same action twice?**
A: No. An action that was already shown or dismissed in the session is never shown again, and there are at most 2 actions per visit.

**Q: Why is "show nothing" one of the options in the random test and the learning mode?**
A: Because showing nothing is a real choice. Some shoppers buy anyway, and an action can also annoy. With "show nothing" as an option, the logs tell us whether an action does better than no action at all.

**Q: What does the 50 ms timeout look like in code?**
A: (report, Section 4.5) The model runs in its own goroutine and sends its result into a channel. The request waits for either the result or a 50 ms timer, whichever comes first. The channel has room for one value, so a model call that finishes late can still drop its result and exit instead of getting stuck.

**Q: Isn't demo mode cheating?**
A: No. It is a clearly labelled setting for showing the system live, and it is off unless someone switches it on. The model, the experiments and every number in the report use the normal thresholds and the holdout group.

**Q: Why these 14 actions?**
A: They answer the common reasons for leaving [2]. **Cost:** free-shipping progress, shipping info, coupon, pay later, a cheaper alternative. **Doubt:** the trust message, the delivery estimate, social proof. **Needing help:** assistance and the help chat. **Saving for later:** save cart and the reminder. **Still browsing:** the recommendation and low stock. Each action has a band and a condition, so it appears only when it fits.

**Q: Are the orders and the payment real?**
A: The order is real in our database: one transaction checks the stock, adds the shipping fee (Rs. 79 below Rs. 999), redeems the coupon and lowers the stock. The payment step is simulated, so no real money is involved.

**Q: Does the help chat use AI?**
A: No. It answers common questions from the store's settings by matching keywords, without a language model. MIRA only decides **when** to offer it.

**Q: What is a webhook, and why is it signed?**
A: A webhook is a message our API sends to the store's own server when something happens, for example "a cart was saved" or "a session with a cart was abandoned". It is signed with **HMAC-SHA256** using a secret that only we and the store know, so the store can check that it really came from us and was not changed on the way.

**Q: What if the store's server is down when a webhook is sent?**
A: Webhooks first go into an **outbox** table in PostgreSQL, and a background sender delivers them. A failed delivery is tried five times over about two and a half hours.

**Q: How does another store join?**
A: We create a **site** for it, with a public key and its allowed addresses. The store adds mira.js with one script tag and the key, and sets its actions, links, coupon and pay-later rules, trust message and selection mode on the Settings page. It can send its product feed (so that conditions like "a cheaper similar product" work), subscribe to webhooks, and upload its own model. An integration test and an end-to-end test run a partner store like this.

**Q: What does the "Learning mode" line mean? How does it decide?**
A: It starts from the rules' choice and switches only when another action is very likely to sell more, and it tries something random in 5% of decisions. The details and the results are on slide 8; stud_3 will explain.

**Q: Why is a fallback score treated as low?**
A: The fallback rules are much less reliable than the model (in the experiment they reached only 20% of planned leavers), so when we are unsure we allow only light actions.

**Q: What does "the decision is saved but never shown" mean for the holdout?**
A: For a holdout session the policy still runs and the chosen action is saved with its reason, but it is not sent to the browser. So the holdout group has exactly comparable decisions, and the only difference between the groups is whether the shopper saw the action.

**Q: If a session scores 0.82 but the shopper is only browsing with an empty cart, what can they get?**
A: The band is high, so actions from all bands are allowed, but each needs its condition. Help chat, coupon and save cart need a checkout or a cart, so they are out. Assistance (if comparing), cheaper alternative or low stock (if they hold), and the recommendation are possible. With fixed rules, the first possible one in the table is shown.

**Q: Why 5 events? Why not 3?**
A: We wanted to see some real behaviour before acting and not disturb someone who has just arrived. 5 is our design choice, tested by unit tests. Demo mode uses 3 only to make the live demo short.

**More questions on the technology behind slide 6**

**Q: List the three risk bands and what happens below them.**
A: Low from 0.65, medium from 0.70, high from 0.80. Below 0.65 nothing is shown.

**Q: How many actions are there, and how many in each band?**
A: 14: three high (help chat, coupon, save cart), five medium (assistance, trust, cheaper alternative, low stock, pay later) and six low (free-shipping progress, shipping info, delivery estimate, social proof, recommendation, reminder).

**Q: Why does the policy have gates before looking at the risk?**
A: To protect the shopper's attention and to avoid acting on too little evidence. Even a high score should not produce a third pop-up, a pop-up within a minute of the last one, or a pop-up in the first seconds of a visit. These limits are also requirements in Table 3.1, tested by unit tests.

**Q: What is the holdout group, and why is it assigned at the start of the session?**
A: 10% of sessions for which the decision is made and saved but never shown. It is assigned once, when the session starts, so the whole visit is either treated or not; a session cannot switch groups halfway, which would mix the comparison.

**Q: How do the conditions of the actions get their facts?**
A: From the store's own catalogue and orders, through the API: add-ons that would reach free shipping, a similar product at least 20% cheaper, a product with 10 or fewer units left, a product that at least 3 carts got in the last 7 days. For another store, from its product feed.

**Q: Explain the order transaction.**
A: One database transaction checks the stock, adds the Rs. 79 shipping fee below Rs. 999, redeems the coupon and lowers the stock. Either everything is saved or nothing is, so an order can never be saved without stock, and a coupon can never be redeemed twice.

**Q: Where do the thresholds in your policy come from?**
A: From the threshold study in Section 5.3 (stud_3), which tested 37 sets and picked the one with the highest Youden's J per session.

**Q: What happens after the policy picks an action?**
A: The answer goes back in the same response, unless the session is in the holdout group. The decision, with the possible actions, the choice, its probability and the reason, is published to NATS and saved to PostgreSQL by the worker (stud_4, Section 4.9). The SDK later reports shown, clicked or dismissed.

**Q: A shopper has viewed a few products but has an empty cart, and moves the mouse to close the tab. What can they see?**
A: Exit intent raises the band to medium (a product was viewed), but not to high, because the cart is empty. So only medium or low actions whose condition holds are possible, for example a cheaper alternative, low stock, assistance if they were comparing, or a recommendation. No coupon or saved cart: those need items in the cart and the high band. (All the gates must still pass: at least 5 activity events, fewer than 2 actions so far, 60 seconds since the last one.)

<a id="s2-e"></a>
#### 1.2.E Key terms, numbers and caveats for your slides

**Key terms on your slides, explained**

| Term | What it means, in one line | Where it appears |
|---|---|---|
| Request path | Everything that happens while the shopper's browser waits for the reply: only the Go API, memory, Valkey and the model | Slide 5, first point |
| SDK / mira.js | Our JavaScript library that records events and sends them; mira.js is the one-file version for other stores | Slide 5, browser box |
| Batch | Up to 50 events sent in one request, every 5 seconds or as soon as 10 are waiting | Slide 5 |
| gzip | Standard compression; the SDK compresses request bodies over 1 KB | Slide 5 |
| Offline queue | Events wait in the browser (up to 200) when the network is down and are sent later, so none are lost | Slide 5 |
| JWT session token | A signed token (HS256) that identifies an anonymous session for 4 hours | Slide 5, step 1 |
| Site key and origin | A store's public key, and the list of web addresses allowed to use it | Slide 5, step 1 and last point |
| Rate limit | A cap on requests per minute (per session: 120 event requests; per IP: 20 new sessions) | Slide 5, step 1 |
| SETNX | Valkey's "set if not exists"; used to detect an event ID seen before (kept 24 hours) | Slide 5, step 2 |
| 409 | The HTTP reply "conflict", sent when a batch arrives for a session that is already closed | Slide 5, step 1 |
| Valkey | An open-source, Redis-compatible in-memory store that holds the live session state (`session:{id}`, 30-minute expiry) | Slide 5 |
| NATS / at most once / worker | A light message system; core NATS delivers each message at most once (it can be lost, never duplicated); the worker writes the messages to PostgreSQL | Slide 5, right side |
| ONNX, 50 ms timeout, rules-v1 fallback | The model file format; the time the API waits for it; the simple scoring rules used if the model is slow or missing | Slide 5, step 4 and fourth point |
| Feature parity | The test that Go and Python compute the same 25 feature values from the same events | Slide 5, third point |
| Gate | A check before any decision: active session, at least 5 events, at most 2 actions, 60 s apart | Slide 6 |
| Risk band | The band a score falls in: below 0.65 nothing, low 0.65 to 0.70, medium 0.70 to 0.80, high 0.80 and above | Slide 6 |
| Exit intent | The mouse leaves the window at the top, or the tab is hidden; it raises the band | Slide 6 |
| Holdout | Sessions (10%) whose decision is saved but never shown, for a fair comparison | Slide 6 |
| Demo mode | A store setting for live demos: 0.30 / 0.45 / 0.60, 3 events, 3 actions, 20 s, no holdout | Slide 6 |
| Propensity | The probability with which a decision chose its action (1 for rules, 1/k for the random test) | Slide 6, "Choosing one action" |
| Card and dialog | A small card in a corner (low and medium actions) or a dialog in the middle of the page (high actions) | Slide 6, note |
| Webhook and HMAC | A signed message sent to a store's own server when something happens; the HMAC-SHA256 signature proves it came from us | Slide 5, last point (and slide 4) |

**The numbers on your slides, and what each one means**

| Number | Slide | What it is | What you can and cannot conclude |
|---|---|---|---|
| 17 event types | 5 | Every kind of event the SDK records; 11 of them trigger a new score | PURCHASE and SESSION_END never trigger a score, because the outcome is known |
| Batches of up to 50 | 5 | The largest batch the API accepts | Fewer, bigger requests; each batch gets one decision |
| 25 features in 7 groups | 5 | The numbers that describe a session (engagement 5, product interest 3, search 2, cart 6, checkout 3, inactivity and recency 5, progress 1) | The live random forest was trained before `exit_intents` was added, so it uses 24 |
| 50 ms | 5 | How long the API waits for the model before using rules-v1 | In the load tests the fallback never ran; inference took under 1 ms (slide 9) |
| 5 events, 2 actions, 60 s | 6 | The gates | They limit how often a shopper is disturbed; demo mode relaxes them |
| 0.65 / 0.70 / 0.80 | 6 | The band thresholds from the threshold study (slide 7) | Below 0.65 nothing is shown unless there is an exit intent |
| 10% holdout | 6 | Share of sessions that never see an action | The experiment on slide 8 used 50% |
| 14 actions (3 high, 5 medium, 6 low) | 6 | The retention actions | A session in a band can also get actions of the bands below it |
| Demo mode 0.30 / 0.45 / 0.60, 3 events, 3 actions, 20 s | 6 | The settings that let a visitor see an action in a short visit | Every reported result used the normal settings |
| Coupon 5% up to Rs. 300, minimum Rs. 1,499 | 6 | The single-use coupon, valid 30 minutes, one per shopper per week, within a daily budget | It is a real code in our database, not a picture |
| Free shipping from Rs. 999 | 6, 10 | The demo store's free-shipping amount | The demo card says "₹400 away" for a ₹599 cart |
| At least 20% cheaper | 6 | The condition for the cheaper-alternative action | The product must really exist in the catalogue |

**Accuracy points (do not say the wrong thing)**

- The database is **not** written during the request. PostgreSQL is written later, through NATS and the worker.
- The policy does not always show something. Below 0.65, with no exit intent, or when a gate fails, the answer is "nothing", and that is a valid decision.
- The learning mode's mechanism and results belong to slide 8 (stud_3). On slide 6, say only what each mode does.

**Where the panel may push you:** the reliability questions (what if Valkey, NATS or PostgreSQL fails), whether the actions are manipulative, and demo mode. The answers are in [1.2.D](#s2-d) and in the [common viva questions](#cc-9).

---

<a id="s3"></a>
### 1.3 stud_3: Slides 7 and 8

<a id="s3-a"></a>
#### 1.3.A Your slides

| Slide | Title | Time |
|---|---|---|
| 7 | Model Results and Real Shopper Data | 1:30 |
| 8 | Experiments: Does It Help, and Which Action? | 1:45 |
| | **Your block** | **3:15** |

<a id="s3-b"></a>
#### 1.3.B Slide content and detailed explanation

<a id="slide-7"></a>
##### Slide 7. Model Results and Real Shopper Data

**Where it is in the PPT:** Slide 7 of 12, "Model Results and Real Shopper Data". Presented by stud_3, about 1:30. Layout: on the left, a bar chart of ROC-AUC and PR-AUC for the three models on our simulated store (test set, 450 sessions), with a note under it. On the right, three points about the simulated store and three points about real shoppers (REES46).

###### What the slide says (actual content)

*Left: bar chart titled "Simulated store, test set: 450 sessions"*

| Model | ROC-AUC (maroon bar) | PR-AUC (ochre bar) |
|---|---|---|
| Logistic regression | 0.625 | 0.692 |
| Random forest | 0.670 | 0.725 |
| XGBoost | 0.665 | 0.722 |

*Note under the chart:* The axis starts at 0.5, the ROC-AUC of a random guess. A random guess would get a PR-AUC of 0.598 here [13].

*Right, heading "Simulated store (3,000 sessions)":*

- Random forest picked for the best validation PR-AUC (0.743); XGBoost was almost the same
- Calibration error (ECE) 0.035, was 0.083 [16]; thresholds 0.65 / 0.70 / 0.80 picked from 37 sets with Youden's J [19]
- Inside one persona the ROC-AUC is only 0.50 to 0.60, so the model mostly tells shopper types apart

*Right, heading "Real shoppers: REES46 (40,000 sessions)":*

- Base XGBoost model: ROC-AUC 0.692, PR-AUC 0.881, ECE 0.004 [40]
- Alone it is close to chance on our demo store (ROC-AUC 0.518), because the shops are very different
- Fine-tuning [41] helps only while a store has fewer than about 1,500 sessions (271 sessions: PR-AUC 0.741 against 0.732)

**How to read the chart:** a grouped bar chart, one pair of bars per model, maroon for ROC-AUC and ochre for PR-AUC, with the value printed on top of each bar. The vertical axis runs from 0.50 to 0.80 in steps of 0.05. Because it starts at 0.5 (not 0), the height of a bar shows the gain over a random guess, and the differences between models look bigger than they are: random forest and XGBoost differ by only 0.005 ROC-AUC and 0.003 PR-AUC. Every PR-AUC bar is higher than its ROC-AUC bar because PR-AUC has a higher random baseline here (0.598, the share of abandoned rows), not because the model is better at it.

###### What it means

**The data of our simulated store**

- 3,000 simulated sessions (random seed 2026) gave **60,652 rows**. One row is written after every model event, with the features calculated **from the events seen so far** and the label of the whole session. So the model learns to recognise, from a partial visit, the sessions that are heading towards abandonment.
- **61.1%** of the rows belong to abandoned sessions.
- The split is **by session**, 70/15/15: 2,100 training sessions (42,107 rows), 450 validation sessions (9,315 rows) and 450 test sessions (9,230 rows). All rows of one session go into the same set (`GroupShuffleSplit`). Rows from the same session are very similar, so if they were in both training and test, the test score would look better than it really is.
- **No label leakage:** PURCHASE and SESSION_END never create a row, and the session status is never a feature, so the answer cannot sneak into the inputs.
- These models were trained **before** we added the `exit_intents` feature, so they use the other **24 features**. The API gives every model only the features named in its own metadata, so old and new models both work.

**The three models**

- **Logistic regression:** a simple straight-line model, our baseline, with standard scaling.
- **Random forest:** 200 decision trees, maximum depth 10, at least 5 samples per leaf. Each tree learns from a random sample of the data and a random subset of features, and the forest averages the trees [9].
- **XGBoost:** 300 trees of depth 5, learning rate 0.05, row and column sampling of 0.9. The trees are built one after another, each one fixing the mistakes of the earlier ones [10].
- We used these fixed, standard settings. We did **not** run a hyperparameter search.

**The results in the chart (test set)**

| Model | ROC-AUC | PR-AUC |
|---|---|---|
| Logistic regression | 0.625 | 0.692 |
| **Random forest (selected)** | **0.670** | **0.725** |
| XGBoost | 0.665 | 0.722 |

- **ROC-AUC in simple words:** take one abandoned session and one converted session at random. ROC-AUC is the chance that the model gives the abandoned one the higher score. 0.5 is a coin toss and 1.0 is perfect. Ours is 0.670.
- **PR-AUC in simple words:** how precise the model stays as it tries to catch more and more of the abandoned sessions. A random guess scores the share of positives, which is **0.598** here (59.8% of the test rows are abandoned). Ours is 0.725. We chose the model by PR-AUC because it is more informative when one class is bigger [13].
- **Why random forest?** It had the best **validation** PR-AUC: 0.743, against 0.742 for XGBoost and 0.714 for logistic regression. XGBoost was almost the same. Random forests are also known to give reasonably calibrated scores [14].
- **At a threshold of 0.5** the model flags most rows. It catches 5,047 of 5,515 abandoned test rows (recall 0.915), but it also flags 2,844 of 3,715 converted rows (precision 0.640, F1 0.753). That is why the policy uses higher thresholds.
- **Most important features:** `searches_per_minute` (0.148), `search_count` (0.129), `session_duration_sec` (0.100), `events_per_minute` (0.081).
- **ONNX gives the same answer as Python:** the largest difference between the two is 2.7 × 10⁻⁷. The export stops with an error if the difference reaches 10⁻⁴ on 2,000 rows.

**Why the chart's axis starts at 0.5.** 0.5 is the ROC-AUC of a random guess, so a bar's height above the axis shows the gain over guessing. The note on the slide also gives the PR-AUC of a random guess (0.598), so nobody reads the bars as "almost perfect". Say this yourself; it shows you are not hiding anything.

**Calibration (do the scores mean what they say?)**

Our policy uses fixed thresholds like 0.65 and 0.80. That only works if a score of 0.7 really means about a 70% chance of abandonment. This is called **calibration**.

- **ECE (expected calibration error):** split the scores into 10 equal bins, compare the average score with the real abandonment rate in each bin, and take the weighted average gap. **0.035 now, 0.083 at the mid-term** [16]. So the scores are, on average, about 3.5 percentage points away from reality.
- **Brier score:** the average of (score − real outcome)². Lower is better. **0.217**, against **0.241** if you always guess the average rate [15].
- **Reliability curve** (report, Figure 5.1a): most rows have scores between 0.4 and 0.9, and there the curve stays close to the diagonal.
- **Why it improved:** at the mid-term we trained with **balanced class weights**. In our data abandonment is already the bigger class (61% of rows), and the weighting pushed every score about 0.1 below the real rate. So we removed the weights.
- Because the scores were already close to reality, we did **not** add an extra calibration step like Platt scaling or isotonic regression.

**Thresholds (0.65 / 0.70 / 0.80)**

- We replayed the validation sessions through the policy gates for **37 threshold sets**. The low threshold went from 0.40 to 0.75 and the medium one from 0.65 to 0.85, in steps of 0.05. That is 8 × 5 = 40 pairs, minus the 3 where the low threshold would be above the medium one, which leaves 37.
- For each set we measured the share of **abandoning** sessions that would get at least one action and the share of **converting** sessions that would get one. We picked the set with the highest **Youden's J** = (share of abandoning sessions reached) − (share of converting sessions reached) [19] (report, Figure 5.1b).

| Thresholds | Abandoning reached (validation) | Converting reached (validation) | Youden J (test) | Actions per session (test) |
|---|---|---|---|---|
| 0.40 / 0.65 / 0.80 (old) | 96.5% | 63.0% | 0.303 | 1.41 |
| **0.65 / 0.70 / 0.80 (new)** | **92.3%** | **50.3%** | **0.399** | **1.15** |

In simple words, the new thresholds still reach about 92% of the leavers but disturb far fewer buyers: 12.7 points fewer converting sessions, for only 4.2 points fewer abandoning ones. They are now the defaults in the API.

**The honest point: results per persona**

Inside one persona, the ROC-AUC is only **0.50 to 0.60**, which is close to a coin toss. So the model's skill comes mostly from **recognising the type of shopper** (for example, window shoppers search a lot and rarely buy), not from spotting hesitation inside one type. This is because of how our simulator works: inside a persona, whether the shopper buys is decided at random, with the persona's purchase probability.

**The five personas** (behind the data; report, Table 5.1): window shopper (30% of shoppers, buys 3%), focused buyer (20%, 85%), comparer (20%, 45%), cart abandoner (15%, 15%), checkout hesitator (15%, 30%). We chose these numbers ourselves, inspired by the visit types in Moe [3].

**Real shoppers: REES46 (the right side of the slide)**

- **What REES46 is:** a public dataset of view, cart and purchase events from a large online store that sells many kinds of products [40]. We streamed the start of its October 2019 file without keeping a copy. Its **2.4 million events** gave **40,000 sessions** (every session with a cart, plus 10% of the browsing sessions with at least three views) and **679,206 feature rows**. A session ends at a gap of one hour, and we calculate the same 25 features. REES46 records **no searches and no checkout steps**, so those features carry no information there.
- **The base model:** XGBoost, which stopped early at 137 trees. Test **ROC-AUC 0.692, PR-AUC 0.881, ECE 0.004**. The PR-AUC looks high only because 80% of these rows are abandoned, so a random guess already gets about 0.80.
- **On our demo store** (19,380 simulated sessions) the base model **alone** is close to chance: ROC-AUC **0.518**, PR-AUC 0.626. The shops behave very differently: real shoppers pause much more (3.4 idle periods per session against 1.0), and REES46 has no searches or checkout steps.
- **Trained on the store's own sessions only:** 0.709 and 0.791 (ECE 0.008). **The fine-tuned base model:** 0.707 and 0.789, the same. So the pipeline picked the store-only model, without Platt scaling, with its own thresholds of 0.75, 0.85 and 0.85. In our local setup it was uploaded through the admin API and served the demo store. **The live deployment still uses the random forest** from the table above.
- **When does pretraining help?** We trained with only part of the store's data (report, Table 5.4, test PR-AUC):

| Store training sessions | Store data only | REES46 base, fine-tuned |
|---|---|---|
| 271 (2%) | 0.732 | **0.741** |
| 678 (5%) | 0.763 | **0.771** |
| 1,356 (10%) | 0.776 | **0.779** |
| 3,391 (25%) | 0.785 | 0.785 |
| 6,783 (50%) | 0.789 | 0.787 |
| 13,566 (100%) | 0.791 | 0.789 |

  So pretraining on real shoppers helps while the store has **fewer than about 1,500 sessions**, and makes no difference after that. The gain is small because REES46 is a very different shop. (The slide quotes the first row: 0.741 against 0.732 with 271 sessions.)
- **Was it only the pauses?** We made the simulator take its pauses from the **244,897 pauses** between product views in REES46 (median 31 s). The idle periods per session rose from 1.0 to 4.0 (REES46: 3.4) on the same 8,000 shoppers, but the base model's ROC-AUC rose only from 0.521 to 0.534. So the shops differ mainly in **what** the shoppers do, not in **how long** they wait.

**How a store gets its own model** (report, Section 4.5): the script `sites/finetune.py` trains two models on the store's sessions, one from scratch and one that **continues boosting from the base model** [41], and keeps the one with the better validation PR-AUC. Platt scaling [17] is kept only if it lowers the validation Brier score, and the store gets its own thresholds from a study like ours. The script uploads the model through the admin API.

<a id="slide-8"></a>
##### Slide 8. Experiments: Does It Help, and Which Action?

**Where it is in the PPT:** Slide 8 of 12, "Experiments: Does It Help, and Which Action?". Presented by stud_3, about 1:45. Layout: on the left, the holdout experiment (a bar chart and three points). On the right, the policy experiments (a bar chart of six ways of choosing the action, and three points). At the bottom, a caveat in italics.

###### What the slide says (actual content)

*Left, heading "Holdout experiment (5,000 sessions)"; bar chart titled "Conversion of sessions with a decision":*

| Group | Conversion |
|---|---|
| Treated (1,643 sessions), maroon bar | 23.7% |
| Holdout (1,527 sessions), grey bar | 17.2% |

- **+6.6 points** (95% CI 3.8 to 9.4, p < 0.001); the true effect in the simulator was 6.8
- With the fallback rules only: +1.1 points, not significant
- Plan and tests fixed before the run [29], [30]

*Right, heading "Choosing the action (10,000 shoppers)"; horizontal bar chart titled "Purchases added per 100 treated sessions"* (bars listed from top to bottom, as on the slide):

| Selection mode | Purchases added per 100 treated sessions |
|---|---|
| Random test | 2.06 |
| Thompson sampling, after a random test | 2.68 |
| Thompson sampling, from zero | 2.43 |
| Fixed rules | 3.35 |
| Learning mode, from zero | 3.22 |
| Learning mode, after random tests | 3.70 |

- Fixed rules beat a random test and Thompson sampling [33]
- Learning from the rules beat them by 0.27 (p = 0.002), but only after random tests of 54,207 decisions
- Those tests cost about 590 purchases, so only a large store can afford to learn

*Bottom, in italics:* We programmed these effects into the simulator, so they show that our method works, not how real shoppers would react.

**How to read the two charts:** the left chart has a vertical axis from 0% to 30%; the treated bar (maroon) is clearly taller than the holdout bar (grey), and the gap between them is the effect. The right chart is horizontal, with an axis from 0 to 4 purchases per 100 treated sessions; all six bars are ochre, and the longest is "Learning mode, after random tests" (3.70), just above "Fixed rules" (3.35). Do not subtract the two bars to get the learning gain: the 0.27 on the slide is the paired difference measured on the same shoppers (explained below), not 3.70 − 3.35.

###### What it means

###### Left side: the holdout experiment (report, Section 5.4)

**Why an experiment?** A good model is not enough. We need to know whether **showing actions changes what shoppers do**. The fair way is a randomised controlled experiment [27]: split the sessions at random into a group that sees actions (**treated**) and a group that does not (**holdout**), and compare.

**When:** on 3 December, **before the 14 actions existed**, with the four message types of the first policy and the first version of the simulator. It tests the model, the thresholds and our way of measuring.

**The plan, fixed before the run.** We wrote it down **before** running the experiment, so we could not change the analysis after seeing the data. Changing the analysis after seeing the data, or stopping as soon as a result looks significant, is called "peeking" and it gives false positives [29].

- The API ran with the new model and thresholds and a **50% holdout**, for **5,000 simulated sessions** (random seed 4040).
- **Main metric:** the conversion rate of sessions that got **at least one decision**, treated against holdout.
- **Tests:** a two-sided **two-proportion z-test** and **Fisher's exact test** at α = 0.05 [30].
- **Sample size:** we expected an effect of about 4.5 points. About 1,400 sessions with a decision in each group give roughly **80% power**, which means an 80% chance of detecting an effect of that size if it is there.

**Why measure only "sessions with a decision"?** Sessions that never reach a decision (for example, they leave after 3 events) are treated in exactly the same way in both groups, so they only add noise. Because holdout sessions also get a decision, just never shown, we can compare like with like.

**The result**

| Group | Sessions with a decision | Converted | Conversion |
|---|---|---|---|
| Treated | 1,643 | 390 | 23.7% |
| Holdout | 1,527 | 262 | 17.2% |

- **Difference: +6.6 percentage points** (95% CI 3.8 to 9.4 points; z = 4.58; p = 4.7 × 10⁻⁶). Fisher's exact test gives the same p-value. (The slide says "p < 0.001", which is the same result written shortly.)
- **p-value in simple words:** if the actions had no effect at all, a difference this large would happen by luck only about 5 times in a million. So the result is **significant**.
- **Confidence interval in simple words:** the true difference is very likely between 3.8 and 9.4 points. The whole range is above zero.
- **Does the measurement work? Yes.** The simulator's own log tells us the true effect: 111 treated sessions (6.8% of 1,643) were turned into purchases by a click, and none in the holdout group. We measured 6.6 and the truth was 6.8. This is the main point of the experiment.
- **All finished sessions:** the difference shrinks to 2.1 points (p = 0.12), which is **not significant**, because about a third of the sessions never get a decision and they dilute the effect.

**Model against fallback rules** (the same experiment without a model file, so every score came from rules-v1; report, Table 5.3)

| Measure | Model | Fallback rules |
|---|---|---|
| Sessions with an intervention decision | 63.4% | 18.5% |
| Planned abandoners / buyers reached | 78.1% / 33.1% | 20.0% / 15.6% |
| Interventions per session | 0.90 | 0.29 |
| Treated sessions turned into purchases | 111 | 26 |
| Lift for sessions with a decision | **+6.6 points (p < 0.001)** | **+1.1 points (p = 0.73)** |

With a threshold of 0.65, the rules fire only when several signals add up, for example being idle **and** leaving the checkout. They reached 97.5% of the checkout hesitators but **none** of the cart abandoners or window shoppers. The model reached many more of the shoppers who could be helped. That is where the gain comes from.

###### Right side: which action? The policy experiments (report, Section 5.6)

**Why:** with 14 actions, the best action depends on the shopper. So we built a **second version of the simulator** in which every persona has its own click probability for each action and its own chance of buying after a click (report, Table 5.1). For example, a cart abandoner clicks a coupon with probability 0.60 and then buys with 0.40, while a checkout hesitator responds best to the help chat (0.60 / 0.35). Actions can also hurt: a focused buyer who ignores a high-band dialog leaves instead of buying in 5% of cases. 70% of the leaving shoppers show exit intent first. We chose all these values ourselves.

**The setup:** every selection mode ran on the **same 10,000 simulated shoppers** (seed 2027), with the random forest, a 10% holdout and the simulator's original fixed pauses. The simulator knows the planned outcome of each shopper, so we can count **exactly** how many purchases the actions added or lost. Since every run met the same shoppers, two runs can be compared shopper by shopper with a **bootstrap**.

| Selection mode | Purchases added per 100 treated sessions (95% CI) | Purchases per 100 decisions |
|---|---|---|
| Random test | +2.06 (1.76 to 2.36) | 1.89 |
| Thompson sampling, started from a random test | +2.68 (2.33 to 3.02) | 2.33 |
| Thompson sampling from zero | +2.43 (2.11 to 2.76) | 2.12 |
| **Fixed rules** | **+3.35 (2.97 to 3.73)** | **3.02** |
| Learning from the rules, from zero | +3.22 (2.84 to 3.59) | 2.96 |
| **Learning from the rules, after random tests of 54,207 decisions** | **+3.70 (3.31 to 4.09)** | **3.32** |

What this means:

- **Fixed rules beat Thompson sampling** by 0.70 (started from a random test) and 0.91 (from zero) purchases per 100 sessions (p < 0.001). Thompson sampling did learn, but too slowly, because the effect of an action is a few points on purchase rates of 20 to 40%. So we **replaced** it with the learning mode, which starts from the rules.
- **Learning from zero** never switched in 10,000 sessions and stayed 0.10 behind the rules. That is the cost of its 5% tries.
- **After five random tests on other shoppers (54,207 decisions)**, the learning mode beat the fixed rules on the same shoppers by **0.27 purchases per 100 sessions (95% CI 0.10 to 0.44, p = 0.002)**. It switched in 5.6% of the decisions, for example to the delivery date instead of shipping information for hesitating shoppers at the checkout, and its two wrong switches out of ten cost only 0.01 per 100 decisions.
- **Checking on the logs works, roughly.** Replaying the random logs had predicted 3.39 purchases per 100 decisions, close to the 3.32 measured. On a smaller run, inverse propensity scoring, its self-normalised form and the doubly robust estimator put the rules at 21.1%, 21.5% and 21.3%, against 23.3% measured. So the replay is useful but a little low.
- **The random tests were expensive.** They were worth 1.9 purchases per 100 decisions against 3.0 for the rules, so they cost about **590 purchases**. A gain of 0.3 per 100 decisions pays that back only after about **200,000 decisions**. Even the best action for each situation would be worth about 4.5 per 100 decisions, and the ideal action for each persona 4.9. **So a large store can afford to learn, while a small store should keep the rules.**

**How the learning mode works, in simple words** (report, Section 4.7)

1. Every decision belongs to a **situation**: the shopper's stage (browsing, cart or checkout) and behaviour (going straight ahead, comparing or hesitating).
2. In each situation, the learning mode compares every other possible action with the **rules' choice**, using every logged decision in that situation in which both actions were possible.
3. Each decision is **weighted by 1/p**, where p is the logged probability of its action [34]. An action that was rarely chosen counts more each time it was chosen, so the comparison stays fair.
4. Each purchase is counted **against what was expected**: the purchase rate of shoppers with a risk score in the same tenth and the same trigger event. So shoppers who would have bought anyway add less noise.
5. Until there is evidence, both actions count as **equal, worth ten decisions each**.
6. It **switches** only when an action is at least **1 − 0.05/m** likely to sell more, where m is the number of actions compared. For five actions that is 99%.
7. In **5%** of decisions it tries an option at random, so it keeps learning. (Its main choice is therefore logged with probability 0.95 + 0.05/k, and any other option it tries with 0.05/k, where k is the number of options.)

**The caveat (always say it):** we programmed these effects into the simulator. A shopper who planned to leave and clicks then buys with a probability that **we chose**. So the experiments show that our **method of measuring works** and how the selection modes compare **on our simulator**. They do **not** show how real shoppers would react.

A simple way to explain this: **it is like testing a thermometer in water whose temperature you already know.** We knew the true effect (6.8 points) and checked that our experiment measures it correctly (6.6 points). It says nothing yet about real customers.

**How to read the right-hand chart:** each bar is one selection mode on the same 10,000 shoppers; longer is better. From top to bottom the bars on the slide are: random test (2.06), Thompson after a random test (2.68), Thompson from zero (2.43), fixed rules (3.35), learning from zero (3.22) and learning after random tests (3.70), so the best result is the bottom bar. When you explain it, start with the fixed-rules bar, then the two learning bars that beat it or nearly match it.

<a id="s3-c"></a>
#### 1.3.C How to explain and present your slides

**Opening (from stud_2's handover).**
> Thanks. First, the model results.

**Slide 7, what to say (about 1 minute 30 seconds).**
> These are the model results. On our simulated store the random forest and XGBoost are almost the same, and both beat logistic regression. We picked the random forest because it had the best PR-AUC on the validation set. A random guess would get 0.5 ROC-AUC and about 0.6 PR-AUC here, so the gain is real but moderate. The calibration error is now 0.035, so a score of 0.7 means about 70 percent, which our fixed thresholds need. One honest point: inside a single persona the model is close to chance. We also used real shoppers. From the public REES46 dataset we built 40,000 sessions and trained a base model, which reached a ROC-AUC of 0.69. On our demo store it was close to chance on its own, because real shoppers behave very differently from our simulated ones. Fine-tuning it on the store's own sessions helped only while the store had fewer than about 1,500 sessions.

*Transition to slide 8:*
> A calibrated score is only useful if acting on it helps. So we tested that.

**Slide 8, what to say (about 1 minute 45 seconds).**
> Now the two experiments. On the left is the holdout experiment. We planned it and fixed the analysis before running it: 5,000 simulated sessions, half of them held out. Sessions that got a decision converted 23.7 percent of the time when treated, against 17.2 percent in the holdout, a gain of 6.6 points. The simulator's own log says the true effect was 6.8 points, so our measurement works. With the rules alone the gain was only 1.1 points and not significant, so most of it comes from the model. On the right we compared ways of choosing the action on the same 10,000 simulated shoppers. A random test and Thompson sampling learned too slowly, and the fixed rules beat them. Our learning mode starts from the rules and switches only when another action is very likely to sell more. It beat the rules by 0.27 purchases per 100 sessions, but only after random tests of about 54,000 decisions, which cost about 590 purchases. So a small store should keep the rules. And again: we programmed these effects into the simulator.

**Handover to stud_4.**
> That is the evidence from our experiments. [stud_4's name] will show how the system performs for real, and then the live demo.


<a id="s3-d"></a>
#### 1.3.D Viva questions triggered by your slides

##### Questions on slide 7

**Q: Why is the AUC lower than at the mid-term (0.739 ROC-AUC)?**
A: The mid-term number came from an older, much smaller test split of only 154 sessions. On the **new** test sessions, the mid-term model reaches only 0.661 (report, Section 5.2), and its ECE is 0.083. Our new model gets 0.670 with an ECE of 0.035. So on the same data the new model is better. The drop comes from harder data, not from a worse model, and the old number was too optimistic.

**Q: 0.67 seems low. Is the model useful?**
A: It is a moderate improvement over chance, and we say so clearly. But for our policy, calibration matters more than a high AUC, and the calibration is good. Also, inside a persona the outcome is random by design, which puts a ceiling on how well any model can do on our data.

**Q: Why not deep learning?**
A: Our features are tabular, the data is small and mostly simulated, and tree models are fast (tens of microseconds per prediction), easy to export to ONNX and reasonably calibrated. Sequence models (GRU, LSTM) are in our future work, to be used only if the gain is worth the extra time.

**Q: Why are the search features the most important?**
A: Window shoppers search a lot and almost never buy (3% in the simulator), so searching is a strong sign of that persona. This also confirms that the model mostly recognises the persona.

**Q: What about class imbalance?**
A: In our store the classes are 61% and 39%, which is only mildly imbalanced. We pick the model by PR-AUC and we do not use class weights, because they spoiled the calibration.

**Q: Is 0.5 the threshold you use?**
A: No. 0.5 is only used to report precision, recall and F1. The policy uses 0.65 / 0.70 / 0.80.

**Q: Why did the REES46 model fail on your store? Isn't transfer learning a failure here?**
A: The two shops are very different: different products, much longer pauses, and no searches or checkout steps in REES46, while our model relies a lot on searches. So the base model alone does not transfer. As a **starting point** it still helps a store with little data, and the pipeline automatically keeps whichever model is better, so it costs nothing when it does not help.

**Q: Which model runs on the live site?**
A: The random forest trained on our simulated store (24 features). The store-only XGBoost model was used in our local setup and in the final Docker load test.

**Q: Why one row per model event instead of one row per session?**
A: In a live store we must predict **during** the session, from a partial history. So we train on snapshots: after each model event we take the features from the events so far and give them the label of the whole session.

**Q: How did you choose the hyperparameters?**
A: We used fixed, standard settings (report, Section 4.5) and compared three types of model. We did not do a hyperparameter search. The REES46 base model used early stopping, which stopped at 137 trees. A search is a fair point for improvement, but on our store's data the random forest and XGBoost were already almost tied.

**Q: You have 25 features, but the live model uses 24. Why?**
A: The `exit_intents` feature was added after the random forest was trained. Each model file lists the features it was trained on, and the API gives every model only those features. So old and new models both work, and exit intent still counts through the policy, which raises the band.

**Q: How do you retrain or update the model?**
A: Offline: build the dataset, train, and export to ONNX. The default model is built into the API image. A store's own model is uploaded through the admin API, checked by loading it once, and stored in PostgreSQL. The store can make it active, or test it as a **challenger** on a share of new sessions, and going back is one setting. Every prediction records which model version made it.

**Q: What is a challenger model?**
A: A new model that is tested on a share of the new sessions (for example 10%) while the active model serves the rest. Each session keeps one model for the whole visit. If the challenger does better, the store makes it active.

**Q: Why does the REES46 PR-AUC (0.881) look better than your store's (0.725)?**
A: PR-AUC depends on the share of positives. 80% of the REES46 rows are abandoned, so a random guess already gets about 0.80; on our store a random guess gets 0.598. Compare each model with its own baseline, not with each other.

**Q: Why does the axis start at 0.5? Isn't that making the bars look bigger?**
A: 0.5 is the ROC-AUC of a random guess, so the bars show the gain over guessing. The slide says so in the note, and also gives the random PR-AUC (0.598), so the chart is not misleading.

**Q: What is ECE, exactly?**
A: Split the scores into 10 equal bins, compare the average score with the real abandonment rate in each bin, and take the weighted average gap. Ours is 0.035, so the scores are on average about 3.5 points from reality.

**Q: What does the per-persona result mean for a real store?**
A: With real shoppers, behaviour inside a type would probably carry more signal than in our simulator, where the outcome inside a persona is random. But we cannot prove that without real data, which is why a real-user pilot is our first future-work item.

**Q: Where do the five personas come from?**
A: We designed them ourselves, inspired by the visit types in Moe [3]: window shopper, focused buyer, comparer, cart abandoner and checkout hesitator. The numbers are our assumptions, not fitted to real data.

**Q: Why simulated data? Why not a public dataset?**
A: We had no access to a real store. We did use a public dataset, REES46, for real shoppers, and trained a base model on it. But a public dataset contains no interventions, so it cannot test a policy or an experiment, and REES46 also has no searches or checkout steps. Other public datasets, such as the one used by Sakar et al., are mostly summaries per session, not raw event streams that we could replay through our live API. A simulator that uses the real API tests the whole system.

**Q: How does the simulator work?**
A: It creates shoppers from five personas (report, Table 5.1). Before a session starts, it decides whether the shopper plans to buy, using the persona's purchase probability. The shopper then browses in the persona's style through the real HTTP API. In the first version, a shopper clicks a shown message with the persona's click probability, and a planned leaver who clicks then buys with probability 0.15. In the second version, each persona reacts differently to each action, an ignored dialog can cost a purchase, and most leavers show exit intent first.

**Q: How did you choose the persona numbers?**
A: We chose them ourselves as reasonable assumptions, inspired by the visit types in Moe [3]. They are **not** fitted to real data, and we say so in the report. In one experiment we took the pauses from REES46 to make them more realistic (report, Section 5.5).

**More questions on the technology behind slide 7**

**Q: Why does every snapshot carry the label of the whole session? Isn't that noisy?**
A: Yes, it adds some noise, because early in a session the outcome is far from decided. But in a live store we must predict from a partial history, so we train on exactly that: after each model event we take the features so far and the final label. The model then learns which partial histories tend to end in abandonment. The rows of one session are kept together in one split, so this does not leak between training and test (stud_3 explains the split).

**Q: Why do you need both ROC-AUC and PR-AUC?**
A: ROC-AUC tells how well the model ranks an abandoned session above a converted one. PR-AUC tells how precise the model stays while it catches more abandoned sessions, and it is more informative when the classes are unequal [13]. We pick the model by PR-AUC and report ROC-AUC because it is the standard number readers expect.

**Q: Which three models did you compare, and which did you choose?**
A: Logistic regression, a random forest and XGBoost. We chose the random forest because it had the best validation PR-AUC (0.743), with XGBoost almost the same (0.742).

**Q: What is your test ROC-AUC and PR-AUC?**
A: 0.670 and 0.725 for the random forest on 450 test sessions (9,230 rows). A random guess would get 0.5 and 0.598.

**Q: How many sessions and rows are in your dataset?**
A: 3,000 simulated sessions (seed 2026), 60,652 rows, 61.1% from abandoned sessions; split 2,100 / 450 / 450 sessions.

**Q: What are your five personas?**
A: Window shopper (30%, buys 3%), focused buyer (20%, 85%), comparer (20%, 45%), cart abandoner (15%, 15%) and checkout hesitator (15%, 30%).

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

**Q: What is transfer learning here, and what does "continued boosting" mean?**
A: Transfer learning reuses a model trained on one domain (REES46 shoppers) for another with less data (a new store) [41]. With XGBoost, continued boosting keeps the base model's trees and adds new trees trained on the store's data, so the store's model starts from what the base model learned.

**Q: How exactly is the 50 ms limit implemented?**
A: The model runs in its own goroutine and sends its result into a channel. The request waits for either the result or a 50 ms timer, whichever comes first. The channel has room for one value, so a late model call can still drop its result and exit instead of getting stuck.

**Q: How do you check that the ONNX model gives the same answers as Python?**
A: The export compares the ONNX and Python probabilities on 2,000 rows and stops with an error if any difference reaches 10⁻⁴. The real largest difference was 2.7 × 10⁻⁷.

**Q: How did you get 37 threshold sets?**
A: The low threshold from 0.40 to 0.75 (8 values) and the medium from 0.65 to 0.85 (5 values) in steps of 0.05 make 40 pairs; 3 pairs have the low threshold above the medium one, which makes no sense, so 37 remain.

**Q: How did you build REES46 sessions?**
A: We streamed the start of the October 2019 file without keeping a copy, grouped each user's events and started a new session after a gap of one hour. We kept every session with a cart and 10% of the browsing sessions with at least three views, which gave 40,000 sessions and 679,206 rows with the same 25 features.

**Q: Why choose by PR-AUC and not ROC-AUC or accuracy?**
A: PR-AUC is more informative when one class is bigger [13], and it focuses on how well we find abandoned sessions. Accuracy at one threshold would hide the trade-off, and our policy does not use 0.5 anyway.

**Q: Why random forest and not XGBoost, if they are almost the same?**
A: We fixed the rule "best validation PR-AUC" before looking at the test set, and the random forest won by 0.001. Random forests are also known to give reasonably calibrated scores [14]. XGBoost is used for the REES46 base model because it supports continued boosting.

**Q: How do the thresholds from your study reach the live system?**
A: They became the API's default thresholds, which the policy (stud_2, Section 4.6) uses for the bands. They are also environment variables on the server, so they can be changed without changing code.

**Q: What does the model receive from the API, and what does it return?**
A: It receives the features named in its metadata (24 for the live random forest), computed in Go from the session state. It returns the probability that the session ends without a purchase, or the fallback score with a flag.

**Q: Which numbers in your results come from real shoppers?**
A: Only the REES46 results in Section 5.5: 40,000 sessions, the base model's ROC-AUC 0.692, PR-AUC 0.881, ECE 0.004, and the 244,897 pauses. Everything about our store comes from the simulator. The latency numbers are real measurements of our system.

**Q: Which model is described where?**
A: The random forest that runs live: Sections 4.5 and 5.2 (24 features). The REES46 base model and the store-only model: Section 5.5. The store-only XGBoost was used in our local setup and in the final Docker load test (Section 5.7).

**Q: Your thresholds were chosen on validation data. Did you look at the test set?**
A: Only to report the final numbers (Youden J 0.303 → 0.399, actions per session 1.41 → 1.15). The choice itself used the validation sessions.

**Q: The precision is about 0.64 for all three models (report, Table 5.2). Why is the ranking on slide 7 different?**
A: Precision, recall and F1 are at one threshold (0.5), where every model flags most rows. ROC-AUC and PR-AUC look at all thresholds, and there the tree models are clearly better than logistic regression.

**Q: Why does slide 7 say "about 1,500 sessions" when the report's Table 5.4 shows 1,356 and 3,391?**
A: Pretraining still helps at 1,356 sessions (0.779 against 0.776) and makes no difference at 3,391 (0.785 both). So the point where it stops helping lies a little above 1,356; "about 1,500" is a rounded way to say it.

##### Questions on slide 8

**Q: Isn't this circular? You measure an effect that you put in yourselves.**
A: Yes, and that is on purpose. The goal was to check that the system and the analysis can find a known effect correctly. Like a thermometer test, you need a known value to check against. A real effect needs real shoppers.

**Q: 23.7 − 17.2 = 6.5, so why do you say 6.6?**
A: The percentages on the slide are rounded. The exact values are 390 / 1,643 = 23.74% and 262 / 1,527 = 17.16%, and the difference is 6.58, which rounds to 6.6.

**Q: How big is that in relative terms?**
A: 6.6 / 17.2 is about 38% more conversions than the holdout, but only in the simulator.

**Q: You planned for a 4.5-point effect but the true effect was 6.8. Why?**
A: The 4.5 was our estimate **before** the run, used only to choose the sample size. The 6.8 is the real count from the simulator log **after** the run. A larger true effect only makes it easier to detect.

**Q: Why not just use the 10% holdout from normal running?**
A: We tried. In the 3,000-session training run, treated sessions converted at 25.6% and holdout at 21.8%, but the holdout had only 179 sessions with a decision, so p = 0.26 and the result was not significant. So we ran a separate experiment with a 50% holdout.

**Q: Why 10% normally but 50% in the experiment?**
A: A 50/50 split gives the most statistical power for a given number of sessions. In normal running, 10% is enough to keep measuring while most shoppers still get help.

**Q: Why are the groups not exactly equal (1,643 against 1,527)?**
A: Each session is assigned at random with a 50% chance, so the sizes differ a little by chance. Also, only sessions with a decision are counted.

**Q: What is Fisher's exact test?**
A: An exact test for 2 × 2 tables (group × converted or not). It does not rely on the normal approximation that the z-test uses. Both gave the same answer, which makes the result more trustworthy.

**Q: The holdout experiment used the old four messages. Is it still valid?**
A: It tested the model, the thresholds and our measurement, and those did not change. The 14 actions were then compared in the policy experiments on the right, with the second version of the simulator.

**Q: Isn't a bandit supposed to beat fixed rules? Why did Thompson sampling lose?**
A: Only with enough data. Purchases are rare and noisy, and the actions differ by only a few points, so Thompson sampling needs many decisions before it knows which action is better, and meanwhile it shows weaker actions. The rules are a sensible choice from the first day. That is why our learning mode **starts** from the rules.

**Q: 0.27 per 100 sessions is tiny. Was it worth it?**
A: It is small but significant (p = 0.002). Whether it is worth it depends on the store's size: it pays back the random tests only after about 200,000 decisions. That is exactly our conclusion: only a large store can afford to learn.

**Q: How do you know the random tests cost 590 purchases?**
A: The simulator knows the planned outcome of each shopper, so it can count the purchases each decision added. Over the 54,207 test decisions, the random test added about 1.1 fewer purchases per 100 decisions than the rules would have, which is about 590.

**Q: What is a bootstrap?**
A: We draw the shoppers again and again at random, with replacement, and recompute the difference each time. The spread of these results gives the confidence interval.

**Q: What would this mean in money?**
A: We cannot say. The effects are simulated.

**Q: What is a multi-armed bandit?**
A: Imagine a row of slot machines that pay out at different, unknown rates. Every time you play one, you learn a little about it, but you lose the chance to play a better one. You must balance **exploring** (trying machines to learn) and **exploiting** (playing the one that looks best). Choosing which action to show is the same problem, because you only see the result of the action you actually showed.

**Q: What is Thompson sampling, and why did you replace it?**
A: For each action it keeps a belief about its success rate. Each time, it draws a random guess from every belief and picks the action with the highest guess, so actions that look good are chosen more, but uncertain ones still get tried [33]. In our tests it learned too slowly: the actions differ by only a few points on purchase rates of 20 to 40%, so it kept showing weaker actions for a long time, and the fixed rules beat it (report, Table 5.5). So we built a learning mode that **starts** from the rules.

**Q: How does your learning mode decide to switch?**
A: In each situation it compares every other possible action with the rules' choice. Each decision is weighted by 1/p, and each purchase is counted against the purchase rate expected for a similar shopper. Until there is evidence, both actions count as equal, worth ten decisions each. It switches only when an action is at least 1 − 0.05/m likely to sell more, where m is the number of actions compared (99% for five). So it is careful: a false switch is unlikely.

**Q: Why weight by 1/p?**
A: Because different actions were chosen with different probabilities. If an action was chosen with probability 0.25, each of its results stands for four decisions. Without this weighting, the actions that the mode already likes would look better just because they were shown more often. This is inverse propensity scoring [34].

**Q: What are IPS, SNIPS and doubly robust?**
A: Three ways to estimate from the logs how another policy would have done, without running it. **IPS** (inverse propensity scoring) weights each logged result by 1/p [34]. **SNIPS** (self-normalised IPS) divides by the sum of the weights, which makes it more stable [35]. **Doubly robust** adds a model of the reward and uses the weights only to correct that model's errors [36]. On our logs all three put the rules at 21.1% to 21.5%, against 23.3% measured, so they were useful but a little low.

**Q: Why 5% tries?**
A: So the mode keeps learning after it has picked a favourite. The cost is small: from zero, the learning mode stayed only 0.10 purchases per 100 sessions behind the rules.

**Q: Why not a more advanced bandit?**
A: With a rare, noisy reward like a purchase, any learner needs tens of thousands of decisions. A simple comparison per situation is easy to check, and the store can read it on the Learning page. Learning from faster signals, like clicks, is our future work.

**Q: What does the Learning page show?**
A: For every situation, the action the rules pick, how each other action did against it and against the holdout group, and the chance that it sells more. The store can also restart learning from now.

**Q: Why are the bars on the right not in order of size?**
A: The chart groups the modes by family: the two learning-mode runs, the fixed rules, the two Thompson sampling runs and the random test. The numbers are next to each bar.

**Q: Why "per 100 treated sessions" and "per 100 decisions"? What is the difference?**
A: A treated session can get more than one decision during the visit. "Per 100 treated sessions" is what a store sees overall; "per 100 decisions" is the value of a single choice, which is what the learning mode tries to improve.

**Q: The slide says learning "beat them by 0.27". But 3.70 − 3.35 = 0.35. Why?**
A: The 0.27 is the paired comparison on the same shoppers, computed shopper by shopper with the bootstrap, with its own 95% CI (0.10 to 0.44) and p-value (0.002). The two bars are separate runs, each with its own interval. We quote the paired number because it is the fair comparison.

**Q: Why should a small store keep the rules?**
A: Because learning needs a large random test first, and that test costs purchases (about 590 for 54,207 decisions). A small store would never get that back. The rules are already a sensible default.

**More questions on the technology behind slide 8**

**Q: Why are research questions RQ3 and RQ5 about the simulator if it is not real?**
A: Because they test the method, not the business effect. RQ3 checks whether our experiment can find a known effect correctly. RQ5 compares ways of choosing an action when the best action depends on the shopper. Both are useful before a real pilot, and we say that real effects need real shoppers.

**Q: What was the result of the holdout experiment?**
A: +6.6 percentage points for sessions with a decision (23.7% treated against 17.2% holdout, 95% CI 3.8 to 9.4, p = 4.7 × 10⁻⁶), against a true effect of 6.8 points in the simulator.

**Q: Why measure only sessions with a decision in the experiment?**
A: Sessions that never get a decision (for example they leave after 3 events) are treated exactly the same in both groups, so they add only noise. Because holdout sessions also get a decision, just never shown, the two groups are compared like with like.

**Q: What does a p-value of 4.7 × 10⁻⁶ mean?**
A: If the actions had no effect at all, a difference this large would happen by luck only about 5 times in a million. So the result is significant.

**Q: What does the 95% confidence interval of 3.8 to 9.4 mean?**
A: The true difference is very likely between 3.8 and 9.4 points. The whole range is above zero, so the effect is clearly positive.

**Q: What is power, and why 80%?**
A: Power is the chance of detecting a real effect of a given size. 80% is the usual target. With about 1,400 sessions with a decision per group, we had about 80% power for a 4.5-point effect.

**Q: Why count purchases "against what was expected"?**
A: Some shoppers buy anyway. If we just counted purchases, an action that happened to be shown to easy buyers would look good. Subtracting the expected purchase rate for a shopper with a similar risk score and the same trigger event removes much of that noise, so fewer decisions are needed to see a real difference.

**Q: Why "1 − 0.05/m"?**
A: The more actions you compare, the more likely one of them looks better by luck. Dividing 0.05 by the number of comparisons (a Bonferroni-style correction) keeps the overall chance of a false switch at about 5%. For five actions the bar is 99%.

**Q: How did you compute the confidence intervals of the policy experiments (report, Table 5.5)?**
A: With a bootstrap: we draw the 10,000 shoppers again and again at random, with replacement, recompute the result each time, and take the middle 95% of those results. Because every mode met the same shoppers, we can also bootstrap the **difference** between two modes shopper by shopper, which gives tighter intervals.

**Q: Why a z-test and Fisher's test, both?**
A: The z-test uses a normal approximation; Fisher's exact test is exact for a 2 × 2 table (group × converted or not). Both gave the same answer, which makes the result more trustworthy.

**Q: Where do your experiments get their data?**
A: From the decision logs: every decision is saved with the possible actions, the choice, its probability and the outcome, through NATS into PostgreSQL (stud_4, Section 4.9). The simulator also logs each shopper's persona and planned outcome.

**Q: The policy experiments say "with the old fixed pauses". What does that mean?**
A: The pause experiment in Section 5.5 made the simulator take its pauses from REES46. The policy experiments in Section 5.6 ran with the simulator's original, fixed pauses, so that their results are comparable with the earlier runs.

**Q: The learning mode beat the rules by 0.27, but the chart on slide 8 shows 3.70 and 3.35, a difference of 0.35. Which is right?**
A: Both numbers are in the report, and they measure slightly different things. 3.70 and 3.35 are separate runs, each with its own confidence interval. The 0.27 (95% CI 0.10 to 0.44, p = 0.002) is the paired comparison on the same shoppers, computed shopper by shopper with the bootstrap, which is the number we use for the claim.

<a id="s3-e"></a>
#### 1.3.E Key terms, numbers and caveats for your slides

**Key terms on your slides, explained**

| Term | What it means, in one line | Where it appears |
|---|---|---|
| Snapshot rows | One training row per model event, describing the session up to that moment; every row carries the label of the whole session | Slide 7 (behind the 3,000 sessions) |
| GroupShuffleSplit | A random split that keeps all rows of one session in the same set, so no session is in both training and test | Slide 7 |
| Label leakage | Information about the answer sneaking into the inputs; we avoid it (no rows from PURCHASE or SESSION_END, status never a feature) | Slide 7 |
| Logistic regression / random forest / XGBoost | A simple linear baseline / many averaged decision trees / boosted trees, each fixing the earlier trees' mistakes | Slide 7, chart |
| ROC-AUC | The chance that a random abandoned session scores higher than a random converted one; 0.5 is a random guess | Slide 7, chart |
| PR-AUC and the random baseline | Area under the precision-recall curve; a random guess scores the share of positives (0.598 here) [13] | Slide 7, chart and note |
| Precision, recall, F1 | Of the flagged sessions, how many really abandon / of the abandoning ones, how many are flagged / a balance of the two | Behind slide 7 (at 0.5: 0.640, 0.915, 0.753) |
| Calibration, ECE, Brier score, reliability curve | Do scores match real rates / the average gap over 10 bins / the mean squared error of the probabilities / a plot of predicted against real rate | Slide 7 |
| Class weights | A training option that gives the smaller class more weight; removing it fixed our calibration | Slides 4 and 7 |
| Youden's J | Share of abandoning sessions reached − share of converting sessions reached; used to pick the thresholds | Slide 7 |
| Persona | A type of simulated shopper; inside one persona the model is close to chance | Slide 7 |
| REES46, base model, fine-tuning, continued boosting, challenger | Real shopper data / the model trained on it / training it further on a store's sessions by adding more XGBoost trees / a new model tested on a share of new sessions | Slide 7, right side (and slide 4) |
| Holdout, z-test, Fisher's exact test | The control group / a test that two percentages differ / an exact test for a 2 × 2 table | Slide 8, left |
| p-value, confidence interval, power, peeking | Chance of a difference this large by luck alone / the range that very likely holds the true effect / the chance to detect a real effect / checking a running test and stopping early | Slide 8, left |
| Bandit, Thompson sampling | Choosing between actions while learning only from the one shown / picking each action with the probability that it is best | Slide 8, right |
| Propensity, 1/p weights, IPS, SNIPS, doubly robust | The logged probability of a choice / weighting results by one over it / the estimators that use these weights to check other policies on the same logs | Slide 8 (and slides 3, 6) |
| Bootstrap | Resampling the shoppers with replacement many times to get a confidence interval | Slide 8 (the 0.27 and its CI) |

**The numbers on your slides, and what each one means**

| Number | Slide | What it is | What you can and cannot conclude |
|---|---|---|---|
| 3,000 sessions (60,652 rows, 61.1% abandoned) | 7 | The simulated dataset, split 2,100 / 450 / 450 sessions | Results describe our simulator |
| 0.625 / 0.670 / 0.665 ROC-AUC; 0.692 / 0.725 / 0.722 PR-AUC | 7 | Test results of LR, RF and XGBoost on 450 sessions | RF and XGBoost are almost equal; all are moderately better than chance |
| 0.743 | 7 | Validation PR-AUC of the random forest (XGBoost 0.742) | Why RF was chosen; the difference is tiny |
| 0.5 and 0.598 | 7 | Random-guess ROC-AUC and PR-AUC here | Compare each bar with these, not with 1.0 |
| ECE 0.035 (was 0.083) | 7 | Calibration error | Scores can be read as probabilities |
| 37 sets; 0.65 / 0.70 / 0.80; J 0.303 → 0.399 | 7 | The threshold study (validation reach 92.3% of abandoning, 50.3% of converting sessions) | Chosen on validation data; J reported on test |
| 0.50 to 0.60 | 7 | ROC-AUC inside one persona | The model mostly tells shopper types apart |
| 40,000 sessions; 0.692 / 0.881 / 0.004 | 7 | REES46 base model: ROC-AUC, PR-AUC, ECE | PR-AUC is high because 80% of REES46 rows are abandoned |
| 0.518 | 7 | The base model alone on our demo store | Real and simulated shops are very different |
| About 1,500; 0.741 vs 0.732 at 271 sessions | 7 | Where fine-tuning stops helping, and the gain for a tiny store | The gain is small |
| 23.7% vs 17.2%; +6.6 points (CI 3.8 to 9.4); true 6.8 | 8 | The holdout experiment (390/1,643 vs 262/1,527) | The measurement finds the built-in effect |
| +1.1 points (p = 0.73) | 8 | Same run with the fallback rules only | Most of the gain comes from the model |
| 2.06 / 2.68 / 2.43 / 3.35 / 3.22 / 3.70 | 8 | Purchases added per 100 treated sessions for the six modes | Fixed rules beat random and Thompson |
| +0.27 (p = 0.002) after 54,207 decisions | 8 | Learning vs rules, paired on the same shoppers | Wins only after a large random test |
| About 590 purchases; about 200,000 decisions | 8 | The cost of the random tests, and when it pays back | Only a large store can afford to learn |

**Caveats and limits you must be able to defend**

- **Programmed effects.** The effects on slide 8 were built into the simulator. They show that our method works (6.6 measured against 6.8 true), not how real shoppers would react. Say this every time, in one sentence.
- **Use the right metrics.** Talk about ROC-AUC, PR-AUC and calibration, not "accuracy".
- **The learning mode is not simply "the winner".** It beat the rules only after random tests of 54,207 decisions that cost about 590 purchases.
- **Two different experiments.** The holdout experiment used the first simulator and the old four messages; the policy experiments used the second simulator with the 14 actions (and the old fixed pauses). Do not mix their numbers.
- **The AUC change since the mid-term.** The mid-term 0.739 was on 154 older test sessions; on the new test sessions the mid-term model gets 0.661, the new one 0.670.

**Where the panel may push you:** the low AUC, the circular experiment, the per-persona result, the 6.5 vs 6.6 arithmetic, and "why did the bandit lose?". The answers are in [1.3.D](#s3-d) and in the [common viva questions](#cc-9).

---

<a id="s4"></a>
### 1.4 stud_4: Slides 9 to 12, including the live demo

<a id="s4-a"></a>
#### 1.4.A Your slides

| Slide | Title | Time |
|---|---|---|
| 9 | Performance, Deployment and Testing | 1:00 |
| 10 | Demo | 1:45 |
| 11 | Conclusion and Future Work | 0:45 |
| 12 | References and Thank You | 0:15 |
| | **Your block** | **3:45** |

<a id="s4-b"></a>
#### 1.4.B Slide content and detailed explanation

<a id="slide-9"></a>
##### Slide 9. Performance, Deployment and Testing

**Where it is in the PPT:** Slide 9 of 12, "Performance, Deployment and Testing". Presented by stud_4, about 1:00. Layout: the k6 load-test table with three runs at the top, then five short points with bold lead-ins: found in Docker, final version, free deployment, live checks, tests.

###### What the slide says (actual content)

| k6 load test, 50 virtual shoppers | Target | Laptop (WSL) | Docker Compose | Docker, final version |
|---|---|---|---|---|
| Request latency, p95 | below 100 ms | 3.07 ms | 3.26 ms | 5.20 ms |
| Model inference, p95 | below 20 ms | 0.31 ms | 0.30 ms | 0.56 ms |
| Failed requests | none | 0 of 8,286 | 0 of 8,282 | 0 of 8,264 |

- **Found in Docker:** ONNX Runtime threads kept spinning, so the API used 2.7 CPU cores at only 39 requests/s. With one thread per session it used 0.16 of a core
- **Final version** (two models and the catalogue in memory, run on a team member's Apple Silicon laptop): 116 to 137 MiB, k6 p95 5.0 to 6.3 ms over four runs
- **Free deployment:** web app on Vercel, API on Render (Singapore), PostgreSQL on Neon, Redis-compatible store on Upstash, NATS on Synadia Cloud. The final version went live on 7 December
- **Live checks:** events API median 6.0 ms, inference median 0.20 ms. The free API sleeps after about 15 idle minutes; the first request after that took 13.6 s
- **Tests, all passing on 7 December:** Go unit tests in 14 packages, 20 integration, 2 failure, 11 end-to-end (Playwright) and 26 Python tests

###### What it means

**The load test**

- **k6** is a tool that pretends to be many users. We used **50 virtual shoppers** for 2 minutes after 1 minute of ramp-up, with **10 events in every request**.
- Three runs: **Laptop (WSL):** the services ran directly in WSL (Linux inside Windows), with k6 on the same machine. **Docker Compose:** the whole stack in Docker Desktop, with k6 as a container in the same network. Both on our laptop, an Intel Core i7-1185G7 with Windows 11 and WSL 2. **Docker, final version:** the final code in Docker on 6 December, on a team member's **Apple Silicon** laptop, with the demo store's own XGBoost model.

| k6 load test, 50 virtual shoppers | Target | Laptop (WSL) | Docker Compose | Docker, final version |
|---|---|---|---|---|
| Request latency, p95 | below 100 ms | 3.07 ms | 3.26 ms | 5.20 ms |
| Model inference, p95 | below 20 ms | 0.31 ms | 0.30 ms | 0.56 ms |
| Failed requests | none | 0 of 8,286 | 0 of 8,282 | 0 of 8,264 |

In simple words: even the final version is about **20 times faster** than its target, inference is far below its target, and **no request failed**. The report (Table 5.6) also gives p50, p99, the time inside the server and the background database write (p95 about 6 to 13 ms), which is why the database is kept off the request path. The fallback count and the NATS backlog were 0 in every run.

**"Found in Docker": the ONNX thread problem**

In the first Docker run, the API container used **2.7 CPU cores** while handling only **39 requests per second**, and its p95 was 7.17 ms. By default ONNX Runtime gives each model a pool of worker threads, and these threads keep **spinning** (busy-waiting) while they wait for work. Our models score one row at a time and do not need a pool, so each session now uses **one thread**. In the repeated run the API used **0.16 of a core** and 95 MiB of memory. This matters a lot, because the free Render plan gives the API only **0.15 of a CPU**.

**The final version**

- It keeps **two models and the store's catalogue in memory**, so it used **116 to 137 MiB**. Its k6 p95 stayed between **5.0 and 6.3 ms over four runs**, with no failed requests.
- **Go benchmarks:** on our laptop, 632 ns to calculate the features, 127 ns for a policy decision and 27.2 µs for a prediction. For the final version on the Apple Silicon laptop, about 0.3 µs, 0.4 µs (rules) or 0.6 µs (learning), and 5.7 µs.
- **A burst** of about 975 events per second queued about 15,000 messages in NATS, which the worker wrote within about 70 seconds.

**Free deployment: five free services**

| Service | What runs there |
|---|---|
| Vercel | the Next.js web app: the store and the admin pages (mira-stream.vercel.app) |
| Render (Singapore) | the Go API as a Docker container, with ONNX Runtime and the model |
| Neon | the PostgreSQL database |
| Upstash | the Redis-compatible store, used in place of Valkey |
| Synadia Cloud | managed NATS |

We put the API in Render's Singapore region, the closest Render region to India, and Neon and Upstash in the same AWS region, so the API talks to them over a short distance. Secrets like the database URL were entered only in the providers' dashboards, never in the code. The whole system costs nothing to run. **The final version went live on 7 December**, on both Render and Vercel, and we checked the store and the admin pages again.

**Live checks (3 December 2026)**

- The health endpoint reported all services up.
- Only requests from our Vercel site were accepted. Requests without a token and logins with a wrong password got **401**. The metrics port could not be reached from outside.
- The Playwright shop tests passed against the live site. One intervention test failed, but only because its session landed in the 10% holdout group, which the admin page confirmed.
- **Events API median 6.0 ms** over 48 events; **inference median 0.20 ms** (0.76 ms at p99). A round trip from our laptop took about 110 to 240 ms.
- **Cold start:** the free Render service sleeps after about 15 idle minutes. The first request after 18 idle minutes took **13.6 s**, and the next one 0.17 s. The SDK handled this correctly. The sweeper had closed the old session, the first batch got a 409, and the SDK opened a new session and sent its queued events again. No events were lost.

**Tests** (report, Table 5.7), all passing on 7 December, after the last changes:

| Suite | Size | What it checks |
|---|---|---|
| Go unit tests | 14 packages | validation, state, tokens, limits, features and Go/Python parity, fallback, the real model, policy and selection, shop, sites, webhooks, production settings |
| Integration | 20 tests | storage, duplicates, errors and limits, predictions, decisions and outcomes, exit intent, selection modes, site keys, orders and coupons, saved carts, model upload, a partner site with webhooks, admin access |
| Failure tests | 2 tests | Valkey stopped; NATS stopped and restarted |
| End-to-end (Playwright) | 11 tests | ordering, offline delivery, intervention click and dismiss, exit-intent coupon at the checkout, add-ons, saved cart, help chat, mira.js on another store, admin pages |
| Python | 26 tests | simulator, the REES46 and GA4 importers, policy replay and report |

Also: `npm audit` found no known vulnerabilities on 7 December, `govulncheck` found nothing on 3 December, and a check of the later commits found no committed secrets.

**How to read the slide quickly:** the table answers "is it fast?"; the five points answer "what did we learn, where does it run, does it work live, is it tested?".

<a id="slide-10"></a>
##### Slide 10. Demo

**Where it is in the PPT:** Slide 10 of 12, "Demo". Presented by stud_4, about 1:45, while doing the live demo. Layout: five numbered demo steps on the left, a "Before the demo" note under them, and two screenshots on the right: the store with a free-shipping card (top), and the admin page of one session with its events, live state and decision log (bottom). The screenshots are in black and white on the slide and come from a local run (for them the low threshold was lowered to 0.05, so that a card appears after a few clicks). The live app has colour.

###### What the slide says (actual content)

1. Open mira-stream.vercel.app, look at 2 or 3 products and add one to the cart
2. Move the mouse out of the window at the top, or wait about 30 seconds at the checkout
3. The SDK sends EXIT_INTENT or IDLE, the risk goes up and an action appears if the limits allow it
4. Click or close it; the outcome is saved
5. Open the admin page: the session's events, live state and decision log (action, band, reason, how it was chosen)

> **Before the demo:** open /health about 5 minutes early, because the free server sleeps, and switch on demo mode in the admin Settings page (lower thresholds, no holdout). Backup: the Docker stack on our laptop, and these screenshots.

*Screenshot captions:* "Store with a free-shipping card (local run)" and "Admin: events, live state and decision log (local run)".

**Screenshot 1, the store, in detail.** A grid of product cards from the demo store, each with a category, a name, a price in rupees and a star rating: Stainless Steel Water Bottle (Home, ₹599, 4.6), The Art of Clean Code (Books, ₹799, 4.6), Data Structures Made Simple (Books, ₹649, 4.5) and Mechanical Keyboard (Blue Switches) (Electronics, ₹3,499, 4.5). Over the right side of the grid is the MIRA card:

> **You are ₹400 away from free shipping** (with a × to close it)
> Add one of these to your cart and shipping on this order becomes free.
> Everyday Vegetarian Recipes, ₹499 [Add] · Men's Cotton Crew T-Shirt, ₹499 [Add] · Python for Beginners, ₹549 [Add]
> [View cart]

*What it means:* the cart holds the ₹599 water bottle, and free shipping starts at ₹999, so the shopper is ₹400 short (999 − 599 = 400). The action is **free-shipping progress**, a low-band action, so it appears as a small card, not a dialog. The three add-ons are real catalogue products that each cost at least ₹400, so adding any one of them unlocks free shipping. Nothing on the card is invented: the amount and the products come from the store's catalogue and the session's cart.

**Screenshot 2, the admin session page, in detail.** Three panels:

*Event timeline* (all on 07 Dec):

| Time | Event | Page | Details |
|---|---|---|---|
| 04:58:56 pm | SESSION_START | / | |
| 04:58:56 pm | PAGE_VIEW | / | |
| 04:58:57 pm | PRODUCT_CLICK | / | product 124 |
| 04:58:57 pm | PAGE_VIEW | /product/124 | |
| 04:58:57 pm | PRODUCT_VIEW | /product/124 | product 124, category: home, price: 599 |
| 04:58:57 pm | ADD_TO_CART | /product/124 | product 124, cart_items: 1, cart_value: 599, quantity: 1 |
| 04:58:58 pm | PAGE_VIEW | / | |
| 04:59:01 pm | INTERVENTION_SHOWN | / | intervention_id: int_613136e69b878d5fffba1804, intervention_type: FREE_SHIPPING_PROGRESS |

*Live state:* Current risk **0.59**; Model random_forest-20261203-0744; Interventions so far: 1; then the session's feature values, for example cart_additions 1, cart_changes 1, cart_instability 1, cart_items 1, cart_removals 0, cart_value 599, checkout_duration_sec 0, checkout_exits 0, checkout_started 0, click_count 1.

*Interventions (the decision log):*

| Time | Action | Priority | Reason | Risk | Chosen by | Outcome |
|---|---|---|---|---|---|---|
| 07 Dec, 04:59:01 pm | Free shipping progress (MIRA popup) | low | low risk (after PAGE_VIEW) | 0.59 | rules (p = 1.00 of 5 options) | shown |

*What it means:* the session had 7 activity events before the card (SESSION_START, three PAGE_VIEWs, PRODUCT_CLICK, PRODUCT_VIEW, ADD_TO_CART), so the "at least 5 events" gate was passed. The score was 0.59, and in this local run the low band had been lowered to 0.05, so 0.59 counted as **low** risk. With normal settings 0.59 is below 0.65 and nothing would be shown; in demo mode it would fall in the medium band (0.45 to 0.60). Five actions were possible at that moment, and the **fixed rules** took the first one in the order of the table, free-shipping progress, so the logged probability of that choice is 1.00. The outcome "shown" means the shopper saw it; a click or a close would be saved as the next outcome. The model name shows which ONNX model scored the session: the random forest whose version name carries the date 3 December 2026 (20261203), the same model the live API reports on its health page.

###### What it means

**The "Before the demo" note on the slide, explained**

- **"Open /health about 5 minutes early, because the free server sleeps."** The API runs on Render's free plan, which stops the service after about 15 idle minutes. The first request after that wakes it, and on 3 December that took 13.6 s (slide 9). Opening https://mira-api-29br.onrender.com/health a few minutes before wakes the API, so the demo itself is fast. The health page answers with `"status":"ok"` and shows that NATS, PostgreSQL and Valkey are up, and which model is active.
- **"Switch on demo mode in the admin Settings page (lower thresholds, no holdout)."** Demo mode lowers the bands to 0.30 / 0.45 / 0.60, needs only 3 events, allows 3 actions per session, waits only 20 seconds between them and has no holdout. With the normal settings a short demo visit may score below 0.65 or land in the 10% holdout, and then nothing would appear. Demo mode is a clearly labelled store setting; every number on slides 7 to 9 comes from the normal settings.
- **"Backup: the Docker stack on our laptop, and these screenshots."** The same system runs locally with Docker Compose (slide 9), so the demo does not depend on the internet. The two screenshots on the slide show what the demo would show.

**The demo, and what is happening behind the scenes**

| You do | You say | Behind the scenes |
|---|---|---|
| 1. Open the store, look at 2 or 3 products and add one to the cart | "Every click is an event. The SDK sends them in batches." | SESSION_START, PAGE_VIEW, PRODUCT_VIEW, PRODUCT_CLICK and ADD_TO_CART. The API scores every batch that has a model event, but the policy waits for 5 activity events (3 in demo mode). |
| 2. Move the mouse out of the window at the top, or open the checkout and wait about 30 seconds | "Now I behave like a shopper who is about to leave, or who is hesitating." | The SDK sends EXIT_INTENT (at most once every 30 seconds), or IDLE after 30 seconds without input. Both are model events, so the session is scored again. |
| 3. An action appears (if the limits allow it) | "The risk went up, so the policy chose this action." | With exit intent and a cart, the band becomes high. With fixed rules you then see a dialog: the help chat if you are at the checkout, otherwise a coupon if the cart is at least Rs. 1,499, otherwise the offer to save the cart. With a lower risk you see a small card instead, like the free-shipping progress on the slide. The answer came back in the same response. |
| 4. Click it or close it | "Whatever the shopper does is saved." | INTERVENTION_CLICKED or INTERVENTION_DISMISSED is saved as the outcome. |
| 5. Open the admin page for this session | "Here are this session's events, its live state and the decision log." | Admin → Sessions → the newest session. It shows every event, the live state from Valkey, the risk over time and the decision log: the action, band, reason, risk, how the action was chosen and with what probability, and the outcome. |

**If no action appears**

- The session may be in the **holdout** group (only possible when demo mode is off). The admin session page then shows the decision as **"held out (not shown)"**. Show that, because it is the holdout working as designed.
- Or the risk is still below the lowest band and there was no exit intent. Keep the cart, go to the checkout and wait, or move the mouse out at the top again (after 30 seconds).
- Or a limit stopped it: too few events, the session already had its 2 actions (3 in demo mode), or the last action was less than 60 seconds (20 in demo mode) ago.
- Or every possible action was already shown or dismissed in this session.

**What the admin pages show** (in case the panel asks you to click around): a site selector switches every page to one store. The **Overview** shows sessions, conversions, interventions, risk scores, the outcome of each action, and the treated and holdout groups. **Sessions** shows each session in detail. **Learning** shows, for every situation, how each action did against the holdout group. **Settings** edits the store's actions, links, coupons, webhooks, selection mode and demo mode. **Model** shows the models and the challenger share.

<a id="slide-11"></a>
##### Slide 11. Conclusion and Future Work

**Where it is in the PPT:** Slide 11 of 12, "Conclusion and Future Work". Presented by stud_4, about 0:45. Layout: Conclusion and Limitations on the left, Future work on the right.

###### What the slide says (actual content)

*Left, heading "Conclusion":*

- We built a complete system: browser SDK, Go API, 25 features, a calibrated model in ONNX Runtime, and a policy with 14 actions, limits and a holdout group
- The latency targets are met with a big margin, and the whole system runs on free cloud plans
- The planned experiment found the effect built into the simulator; the rules alone did not
- Learning beat the fixed rules only after a large random test; REES46 pretraining helps only small stores

*Left, heading "Limitations":*

- All store data comes from our own simulator, and we programmed the effects
- Purchases are a slow signal, so learning needs tens of thousands of decisions
- Latency measured on one machine; core NATS can lose a message if the API stops

*Right, heading "Future work":*

- Pilot with real users, with the store's model fine-tuned from the REES46 base
- Uplift modelling, to target shoppers who can actually be persuaded [31]
- Faster learning from clicks and later visits, so that a smaller random test is enough
- Automatic retraining, with each new model started as a challenger
- Sequence models such as GRU or LSTM [6], [8]
- NATS JetStream [22] so that no message is lost, and more API instances

###### What it means

**Conclusion, explained**

- **"We built a complete system."** It covers the browser SDK, the Go API, 25 features, a calibrated model in ONNX Runtime, and a policy with 14 actions, limits and a holdout group. It works end to end, from a click in the browser to an action on the screen and a row in the database, and other stores can use it too.
- **"The latency targets are met with a big margin."** The events API p95 is about 3 to 5 ms against a 100 ms target, and the whole system runs on free cloud plans.
- **"The planned experiment found the effect built into the simulator; the rules alone did not."** We measured +6.6 points against a true +6.8. Without the model it was only +1.1, which is not significant.
- **"Learning beat the fixed rules only after a large random test; REES46 pretraining helps only small stores."** Two honest results: the clever options help only in some conditions.

**Limitations, explained**

- **"All store data comes from our own simulator, and we programmed the effects."** The model's skill and the effects of the actions reflect how we designed the simulator. Inside one persona the model is close to chance. Real shoppers would need new data and probably new features.
- **"Purchases are a slow signal, so learning needs tens of thousands of decisions."** A purchase is rare and noisy, so it takes a lot of decisions to tell two actions apart. That limits the learning mode to large stores.
- **"Latency measured on one machine; core NATS can lose a message if the API stops."** There was no network delay in the local tests, and core NATS delivers each message at most once, so a message still in memory is lost if the API process stops.

**Future work, explained**

- **Pilot with real users:** let volunteers use the deployed store, collect sessions that do not come from the simulator (the store keeps no personal data), and fine-tune the store's model on them from the REES46 base.
- **Uplift modelling [31]:** target the shoppers whose outcome can actually **change** because of an action, not just the ones with the highest risk, for example with T- or X-learners. A high-risk shopper might leave no matter what, and an action would be wasted on them.
- **Faster learning:** learn from signals that arrive sooner than a purchase, such as clicks, and count purchases made in a later visit, so that the learning mode needs a smaller random test.
- **Automatic retraining:** retrain a store's model on a schedule, check it, and start each new model as a challenger without manual steps.
- **Sequence models such as GRU or LSTM [6], [8]:** neural networks that read the raw sequence of events. We would switch only if the gain is worth the extra inference time.
- **NATS JetStream [22] and more API instances:** JetStream stores messages, so none are lost. We would also run several copies of the API, with the sweeper running on only one of them.

**The main lesson** (from the report): most of the work in a real-time machine learning system is **not in the model**. It is in keeping the features the same in two languages, handling failures, choosing thresholds, and measuring effects honestly.

<a id="slide-12"></a>
##### Slide 12. References and Thank You

**Where it is in the PPT:** Slide 12 of 12, "References" (the closing slide). Presented by stud_4, about 0:15. Layout: the 26 references cited on the slides in two columns (numbered as in the report), a note that the report lists all 42 in IEEE style, then "Thank you! Questions?" and three links: the code (github.com/AJS-911/MinorProject), the live site (https://mira-stream.vercel.app/) and the API health page (https://mira-api-29br.onrender.com/health).

###### What the slide says (actual content)

The references as on the slide, with one line on what each source is and where we use it (the last two columns are not on the slide; they come from the report's reference list):

| No. | As on the slide | What it is | Used on slide / for |
|---|---|---|---|
| [1] | Baymard Institute, cart abandonment rate statistics, 2026 | Average cart abandonment over 50 studies: a little over 70% | Slide 2: problem size |
| [2] | M. Kukar-Kinney and A. G. Close, J. Academy of Marketing Science, 2010 | Shoppers use the cart to save items, research and compare | Slides 2, 3: a full cart is weak evidence |
| [3] | W. W. Moe, J. Consumer Psychology, 2003 | Store visits are buying, browsing, searching or knowledge-building | Slide 3: idea for the personas |
| [6] | C. O. Sakar et al., Neural Computing and Applications, 2019 | Real-time purchase-intent prediction with session features, MLP and LSTM | Slides 3, 11: closest work; future work |
| [7] | B. Requena et al., Scientific Reports, 2020 | Intent can be predicted from short, simplified browsing sequences | Slide 3 |
| [8] | B. Hidasi et al., ICLR, 2016 | Recurrent neural networks for anonymous sessions | Slide 11: sequence models |
| [13] | T. Saito and M. Rehmsmeier, PLoS ONE, 2015 | PR curves on imbalanced data; the PR baseline is the share of positives | Slide 7: random PR-AUC 0.598 |
| [14] | A. Niculescu-Mizil and R. Caruana, ICML, 2005 | Learners give probabilities of different quality | Slide 3: calibration |
| [16] | C. Guo et al., ICML, 2017 | The expected calibration error (ECE) | Slides 3, 7 |
| [19] | W. J. Youden, Cancer, 1950 | The J index = true positive rate − false positive rate | Slides 3, 7: threshold study |
| [22] | NATS Authors, NATS documentation, docs.nats.io | Light publish-subscribe messaging; JetStream adds storage | Slide 11: JetStream |
| [23] | D. Crankshaw et al. (Clipper), NSDI, 2017 | Low-latency serving that does not wait for slow models | Slide 3: 50 ms limit with fallback |
| [24] | J. Dean and L. A. Barroso, Communications of the ACM, 2013 | "The Tail at Scale": measure p95 and p99 | Slide 3 |
| [27] | R. Kohavi et al., Data Mining and Knowledge Discovery, 2009 | Guide to controlled experiments on the web | Slide 3: holdout design |
| [29] | R. Johari et al., ACM SIGKDD, 2017 | Peeking at A/B tests gives false positives | Slides 3, 8 |
| [30] | A. Agresti, Categorical Data Analysis, Wiley, 2013 | Two-proportion z-test, Fisher's exact test | Slide 8 |
| [31] | P. Gutierrez and J.-Y. Gérardy, PAPIs (PMLR), 2017 | Review of uplift modelling | Slide 11 |
| [32] | L. Li et al., WWW, 2010 | A contextual bandit for news, checked offline on logs | Slide 3 |
| [33] | O. Chapelle and L. Li, NIPS, 2011 | Thompson sampling works well in practice | Slides 3, 8 |
| [34] | D. G. Horvitz and D. J. Thompson, J. American Statistical Association, 1952 | Weight each result by one over its probability (IPS) | Slide 3 |
| [36] | M. Dudík, J. Langford and L. Li, ICML, 2011 | Doubly robust evaluation: weights plus a reward model | Slide 3 |
| [37] | E. Ie et al. (RecSim), arXiv:1909.04847, 2019 | A configurable simulator for recommender systems | Slide 3 |
| [38] | J.-C. Shi et al. (Virtual-Taobao), AAAI, 2019 | A shopper simulator learned from real logs | Slide 3 |
| [39] | W. Zhao et al., IEEE SSCI, 2020 | Sim-to-real transfer: simulator results may not carry over | Slide 3: our main warning |
| [40] | REES46, eCommerce behavior data from a multi-category store, data.rees46.com | Real view, cart and purchase events | Slides 3, 7: base model |
| [41] | S. J. Pan and Q. Yang, IEEE Trans. Knowledge and Data Engineering, 2010 | A survey on transfer learning | Slides 3, 7: fine-tuning |

*Note under the list:* The report lists all 42 references in IEEE style.

> **Thank you! Questions?**
> Code: github.com/AJS-911/MinorProject | Live: https://mira-stream.vercel.app/ | API health: https://mira-api-29br.onrender.com/health

###### What it means

**Note:** the reference numbers jump (for example [3] then [6]) because the slide shows only the references cited on the slides, with the same numbers as in the report. The report numbers references in the order they are first used.

<a id="s4-c"></a>
#### 1.4.C How to explain and present your slides

**Opening (from stud_3's handover).**
> Thank you. First, how fast and how reliable it is.

**Slide 9, what to say (about 1 minute).**
> For performance we used k6 with 50 virtual shoppers. The p95 latency was about 3 milliseconds on the laptop and in Docker, and 5.2 milliseconds for the final version, far below the 100 millisecond target. Inference took well under one millisecond and no request failed. Docker also showed a problem we had missed: ONNX Runtime's threads kept spinning and the API used 2.7 CPU cores. With one thread it went down to 0.16 of a core, which matters because the free Render plan gives only 0.15 of a CPU. The final version needs a bit more memory, because it keeps two models and the catalogue in memory. The system runs on five free plans, and the final version went live on 7 December. On the live site the events API took 6 milliseconds at the median, but the first request after the service sleeps takes about 13.6 seconds. All five test suites pass.

*Transition to slide 10:*
> Now let us see it working live.

**Slide 10, what to say (about 1 minute 45 seconds, while doing the demo).**
> Now the demo. Five minutes before, we open the health page so that the free server wakes up, and we switch on demo mode, which lowers the thresholds and turns off the holdout for the demo store. Then we open the store, look at two or three products and add one to the cart. When we move the mouse out of the window at the top, the SDK sends an exit-intent event; or we wait at the checkout until it sends an idle event. The risk goes up and an action appears, for example the free-shipping card on the right. We click or close it, and that outcome is saved. Then we open the admin page, where we can see every event of this session, its live state and the decision log, with the action, the band, the reason and how the action was chosen. The screenshots come from a local run with a lowered threshold. If the internet fails, we have the Docker stack on the laptop and these screenshots.

*Transition to slide 11:*
> To sum up.

**Slide 11, what to say (about 45 seconds).**
> To conclude, we built a complete system that follows a shopping session live, scores it with a calibrated model within a time limit, and decides with clear limits whether one of 14 actions is worth showing. The latency targets are met with a big margin, and the planned experiment found the effect we built into the simulator. Learning on top of the rules beat the fixed rules only after a large random test, and pretraining on real shoppers helped only stores with little data. The main limits are that all our store data is simulated and the effects were programmed by us, that purchases teach slowly, and that the latency numbers come from one machine. Next we would like to run a pilot with real users, try uplift models, learn from faster signals, retrain the models automatically, compare with sequence models and make the messaging durable with NATS JetStream.

**Slide 12, what to say (about 15 seconds).**
> These are the main references we used; the full list of 42 is in the report. Thank you for listening. We are happy to answer your questions.


<a id="s4-d"></a>
#### 1.4.D Viva questions triggered by your slides

##### Questions on slide 9

**Q: Why is the final version slower (5.2 ms against 3.07 ms)?**
A: It ran on a different machine, it does more work per decision (catalogue facts, 14 actions, the selection mode) and it keeps two models in memory. It is still about 20 times below the target.

**Q: Why do you give the median for the live site, and not the p95?**
A: We sent only 48 events, so the p95 and p99 would describe the two or three slowest requests, probably the first ones while the connections to Upstash and Neon were being opened. The median is the more reliable number. Inference stayed below 1 ms even with 0.15 of a CPU.

**Q: Why are the laptop numbers so low?**
A: k6 ran on the same machine, so there was no network delay. We list this as a limitation.

**Q: How many users can it handle?**
A: We tested 50 virtual shoppers (about 39 requests per second, 10 events each, so about 390 events per second) with no failures, and a burst of about 975 events per second was written to the database within about 70 seconds. We did not test beyond that. Scaling further would need several API instances (future work).

**Q: Why did you not load-test the live system?**
A: The free plans have strict limits (for example 0.15 of a CPU and one NATS connection), so a load test would mostly measure those limits and could use up the free quota. So we only took light measurements.

**Q: What do the error codes mean?**
A: 400: bad data. 401: missing or invalid token, or a wrong password. 403: not allowed (a page address that is not on the store's list, or a token used on the wrong endpoint). 409: the session is already closed. 413: the request body is too large. 429: too many requests.

**Q: What are Prometheus and Grafana?**
A: Prometheus regularly collects numbers from the API: request counts, latency percentiles, the fallback rate and the NATS backlog. Grafana draws them as live charts. They run in the Docker Compose stack.

**Q: What security measures are there?**
A: A public site key with a list of allowed addresses for each store. A signed session token (JWT, 4 hours) for every batch, and a separate admin token (8 hours). Rate limits (per session 120 event requests and 30 store requests per minute; per IP 20 new sessions and 5 admin logins per minute). Size limits (64 KB body, 256 KB after decompression, 50 events, 10 metadata keys). Signed webhooks. Standard security headers. In production the API refuses to start with a weak JWT secret or admin password, open CORS, or a database connection without TLS. Dependencies are checked with `govulncheck` and `npm audit`.

**Q: How would you scale this to many more users?**
A: Run several API instances behind a load balancer (the session state is already in Valkey, not inside one server), move the storage messages to NATS JetStream so nothing is lost, run the sweeper on only one instance, and use paid database and Redis plans. This is in our future work.

**Q: Why does the API not wait for the model forever?**
A: Because of Clipper [23] and the tail-at-scale idea [24]: a rare slow call should not make the shopper wait. After 50 ms we use the rules-v1 score instead and record that the fallback was used. In all our load tests the fallback count was 0.

**Q: What is k6, and what is a "virtual shopper"?**
A: k6 is an open-source load-testing tool. A virtual shopper is a small script that behaves like one user, here sending requests of 10 events each; k6 runs 50 of them at the same time and measures latency and errors.

**Q: What does "ramp-up" mean?**
A: The number of virtual shoppers grows gradually during the first minute instead of all starting at once, so the system warms up like it would with real traffic.

**Q: What exactly was the ONNX thread problem, and how did you find it?**
A: In Docker we watched the container's CPU use: 2.7 cores for only 39 requests per second. ONNX Runtime's default thread pool kept spinning while waiting for work. Our models score one row at a time, so we set one thread per session, and the CPU use fell to 0.16 of a core.

**Q: Why is the API in Singapore?**
A: It is the closest Render region to India, and our database and Redis are in the same AWS region, so every batch talks to Valkey over a short distance.

**Q: What is a cold start, and can you avoid it?**
A: The free Render plan stops the service after about 15 idle minutes; the next request has to wait for it to start (13.6 s in our check). A paid plan keeps it running. For the evaluation we wake it five minutes early with the health page.

**Q: Where are your passwords and keys?**
A: Only in the hosting providers' settings (environment variables), never in the code. A check of the commits found no committed secrets, and in production the API refuses to start with a weak JWT secret or admin password.

**Q: What is the difference between your test suites?**
A: Unit tests check one piece of code alone; integration tests run several parts together with the real PostgreSQL, Valkey and NATS; failure tests stop a real service; end-to-end tests drive a real browser through the store with Playwright; the Python tests check the simulator, the importers and the replay.

**Q: What is govulncheck?**
A: The Go team's tool that checks whether the code calls a function with a known security vulnerability in its dependencies. It found nothing on 3 December. `npm audit` does a similar check for the web app's packages.

**More questions on the technology behind slide 9**

**Q: The report's abstract says the API stayed below 7 ms at p95, but slide 9 says 5.20 ms. Which is right?**
A: Both. 7 ms is a rounded upper bound that covers every run we report: 3.07, 3.26 and 5.20 ms in Table 5.6, and 5.0 to 6.3 ms over four runs of the final version (Section 5.7).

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

**Q: How exactly did you run the load test?**
A: k6 with 50 virtual shoppers for two minutes after one minute of ramp-up, ten events per request, against the API running natively in WSL, in the full Docker Compose stack, and in Docker for the final version on an Apple Silicon laptop. Prometheus gave the server-side numbers.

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

**Q: Can someone flood the API with fake events?**
A: Every batch needs a valid session token, and the rate limits cap requests per session and new sessions per IP address. Size limits stop very large or "zip bomb" bodies. A determined attacker with many IP addresses could still create noise; a real store would add a bot filter.

**Q: What if the admin password is guessed?**
A: Admin logins are limited to 5 per IP per minute, the password must be at least 10 characters in production, and the admin token expires after 8 hours.

**Q: Your tests ran on 7 December. Has anything changed since?**
A: No code has changed. The deployed commit is the latest commit on the main branch, and the live health check is fine.

**Q: Why did govulncheck run on 3 December but npm audit on 7 December?**
A: govulncheck checks the Go dependencies, and the Go module files (go.mod and go.sum) did not change after 3 December; npm audit was run again after the last web changes. Both found nothing.

**Q: Why are only two failure tests enough?**
A: They cover the two services on the fast path (Valkey and NATS). PostgreSQL is only written in the background, so a database failure delays storage but does not stop shopping; the worker retries each write.

**Q: Slide 9 says all tests pass, but one end-to-end test failed against the live site. Why do you still say all tests pass?**
A: That test failed only because its session fell into the 10% holdout group, so the action was correctly not shown; the admin page confirmed it. All suites in Table 5.7 passed on 7 December.

##### Questions on slide 10

**Q: Can you change the thresholds?**
A: Yes. The defaults (0.65 / 0.70 / 0.80) are environment variables on the server, so they can be changed in the Render settings without changing the code (the service restarts, so not during the demo). Demo mode changes them for one store from the Settings page, without a restart. A store's own model also brings its own thresholds.

**Q: What else is on the admin dashboard?**
A: A site selector switches every page to one store. The **Overview** shows sessions, conversions, interventions, risk scores, the outcome of each action, and the treated and holdout groups. **Sessions** shows each session in detail. **Learning** shows, for every situation, how each action did against the holdout group. **Settings** edits the store's actions, links, coupons, webhooks, selection mode and demo mode. **Model** shows the models and the challenger share.

**Q: Is the admin page protected?**
A: Yes. It needs its own token, valid for 8 hours, issued after a login with credentials kept in environment variables. Logins are limited to 5 per minute per IP address.

**Q: Isn't demo mode cheating?**
A: No. It is a clearly labelled setting for showing the system live, and it is off unless someone switches it on. It only lowers the bands and limits so that an action can appear in a short visit. The model, the experiments and every number in the report use the normal thresholds and the holdout group.

**Q: Why did this particular action appear?**
A: Open the decision log: it shows the band, the reason (for example "exit intent"), the risk, the selection mode and the probability. With fixed rules the action is the first possible one in the order of the table for that band.

**Q: What is shown in the "live state"?**
A: The session state from Valkey: the counters, the cart, the products viewed, the actions shown or dismissed and the key timestamps, from which the 25 features are computed.

**Q: Why are the screenshots in black and white?**
A: To keep the slide in the deck's colour theme; the live app has colour. The screenshots come from a local run with the low threshold lowered to 0.05.

**Q: Can you show the demo on a mobile phone?**
A: We prepared and tested the demo on the laptop, so we show it there. On a phone there is no mouse, so exit intent could only come from the page being hidden (switching tabs or apps); IDLE after 30 seconds works the same way.

**Q: What happens if two people open the store at the same time?**
A: Each gets its own anonymous session with its own token and state. The admin page lists both sessions separately.

**More questions on the technology behind slide 10**

**Q: What does the health endpoint report?**
A: The model version and whether NATS, PostgreSQL and Valkey are up. (Live on 10 December: the random forest model, and all three services up.)

**Q: The screenshots on slide 10 show a card after a few clicks at a risk of 0.59, but your policy needs 5 events and a score of 0.65. Are they fake?**
A: No. The caption says it was taken on a local run with the low threshold lowered to 0.05, so that a card appears after a few clicks. It shows what a card and the decision log look like, not the normal thresholds.

##### Questions on slide 11

**Q: What is the biggest limitation?**
A: That all the store data is simulated. It is the first thing we would fix, with a pilot with real users.

**Q: What would you do in BTP-2?**
A: Start with the future-work list: a real-user pilot with the store's model fine-tuned from the REES46 base, then uplift modelling and faster learning signals once there is enough real data.

**Q: What is uplift modelling, and why is it better than risk?**
A: It estimates how much an action **changes** a shopper's outcome, not just how likely they are to leave. Some high-risk shoppers leave whatever we do, and some low-risk shoppers buy anyway; uplift targets the ones in between who can be persuaded. It needs enough treated and holdout data, which our holdout group starts to collect.

**Q: What is NATS JetStream, and why is it in the future work?**
A: The persistence layer of NATS: it stores messages until a consumer confirms them. It would remove the at-most-once limit of core NATS, so no storage message is lost if the API stops.

**Q: What is the main lesson of your project?**
A: Most of the work in a real-time ML system is not in the model. It is in keeping the features the same in two languages, handling failures, choosing thresholds and measuring effects honestly.

**Q: If you had one more month, what would you do first?**
A: A small pilot with real volunteers on the deployed store, because every other next step depends on real data.

**More questions on the technology behind slide 11**

**Q: What does "at most once" mean, and why is it a limitation?**
A: Core NATS sends each message once and does not store it. If the API stops while a message is still in its memory, that message is lost. For our project the risk is small, but for a real store we would move the storage subjects to NATS JetStream, which stores messages until they are confirmed (future work).

**Q: What are "threats to validity"?**
A: The reasons why a result might not mean what it seems to mean. Ours are: the data and effects are simulated, purchases are a slow signal, and the load test ran on one machine with at-most-once messaging.

**Q: What is the bottleneck today?**
A: The free plan itself: 0.15 of a CPU, 512 MB of memory and the cold start. The code is fast (microseconds per feature, decision and prediction); the database writes are in the background.

**Q: Why should the sweeper run on only one instance?**
A: If two sweepers ran, both could try to close the same session at the same time. One sweeper keeps it simple.

**Q: If NATS is down for longer than the 8 MB buffer, what happens?**
A: Once the buffer is full, new messages cannot be published and are lost for storage, though shopping still works because the live state is in Valkey. JetStream and a larger buffer would reduce this risk.

**Q: Is the project production-ready?**
A: The engineering is close: tests, failure handling, security checks, monitoring and a deployment. What is missing for a real store: real-user validation, JetStream, several instances, and a privacy notice.

**Q: Your requirements ask for "no events lost", but slide 11 says core NATS can lose a message. Isn't that a contradiction?**
A: The requirement is about the path from the browser to the API: the SDK keeps events in its queue and resends them, and duplicates are dropped. Our tests showed no lost events, including the cold start on the live site. The remaining gap is on the storage side: a message still in the API's memory when the process stops can be lost, which we state as a limit in Section 5.10 and fix with JetStream in future work.

##### Questions on slide 12

**Q: Where is your code?**
A: On GitHub, at github.com/AJS-911/MinorProject. The live store is at mira-stream.vercel.app, and the API health page at mira-api-29br.onrender.com/health.

**Q: Why do the reference numbers jump?**
A: The slide shows only the 26 references cited on the slides, with the same numbers as in the report. The report numbers references in the order they are first used and lists all 42.

**Q: Tell me about reference [N].**
A: The table under [slide 12](#slide-12) gives one line on each of the 26 references on the slides: what it is and where we use it. For the literature behind slide 3, stud_1 can add details.

**More questions on the technology behind slide 12**

**Q: How many references do you have, and in which style?**
A: 42, in IEEE style, numbered in the order of first citation. They cover shopper behaviour, intent prediction, classifiers and metrics, calibration and thresholds, streaming and serving, experiments and bandits, simulators, real data and transfer learning, plus documentation of the tools we used.

<a id="s4-e"></a>
#### 1.4.E Key terms, numbers and caveats for your slides

**Key terms on your slides, explained**

| Term | What it means, in one line | Where it appears |
|---|---|---|
| k6, virtual user, ramp-up | A load-testing tool; a small script that behaves like one shopper; the first minute, when the number of virtual users grows | Slide 9, table |
| p50 / p95 / p99 | The time under which 50%, 95% or 99% of requests finish | Slide 9 |
| Inference | One run of the model to get a risk score | Slide 9 |
| WSL | Windows Subsystem for Linux, Linux running inside Windows (the "Laptop" column) | Slide 9 |
| Docker Compose | Starts the whole stack (API, web, Valkey, NATS, PostgreSQL, monitoring) as containers with one file | Slide 9 |
| Apple Silicon | The ARM processor of recent Mac laptops, where the final version was measured | Slide 9 |
| Thread spinning | ONNX Runtime threads kept busy-waiting for work, using CPU even when idle | Slide 9, "Found in Docker" |
| MiB | Mebibyte, 1,048,576 bytes (about one megabyte) | Slide 9 |
| Benchmark, burst, NATS backlog | A Go micro-measurement of one function; a sudden flood of events; messages waiting in NATS to be written | Behind slide 9 |
| Vercel, Render, Neon, Upstash, Synadia Cloud | The five free services: web app, API, PostgreSQL, Redis-compatible store, NATS | Slide 9 |
| Cold start | The delay when a sleeping free server has to start again (13.6 s) | Slides 9, 10 |
| Health endpoint | `/health`, a URL that reports whether the API and its services (NATS, PostgreSQL, Valkey) are up, and which model is active | Slides 10, 12 |
| CORS and 401 | The browser rule on which sites may call the API; the "not authorised" reply. Both were checked on the live site | Behind slide 9 ("Live checks") |
| Playwright | A tool that drives a real browser; our 11 end-to-end tests | Slide 9 |
| govulncheck, npm audit | Tools that look for known security holes in the Go and web dependencies; both found none | Behind slide 9 |
| Demo mode, holdout | Lower thresholds and no holdout for the live demo / the 10% of sessions that never see an action | Slide 10 |
| Decision log | The admin table of each decision: action, band, reason, risk, how it was chosen and with what probability, outcome | Slide 10 |
| Uplift modelling | Predicting how much an action would change a shopper's outcome, instead of their risk [31] | Slide 11 |
| JetStream | The NATS layer that stores messages so none are lost [22] | Slide 11 |
| GRU / LSTM | Neural networks that read sequences of events [6], [8] | Slide 11 |

**The numbers on your slides, and what each one means**

| Number | Slide | What it is | What you can and cannot conclude |
|---|---|---|---|
| 50 virtual shoppers, 1 min ramp-up + 2 min, 10 events per request | 9 | The k6 load test | About 39 requests/s (390 events/s); we did not test beyond it |
| p95 3.07 / 3.26 / 5.20 ms | 9 | Request latency in three setups | Far below 100 ms on one machine; live network time is extra |
| Inference 0.31 / 0.30 / 0.56 ms | 9 | Model time at p95 | Far below 20 ms; the 50 ms fallback never ran |
| 0 of 8,286 / 8,282 / 8,264 | 9 | Failed requests | No failures under that load |
| 2.7 cores → 0.16 core | 9 | CPU before and after the ONNX thread fix (at 39 requests/s) | Matters because Render's free plan gives 0.15 of a CPU |
| 116 to 137 MiB; 5.0 to 6.3 ms over four runs | 9 | Memory and p95 of the final version | Two models and the catalogue are kept in memory |
| Five free services | 9 | Where the system runs | Free plans: 512 MB, 0.15 CPU, one NATS connection, sleeps after about 15 minutes |
| 6.0 ms and 0.20 ms | 9 | Live medians of the events API and of inference (48 events) | Light checks only; the live site was not load-tested |
| 13.6 s | 9 | First request after the free API slept (18 idle minutes) | Why the API is woken before the demo |
| 14 packages, 20, 2, 11, 26 | 9 | Go unit tests, integration, failure, end-to-end and Python tests, all passing on 7 December | Testing is broad, but on simulated data |
| 7 December | 9 | The day the final version went live (commit 5c7fa3a) | The live site runs the final code |
| 26 and 42 | 12 | References on the slide, and in the report | The slide shows only those cited on the slides |

**Caveats and limits you must be able to defend**

- **What was tested.** Say exactly what was tested: 50 virtual shoppers on one machine. Never say "it handles thousands of users", and never say the live site was load-tested.
- **The limitations are on slide 11.** All store data is simulated and the effects were programmed; purchases teach slowly; latency was measured on one machine; core NATS can lose a message if the API stops.
- **Demo mode** is a clearly labelled setting for live demos. Every number on slides 7 to 9 comes from the normal settings with the holdout group.

**Where the panel may push you:** security, scaling, the cold start, demo mode, and "what is the biggest limitation". The answers are in [1.4.D](#s4-d) and in the [common viva questions](#cc-9).

---

<a id="s5"></a>
### 1.5 Deck-wide questions (any of you may be asked)

These questions are about the presentation as a whole, or they come up after the talk without pointing at one slide. The name after each answer is the presenter of the slide the question leads to.

<a id="s5-a"></a>
#### 1.5.A Questions about the deck and the talk

**Q: Why 12 slides?**
A: The notice asks for 10 to 12 slides in 15 minutes. We used 12: four for the problem and progress, two for how the system works, two for the results, and four for performance, the demo and the conclusion. *(stud_1)*

**Q: Your slides are full of text. Why?**
A: The dense slides (6, 7 and 8) also work as a handout: every number we say is on the slide, so the panel can check it while we speak. In the talk we only say the main point of each slide. *(stud_1)*

**Q: Who made the slides?**
A: Answer honestly from [Appendix C](#apx-c). The split in this guide is about who **presents** each slide.

**Q: Do the numbers on the slides match the report?**
A: Yes. Every number on the slides is taken from the report, and the references use the same numbers. The slides round some values (for example "p < 0.001" for p = 4.7 × 10⁻⁶, and 23.7% and 17.2% for 390/1,643 and 262/1,527). *(stud_3 for results, stud_4 for performance)*

**Q: Which slide shows the novelty of your work?**
A: Slide 3, the gap at the bottom: each part is well studied, but we did not find a small, open system that joins them all, including a policy that can decide not to act. Slides 7 and 8 then show the honest evaluation. *(stud_1)*

**Q: Which slide shows that it really works?**
A: Slide 8 for the effect (6.6 measured against 6.8 built in), slide 9 for speed and tests, and slide 10 for the live system. *(stud_3, then stud_4)*

**Q: Your demo used demo mode. Why should we trust it?**
A: Demo mode only lowers the bands and limits for one store so an action appears in a short visit. It is a clearly labelled setting, and every number on slides 7 to 9 comes from the normal settings with the holdout group. *(stud_4, with stud_2 for the policy details)*

<a id="s5-b"></a>
#### 1.5.B Follow-up questions that move between slides

These are common "chain" questions: the panel picks something on one slide and follows it to another. The second speaker should be ready to take over smoothly ("I can add to that...").

**Q: On slide 2 you promised p95 below 100 ms. Where do you show it?**
A: stud_1 points to slide 9; stud_4 gives the numbers: 3.07, 3.26 and 5.20 ms at p95 in three setups, inference below 1 ms, no failed requests.

**Q: On slide 5 the model has a 50 ms limit. Did the fallback ever run?**
A: stud_2 explains the limit and rules-v1; stud_4 adds that the fallback count was 0 in every load test; stud_3 adds that with the fallback alone the effect was only +1.1 points (slide 8).

**Q: Slide 6 says the thresholds came from a study. Show me the study.**
A: stud_2 hands to stud_3, who explains slide 7: 37 sets, Youden's J, 92.3% of abandoning and 50.3% of converting sessions reached, J 0.303 → 0.399.

**Q: Slide 6 lists a learning mode. Does it work?**
A: stud_2 says what it does; stud_3 shows slide 8: it beat the rules by 0.27 per 100 sessions only after random tests of 54,207 decisions, so a small store should keep the rules.

**Q: Slide 4 says "five free cloud services". Which ones, and what are their limits?**
A: stud_1 hands to stud_4 (slide 9): Vercel, Render (Singapore), Neon, Upstash, Synadia Cloud; 512 MB, 0.15 CPU, one NATS connection, sleeps after about 15 minutes.

**Q: Slide 7 says the model mostly tells shopper types apart. Then why does the experiment on slide 8 work?**
A: stud_3: telling the types apart is already useful, because the types differ a lot in how likely they are to buy. The model reached 78% of planned leavers against 20% for the rules, and that reach is where the gain comes from. But inside a type it is close to chance, and the effect sizes are ours, so this is not a real-world result.

**Q: On slide 3 you cite Sakar et al. Did you compare your model with theirs?**
A: stud_1: not directly. Their dataset is different (mostly summaries per session), and a fair comparison would need both models on the same data. We compared our own three models instead. stud_3 can add why we chose tree models.

**Q: The demo showed a coupon. Is it a real coupon?**
A: stud_4: yes, a real single-use code in our database, valid for 30 minutes; stud_2 can explain the limits (high band, cart ≥ Rs. 1,499, once a week, daily budget).

---

<a id="apx"></a>
## Appendices (shared by everyone)

<a id="apx-a"></a>
### Appendix A. Numbers behind the slides

Every important number behind the slides, in one place for revision. The "Slide" column says where the number appears or which slide it explains; numbers not printed on any slide are the details behind it that the panel may ask for.

| Topic | Number | Slide |
|---|---|---|
| Cart abandonment (Baymard, 50 studies) | a little over 70% | 2 |
| Targets | events API p95 < 100 ms; model p95 < 20 ms | 2, 9 |
| Objectives, requirements, research questions | 6 objectives; 8 requirements in Table 3.1; 6 research questions (RQ1 to RQ6) | 2 |
| Demo store | 40 products, 5 categories; free shipping from Rs. 999, otherwise a Rs. 79 fee; simulated payment; no accounts | 6, 10 |
| Event types | 17 (11 are model events; 11 are activity events) | 5 |
| SDK | queue 200, batch ≤ 50, send at 10 events or every 5 s, gzip > 1 KB, 3 tries, IDLE after 30 s, EXIT_INTENT at most once per 30 s | 5 |
| Tokens | session JWT 4 h; admin token 8 h | 5 |
| Limits | body 64 KB (256 KB unzipped); metadata 10 keys, 1 KB; per session 120 event and 30 store requests/min; per IP 20 new sessions and 5 admin logins/min | 5 |
| Valkey | key `session:{id}`, 30-min expiry; event IDs kept 24 h | 5 |
| Features | 25, in 7 groups of 5, 3, 2, 6, 3, 5 and 1 (the live random forest uses 24) | 5 |
| Personas | 5: window shopper 30% (buys 3%), focused buyer 20% (85%), comparer 20% (45%), cart abandoner 15% (15%), checkout hesitator 15% (30%) | 7 |
| Planned purchase rate | about 33.7% (holdout in the experiment: 33.8%) | 8 |
| Dataset | 3,000 sessions (seed 2026), 60,652 rows, 61.1% abandoned; split 2,100 / 450 / 450 sessions (42,107 / 9,315 / 9,230 rows) | 7 |
| Models | LR (standard scaling); RF 200 trees, depth 10, ≥ 5 per leaf; XGBoost 300 trees, depth 5, learning rate 0.05, sampling 0.9 | 7 |
| Test results (RF) | ROC-AUC 0.670, PR-AUC 0.725 (random 0.5 and 0.598); validation PR-AUC 0.743 (XGBoost 0.742, LR 0.714) | 7 |
| At threshold 0.5 | precision 0.640, recall 0.915, F1 0.753; 5,047 of 5,515 abandoned rows caught, 2,844 of 3,715 converted rows flagged | 7 |
| Feature importance | searches_per_minute 0.148, search_count 0.129, session_duration_sec 0.100, events_per_minute 0.081 | 7 |
| Calibration | Brier 0.217 (baseline 0.241); ECE 0.035 (was 0.083) | 7 |
| ONNX vs Python | max difference 2.7 × 10⁻⁷ (export fails at 10⁻⁴ on 2,000 rows) | 5, 7 |
| Mid-term model | ROC-AUC 0.739 on 154 test sessions; 0.661 on the new test sessions | 4 |
| Thresholds | 0.65 / 0.70 / 0.80 from 37 sets (old: 0.40 / 0.65 / 0.80) | 6, 7 |
| Threshold study | validation reach 92.3% abandoning / 50.3% converting (old 96.5% / 63.0%); test Youden J 0.303 → 0.399; actions per session 1.41 → 1.15 | 4, 7 |
| Gates | active; ≥ 5 activity events; ≤ 2 actions; ≥ 60 s apart; none at SESSION_END; 10% holdout | 6 |
| Exit intent | band to medium after a product view, to high with a cart | 6 |
| Demo mode | 0.30 / 0.45 / 0.60; 3 events; 3 actions; 20 s; no holdout | 6, 10 |
| Model time limit | 50 ms, then the rules-v1 fallback | 5 |
| Fallback rules-v1 | start 0.20; idle +0.20; 60 s inactive +0.15; leave checkout +0.20; remove item +0.10; ≥ 2 min checkout +0.10; 2 min without product view +0.10; clip 0.05–0.95; always treated as low | 5 |
| Actions | 14: high 3 (help chat, coupon, save cart), medium 5 (assistance, trust, cheaper alternative, low stock, pay later), low 6 (free-shipping progress, shipping info, delivery estimate, social proof, recommendation, reminder) | 6 |
| Coupon | single use; 5% up to Rs. 300; 30 min; one per shopper per week; daily budget; cart ≥ Rs. 1,499 by default | 6 |
| Other conditions | cheaper ≥ 20%; low stock ≤ 10 units; social proof ≥ 3 carts in 7 days; pay later from Rs. 3,000 (demo store); saved cart link 7 days | 6 |
| Webhooks | HMAC-SHA256; outbox; 5 tries over about 2.5 h | 4, 5 |
| Selection modes, logged probability | rules 1; random 1/k; learning 0.95 + 0.05/k for its main choice, 0.05/k for another option (k = number of options) | 6 |
| Learning mode | prior of 10 decisions each; switch at ≥ 1 − 0.05/m (99% for five actions); 5% tries | 6, 8 |
| Holdout experiment | 5,000 sessions, 50% holdout, seed 4040, run on 3 December; planned for a 4.5-point effect with about 80% power | 8 |
| Result | 23.7% (390/1,643) vs 17.2% (262/1,527); +6.6 points; 95% CI 3.8–9.4; z = 4.58; p = 4.7 × 10⁻⁶ | 8 |
| True effect | 6.8 points (111 sessions) | 8 |
| All finished sessions | +2.1 points, p = 0.12 | 8 |
| Reach | planned leavers 78.1%, planned buyers 33.1%; 63.4% of sessions with a decision; 0.90 interventions per session | 8 |
| Rules only | +1.1 points, p = 0.73; reached 20.0% of planned leavers (97.5% of checkout hesitators) | 8 |
| Earlier 10% run | 25.6% vs 21.8%, 179 holdout sessions, p = 0.26 | 8 |
| REES46 | 2.4 million events → 40,000 sessions, 679,206 rows; base XGBoost 137 trees, ROC-AUC 0.692, PR-AUC 0.881 (80% abandoned), ECE 0.004 | 7 |
| On the demo store | 19,380 sessions; base alone 0.518 / 0.626; store-only 0.709 / 0.791 (ECE 0.008); fine-tuned 0.707 / 0.789; thresholds 0.75 / 0.85 / 0.85 | 7 |
| Data scarcity | 271 sessions: 0.741 fine-tuned vs 0.732; no difference from about 1,500 sessions | 7 |
| Pauses | 244,897 REES46 pauses, median 31 s; idle periods 1.0 → 4.0 (REES46 3.4); base ROC-AUC 0.521 → 0.534 | 7 |
| Policy experiments | 10,000 shoppers, seed 2027, purchases added per 100 treated sessions: random +2.06; Thompson after a random test +2.68; Thompson from zero +2.43; rules +3.35; learning from zero +3.22; learning after 54,207 decisions +3.70 | 8 |
| Learning vs rules | +0.27 (95% CI 0.10–0.44, p = 0.002), paired on the same shoppers; switched in 5.6% of decisions | 8 |
| Rules vs Thompson | +0.70 and +0.91 (p < 0.001) | 8 |
| Cost of learning | random tests about 590 purchases; payback after about 200,000 decisions; best per situation about 4.5, ideal per persona 4.9 per 100 decisions | 8 |
| Checks on the logs | replay 3.39 vs 3.32 measured; IPS / SNIPS / DR 21.1 / 21.5 / 21.3% vs 23.3% | 8 |
| Storage | 4 NATS subjects; 3 write attempts; NATS reconnect buffer 8 MB; sweeper: 30 min idle or 2 min after SESSION_END | 5, 9 |
| Load test | 50 virtual shoppers, 1 min ramp-up + 2 min, 10 events per request (about 39 requests/s, about 390 events/s), 0 failures (8,286 / 8,282 / 8,264 requests) | 9 |
| Latency p95 | 3.07 ms (WSL), 3.26 ms (Docker), 5.20 ms (final version); inference 0.31 / 0.30 / 0.56 ms | 9 |
| Final version | 116–137 MiB; p95 5.0–6.3 ms over 4 runs | 9 |
| ONNX thread fix | 2.7 cores (39 requests/s) → 0.16 core; p95 7.17 → 3.26 ms; 95 MiB | 9 |
| Benchmarks | laptop: features 632 ns, policy 127 ns, prediction 27.2 µs; final version on Apple Silicon: 0.3 µs, 0.4 µs (rules) / 0.6 µs (learning), 5.7 µs | 9 |
| Burst | about 975 events/s; about 15,000 messages queued, written within about 70 s | 9 |
| Free plan | 512 MB memory, 0.15 CPU, one NATS connection, sleeps after about 15 min | 9 |
| Production start-up checks | JWT secret ≥ 32 characters; admin password ≥ 10; no open CORS or localhost; database over TLS | 9 |
| Live | events API median 6.0 ms (48 events); inference median 0.20 ms (p99 0.76 ms); cold start 13.6 s after 18 idle minutes (then 0.17 s); round trip 110–240 ms | 9 |
| Deployed | final commit live on Render and Vercel on 7 December (commit 5c7fa3a on `main`) | 9 |
| Tests | Go unit tests in 14 packages, 20 integration, 2 failure, 11 end-to-end (Playwright), 26 Python; all passing on 7 December | 9 |
| Slides | 12 slides, 15 minutes; 26 references cited on the slides | 12 |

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

<a id="apx-c"></a>
### Appendix C. Questions only your group can answer

Panels very often ask each presenter what **they** did. These answers cannot come from the slides, and this guide does not invent anyone's contribution. Fill in the blanks together, and make sure that the same question always gets the same answer.

**Who is stud_1 to stud_4?** (The same as in [How to use this guide](#how-to-use).)

| Label | Presents | Real name |
|---|---|---|
| stud_1 | Slides 1 to 4 | |
| stud_2 | Slides 5 and 6 | |
| stud_3 | Slides 7 and 8 | |
| stud_4 | Slides 9 to 12, including the demo | |

**Q: Who did what in this project?**
A: Each person names their real main parts in one sentence. Presenting a slide is not a claim that you built that part. It is fine to say "I present this part; it was built mainly by [name], and I worked on [your part]".

| Member | Main parts of the project | One thing they can explain in depth |
|---|---|---|
| Yash Bhola (2023UCB6030) | | |
| Anuj Sharma (2023UCB6040) | | |
| Kunal Parewa (2023UCB6045) | | |
| Keshav Dubey (2023UCB6059) | | |

**Q: What did *you* do? Why do you present these slides?** (A script to complete with your real part.)

- stud_1: "In this project I worked mainly on [your real part]. On the slides I present the problem, the literature and our progress, because [one honest reason, for example: I did the literature survey]."
- stud_2: "I worked mainly on [your real part]. I present the architecture and the policy because [one honest reason]."
- stud_3: "I worked mainly on [your real part]. I present the model results and the experiments because [one honest reason]."
- stud_4: "I worked mainly on [your real part]. I present the performance, the demo and the conclusion because [one honest reason]."

**Q: What does "MIRA" stand for?**
A: None of our documents spell it out. Agree on one answer as a group and write it here: ...

**Q: What was the hardest problem you faced, and how did you solve it?**
A: Each person answers from their own work: stud_1 ... / stud_2 ... / stud_3 ... / stud_4 ...
Real examples from the project that you can draw on, if they were yours: the ONNX Runtime threads using 2.7 CPU cores (slide 9); slow requests while Valkey was down; keeping the 25 features identical in Go and Python (slide 5); the bandit needing far more data than expected (slide 8); the broken ONNX Runtime download, replaced with Microsoft's official Python wheel checked with a hash; the cold start on the free plan (slide 9).

**Q: What did you learn?**
A: The shared lesson from our conclusion: most of the work in a real-time machine learning system is not in the model; it is in keeping the features the same in two languages, handling failures, choosing thresholds and measuring effects honestly. Each person adds one personal lesson: stud_1 ... / stud_2 ... / stud_3 ... / stud_4 ...

**Q: What would you do differently if you started again?**
A: A suggested answer, to change into your own: plan the experiments and the calibration check from the start, instead of after the mid-term, and look for a way to collect at least a small amount of real user data earlier.

**Q: Who made the slides?**
A: Answer honestly. The split in this guide is about who **presents** each slide.
