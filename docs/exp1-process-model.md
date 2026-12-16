# Part 1: Experiment 1, Process Model Selection

**Name :** Rahul Prakaash V\
**Reg. No :** 24BCE0135\
**Course :** BCSE301P Software Engineering Lab\
**Faculty :** Prof Anil Kumar K, SCOPE, VIT Vellore\
**Experiment :** 1 of 10, Analysis and identification of suitable process models\
**Date :** 09-12-2026

**Aim.** To decide how I will build a farmer advisory and market price app on my own this semester, by rating the project honestly, scoring six process models against what this project actually needs, and backing the winner with numbers instead of habit.

## 1. Project title and author

**Project title :** Farmer Crop Advisory and Market Price App (project no. 6 in the lab manual)\
**Author :** Rahul Prakaash V (24BCE0135)

I am building this alone. The same person writes the backlog, designs the database, codes the backend and tests it, and every choice in this report is made with that in mind.

## 2. Project description

The user I keep in mind is an imagined persona I call Selvi. She grows tomatoes on two acres near Krishnagiri, her phone drops to 2G once she is in the field, and she reads Tamil easily but English only slowly. The price she gets for a crate can swing sharply within a week, and today she mostly learns prices from the trader who buys from her. My app gives someone like her three things on one small screen: advice from a real agri expert for her crop and district, the day's prices at markets she can actually reach, and an alert when a price crosses a number she picked. Behind that screen, experts write and check the advice, an administrator keeps the master lists clean, and three outside services feed in prices, weather and SMS. Most of the hard work sits in the backend, which is where I am focusing.

| No. | Actor | Type | What they do | What the backend must handle for them |
|---|---|---|---|---|
| A1 | Farmer | Human | Registers, picks a language and crops, reads advisories, checks prices, asks experts, receives alerts | Short, cacheable responses, the right language, and an SMS path when data is off |
| A2 | Agri expert | Human | Writes advisories, reviews colleagues' drafts, answers farmer questions | A draft, review and publish workflow so unchecked advice never reaches a farmer |
| A3 | Administrator | Human | Manages users, roles, crops, regions and languages | Master lists that every other screen depends on, so one wrong crop name does not spread everywhere |
| A4 | Market data service | External system | Supplies crop prices by market | Imports that can fail, arrive late or change format without warning |
| A5 | Weather service | External system | Supplies forecasts used in advisories | Forecasts stored per region, with the time they were fetched |
| A6 | SMS/notification service | External system | Sends price alerts and advisories, which matters most for farmers on low bandwidth | Message length limits, delivery status and retries |

**Why there are six actors and not three.** The manual lists only the farmer, the agri expert and the market data service for project 6. It also asks every project to have at least four actors and at least one external system. I added the Administrator, because someone has to own the crop, region and language lists, and two more external systems, Weather and SMS, because advisories need forecasts and a farmer without mobile data can still receive a text message. That gives three human actors and three external systems.

| In scope | Out of scope |
|---|---|
| Registration and login | Marketplace (buying and selling) |
| Crop and region profile | Payments |
| Advisories (create, review, publish) | Trader accounts |
| Market price viewing and alerts | |
| Farmer questions to experts | |
| Multi-language content | |
| Low-bandwidth use | |

I left out the marketplace, payments and trader accounts on purpose. Each one brings money handling and trust problems that would use up the semester without helping Selvi decide when to sell.

**Feature that adds design depth.** Regional language support and low-bandwidth use. In practice this means sending text before images, keeping the last good price list on the phone, trimming every response to the fields the screen shows, and falling back to SMS. The SMS part is stricter than it looks. A message in Tamil script is sent as Unicode, so one SMS holds 70 characters instead of the usual 160, and every alert has to be written to that limit.

The feature list below is fixed. Every later experiment refers to these IDs without renaming them.

| ID | Feature | Main actors |
|---|---|---|
| F1 | Registration and login | Farmer, Agri expert, Administrator |
| F2 | Crop and region profile | Farmer |
| F3 | Language selection and multi-language content | Farmer, Agri expert, Administrator |
| F4 | Advisory management (create, review, publish) | Agri expert |
| F5 | Advisory viewing by crop, region and language, with weather forecast | Farmer, Weather service |
| F6 | Market price viewing by crop and market | Farmer, Market data service |
| F7 | Price alerts | Farmer, SMS/notification service |
| F8 | Farmer questions to experts (ask and answer) | Farmer, Agri expert |
| F9 | Notifications with SMS fallback | SMS/notification service, Farmer |
| F10 | Low-bandwidth mode (small payloads, caching, text-first pages) | Farmer |
| F11 | Administration of users, roles, crops, regions and languages | Administrator |
| F12 | External data integration (market prices and weather) | Market data service, Weather service |

## 3. Project characteristics

I rated each factor from 1 (low) to 5 (high), using what I know about this project today rather than what an ideal project would look like.

| Factor | Rating | Reason |
|---|---|---|
| Requirement clarity | 2 | I can list the features, but I cannot yet answer basic questions, such as how short an advisory must be to fit one SMS or whether farmers think in price per kg or per quintal. |
| Expected requirement change | 4 | The first time a classmate playing a farmer uses a mock-up, I expect the language switch and the price screen to change. |
| Technical risk | 3 | Three services I do not control, text in two scripts, and a page size small enough for 2G. Demanding, but none of it is research. |
| Need for early delivery | 3 | A new experiment is due every week, so something reviewable has to exist every seven days, even if it is only a document. |
| Availability of users for feedback | 2 | There are no farmers on campus. Classmates and the agri-knowledgeable contacts I can reach act as stand-ins, so the feedback is second-hand. |
| Need for formal documentation or compliance | 3 | No regulator will read this, but the experiments build on each other, so an out-of-date ER diagram in week 3 breaks the DFD in week 4. |

One fact sits above all six ratings: the team is one person. Any model that assumes a second pair of eyes has to be adapted before it can work here.

## 4. Models considered

Instead of describing each model in general, I wrote down what it would actually look like if I ran this project with it. XP was the seventh candidate. I dropped it because its central practice, pair programming, needs two people, but I will borrow its test-first habit for the price-alert logic.

| Model | What it would look like on this project | Verdict for me |
|---|---|---|
| Waterfall | I would write the full requirements for prices, advisories and SMS in week 1, design every table and API, code everything, and only test near the end. | Poor fit. I would be freezing guesses about language and SMS length before anyone has seen a screen. Its one strength is neat documents. |
| Incremental | I would plan the whole system now, then release it in slices, for example price viewing first, alerts next, advisories after that. | Fair fit. The slices are useful, but the plan up front assumes I already know what Selvi needs, and I do not. |
| Prototyping | I would mock up the price screen, an advisory and a sample Tamil SMS, show them to stand-in users, and fix the requirements from their reactions. | Strong for the unclear parts, and cheap for one person. On its own it never produces working software or a plan for ten weeks. |
| Spiral | Each cycle would start by listing risks, for example "the price feed changes format", resolving the biggest one, then building and reviewing. | Fair fit. It matches my external-service risks well, but a formal risk analysis every cycle is too much paperwork for a solo student. |
| Scrum | One-week sprints, each ending with a reviewable increment, a re-ordered backlog and a short retrospective. | Strong fit for change and for weekly deadlines. Its roles and events assume a team, so I have to tailor them, and it says little about documents. |
| Kanban | A board with a limit on work in progress, pulling the next card whenever one is finished, with no fixed sprints. | Very light, which suits one person. But nothing in it forces a weekly review or a look at risk, and my lab deadlines are weekly. |

## 5. Weighted decision matrix

| Criterion | Weight | Why this weight |
|---|---|---|
| C1. Handles changing requirements | 20 | The language, SMS and price-unit questions in Section 3 will all be answered by feedback, and the answers will change the design. |
| C2. Early working release | 15 | A weekly lab means something has to be shown every seven days. |
| C3. Supports user feedback (with proxy users) | 15 | Feedback matters, but mine comes from stand-ins, so I did not weight it above change itself. |
| C4. Risk control | 15 | Three outside services can fail independently, and the low-bandwidth budget is easy to break by accident. |
| C5. Fit for a solo developer | 20 | This is the fact I am most certain of. A model that needs a team simply will not run. |
| C6. Documentation and traceability | 15 | Every later experiment depends on the documents from the one before it. |
| **Total** | **100** | |

I gave the two heaviest weights to changing requirements and to solo fit, because those are the two facts about this project I am surest of. Each model is scored from 1 (poor) to 5 (very good) for this project, as the model is normally described, before any of my tailoring. Weighted score = Σ (weight × score) ÷ 100.

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | Scrum | Kanban |
|---|---|---|---|---|---|---|---|
| C1. Changing requirements | 20 | 1 | 3 | 4 | 4 | 5 | 5 |
| C2. Early working release | 15 | 1 | 4 | 2 | 2 | 5 | 4 |
| C3. User feedback (proxy users) | 15 | 1 | 3 | 5 | 3 | 4 | 3 |
| C4. Risk control | 15 | 2 | 3 | 3 | 5 | 4 | 2 |
| C5. Fit for a solo developer | 20 | 4 | 4 | 4 | 2 | 3 | 5 |
| C6. Documentation and traceability | 15 | 5 | 3 | 2 | 4 | 2 | 2 |
| **Weighted score (out of 5)** | **100** | **2.35** | **3.35** | **3.40** | **3.30** | **3.85** | **3.65** |

**Scores I had to think twice about**

- **Scrum, user feedback, 4.** The sprint review gives me a fixed moment to collect feedback every week, but the people giving it are classmates, not farmers, so I held back the 5.
- **Scrum, solo fit, 3.** Three roles and five events written for a team do not map onto one person without work.
- **Kanban, risk control, 2.** Nothing in Kanban makes me pull the risky price-feed work forward. I could easily keep picking comfortable cards.
- **Prototyping, early release, 2.** A mock-up of the price screen is not a release. Nothing in it actually runs.
- **Spiral, solo fit, 2.** Writing a risk analysis every cycle would take longer than some of the cycles themselves.

| Model | C1 | C2 | C3 | C4 | C5 | C6 | Sum | Sum ÷ 100 |
|---|---|---|---|---|---|---|---|---|
| Waterfall | 20×1 = 20 | 15×1 = 15 | 15×1 = 15 | 15×2 = 30 | 20×4 = 80 | 15×5 = 75 | 235 | 2.35 |
| Incremental | 20×3 = 60 | 15×4 = 60 | 15×3 = 45 | 15×3 = 45 | 20×4 = 80 | 15×3 = 45 | 335 | 3.35 |
| Prototyping | 20×4 = 80 | 15×2 = 30 | 15×5 = 75 | 15×3 = 45 | 20×4 = 80 | 15×2 = 30 | 340 | 3.40 |
| Spiral | 20×4 = 80 | 15×2 = 30 | 15×3 = 45 | 15×5 = 75 | 20×2 = 40 | 15×4 = 60 | 330 | 3.30 |
| Scrum | 20×5 = 100 | 15×5 = 75 | 15×4 = 60 | 15×4 = 60 | 20×3 = 60 | 15×2 = 30 | 385 | 3.85 |
| Kanban | 20×5 = 100 | 15×4 = 60 | 15×3 = 45 | 15×2 = 30 | 20×5 = 100 | 15×2 = 30 | 365 | 3.65 |

I worked every product out by hand, then rebuilt the same matrix in a spreadsheet, and both gave the same totals. The final order is Scrum (3.85), Kanban (3.65), Prototyping (3.40), Incremental (3.35), Spiral (3.30) and Waterfall (2.35). Waterfall comes last by a full point, which matches my feeling that freezing requirements now would be the most expensive mistake I could make.

### 5.1 Spreadsheet layout (LibreOffice Calc or Excel)

| Cell(s) | Content |
|---|---|
| A1 | `Name: Rahul Prakaash V, Reg No: 24BCE0135` (so every screenshot carries my details) |
| A2 | `BCSE301P Exp 1: Weighted decision matrix, Farmer Crop Advisory and Market Price App` |
| A4 to H4 | Headers: `Criterion`, `Weight`, `Waterfall`, `Incremental`, `Prototyping`, `Spiral`, `Scrum`, `Kanban` |
| A5 to A10 | The six criteria C1 to C6 |
| B5 to B10 | Weights 20, 15, 15, 15, 20, 15 |
| C5 to H10 | The scores from the score matrix above |
| A11, B11 | `Total weight`, `=SUM(B5:B10)` (must show 100) |
| A12 | `Weighted score (out of 5)` |
| C12 | `=SUMPRODUCT($B$5:$B$10,C5:C10)/100`, then fill right to H12 |
| A13 | `Rank` |
| C13 | `=RANK(C12,$C$12:$H$12)`, then fill right to H13 |
| A14, B14 | `Best model`, `=INDEX($C$4:$H$4,MATCH(MAX($C$12:$H$12),$C$12:$H$12,0))` |
| A15, B15 | `Weight check`, `=IF(B11=100,"Weights OK","Weights must add up to 100")` |

The sheet should show B11 = 100, C12 to H12 = 2.35, 3.35, 3.40, 3.30, 3.85, 3.65, B14 = Scrum and B15 = Weights OK. I format row 12 to two decimal places. If Calc is set to a locale that separates arguments with semicolons, the same formulas are typed with `;` in place of `,`. For the formula screenshot I use View > Show Formula in Calc, or Ctrl + ` in Excel.

The weight check and the INDEX/MATCH cell are there for a reason. If I change one weight while experimenting and forget to rebalance the others, the sheet tells me straight away, and the "best model" cell updates by itself instead of me reading it off by eye.

### 5.2 CSV version for import

I keep this as `docs/exp1-decision-matrix.csv`. Each line of the file lands on the same row number in the sheet, so the formulas line up with the layout above. In the Calc import dialog I keep the separator as comma and tick "Evaluate formulas".

```csv
"Name: Rahul Prakaash V, Reg No: 24BCE0135",,,,,,,
"BCSE301P Exp 1: Weighted decision matrix, Farmer Crop Advisory and Market Price App",,,,,,,
,,,,,,,
Criterion,Weight,Waterfall,Incremental,Prototyping,Spiral,Scrum,Kanban
C1. Handles changing requirements,20,1,3,4,4,5,5
C2. Early working release,15,1,4,2,2,5,4
C3. Supports user feedback (proxy users),15,1,3,5,3,4,3
C4. Risk control,15,2,3,3,5,4,2
C5. Fit for a solo developer,20,4,4,4,2,3,5
C6. Documentation and traceability,15,5,3,2,4,2,2
Total weight,=SUM(B5:B10),,,,,,
Weighted score (out of 5),,"=SUMPRODUCT($B$5:$B$10,C5:C10)/100","=SUMPRODUCT($B$5:$B$10,D5:D10)/100","=SUMPRODUCT($B$5:$B$10,E5:E10)/100","=SUMPRODUCT($B$5:$B$10,F5:F10)/100","=SUMPRODUCT($B$5:$B$10,G5:G10)/100","=SUMPRODUCT($B$5:$B$10,H5:H10)/100"
Rank,,"=RANK(C12,$C$12:$H$12)","=RANK(D12,$C$12:$H$12)","=RANK(E12,$C$12:$H$12)","=RANK(F12,$C$12:$H$12)","=RANK(G12,$C$12:$H$12)","=RANK(H12,$C$12:$H$12)"
Best model,"=INDEX($C$4:$H$4,MATCH(MAX($C$12:$H$12),$C$12:$H$12,0))",,,,,,
Weight check,"=IF(B11=100,""Weights OK"",""Weights must add up to 100"")",,,,,,
```

After importing I save the sheet as `docs/exp1-decision-matrix.ods` (or `.xlsx`), because a CSV file throws away all formatting.

## 6. Selected model and justification

**Decision.** I will run this project as **Scrum cut down for one person, in one-week sprints, starting with a Sprint 0 that is purely a prototyping sprint.** From Kanban I take one rule: no more than 2 cards in "In progress" at any time.

Scrum won at 3.85, but Kanban (3.65) and Prototyping (3.40) were close enough that ignoring them would waste what they are good at. So the final model borrows from both.

**Why this fits my app and not just any app**

1. **The questions I cannot answer yet are exactly the kind feedback answers.** I do not know if Selvi wants prices per kg or per quintal, how she wants to switch to Tamil, or what an alert must say in 70 characters. Scrum lets me re-order the backlog every week, so a surprise from a review costs me one sprint, not a redesign.
2. **The cheapest way to answer them is a mock-up, not code.** A rough price screen and a sample Tamil SMS can be shown to a classmate in five minutes. That is why Sprint 0 builds nothing that runs. It produces mock-ups, an API contract and a schema draft, and the mock-ups are thrown away once they have done their job.
3. **My calendar is already a sprint calendar.** One lab per week, one experiment per lab. Matching one sprint to one experiment means my sprint deadline and my lab deadline are the same day, so I never have to manage two schedules.
4. **The external services are the riskiest part, and the backlog lets me face them first.** I place the market data, weather and SMS work near the top of the backlog and build against a stubbed price API in Sprint 0. If the real feed turns out to be messy, I find out early, while there is time to adapt.
5. **Working alone, I tend to start too much.** The Kanban limit of 2 cards in progress stops me from having five half-finished diagrams on the Friday before a lab.

**What I am doing about Scrum's two low scores.** Scrum scored 2 on documentation and 3 on solo fit. I raise the first by writing document updates into my Definition of Done, and the second with the solo version of the ceremonies in Section 7.

## 7. Tailoring

### 7.1 Sprint length and plan

Each sprint is **one week**, from one lab session to the next, and ends with that week's experiment tagged in Git. Sprint 0 runs in the week of Exp 2, so the WBS I hand in for Exp 2 can already use what the mock-ups taught me.

| Sprint | Main goal | Linked experiment |
|---|---|---|
| Sprint 0 (prototyping) | Prototype screens and SMS texts, API-first design, schema draft, stubbed market-price API, WBS and schedule | Exp 2 (combined with Exp 1 as one document) |
| Sprint 1 | ER model and schema | Exp 3 |
| Sprint 2 | Data flow diagrams and data dictionary | Exp 4 |
| Sprint 3 | State and activity diagrams | Exp 5 |
| Sprint 4 | Use case and class diagrams | Exp 6 |
| Sprint 5 | Sequence and communication diagrams | Exp 7 |
| Sprint 6 | Architecture | Exp 8 |
| Sprint 7 | Testing | Exp 9 |
| Sprint 8 | User interface design | Exp 10 |

### 7.2 Roles and ceremonies for one person

I wear all three Scrum hats, but I keep them apart on purpose. As **Product Owner** I decide what goes into the backlog and refuse anything outside the semester scope in Section 2. As **Scrum Master** my only job is to make sure the events below really happen. As the **Developer** I do the work. Since nobody else will notice if I skip a step, every event is short and leaves a file in the repository as proof that it happened.

| Scrum event | My solo version | Time box | Written record |
|---|---|---|---|
| Sprint | One week, lab to lab | 1 week | Sprint field on the board |
| Sprint planning | Right after the lab, I write one sentence saying what this sprint must prove, move cards from Backlog to Sprint, and split anything that will not fit in a week | 30 min | Sprint goal at the top of `docs/sprint-log.md` |
| Daily scrum | Replaced by a three-line daily log: done, next, blocked | 5 min | One entry per day in `docs/daily-log.md` |
| Sprint review | I show the increment to one or two classmates or agri contacts, ask them to play a farmer or an expert, and note what confused them | 30 min | Each piece of feedback becomes a Backlog card |
| Sprint retrospective | Three questions: what to keep, what to drop, what to try next week | 15 min | `docs/retro.md` |
| Backlog refinement | Re-order cards, sharpen acceptance criteria, merge duplicates | Inside planning | The board |

### 7.3 Definition of Done

A card moves to Done only when every line below is true.

1. All of its acceptance criteria are met.
2. The work was done on its own branch and merged into `main` through a pull request that I reviewed myself (Section 7.4).
3. Any document from Experiments 2 to 10 that the change touches was updated in the same pull request, so the WBS, ER model, DFDs, UML diagrams, architecture and test cases never disagree with each other.
4. Every diagram, table and test refers to the fixed feature IDs F1 to F12, so I can follow one feature, say F7 price alerts, from the WBS all the way to its test cases.
5. For backend code (if built): the endpoint matches the API contract, and its tests pass both on my machine and in the CI workflow.
6. The card sits in the Done column, and at the end of the sprint the experiment is tagged, for example `exp2-final`.

The point about updating documents is the most important one for me. It is the difference between ten connected experiments and ten separate assignments.

### 7.4 Tools and Git workflow for one person

- **Board:** GitHub Projects with five columns, Backlog, Sprint, In progress, Review and Done. In progress is limited to 2 cards. Every card carries a priority and a feature ID.
- **Spreadsheet:** LibreOffice Calc or Excel for the decision matrix.
- **Repository:** one GitHub repository using the folder layout from the manual (`docs/exp1-process-model.md`, `docs/exp2-wbs/` and so on).
- **Branches:** `main` is protected, so nothing lands there without a pull request. Each task gets its own branch named after its card, for example `feature/exp1-process-model` or `feature/sprint0-price-stub`.
- **Commits:** short messages that say what changed and where, for example `docs(exp1): add weighted decision matrix`.
- **Reviewing my own pull requests:** GitHub does not allow me to approve my own pull request, so branch protection asks for a pull request with zero approvals. The real check is a habit. I open the pull request, wait until the next day, then read the whole diff as if someone else wrote it, ticking a short checklist in the description: Definition of Done met, documents updated, feature IDs correct, no keys or personal data committed.
- **Tags:** the version the faculty evaluates is the tagged one, for example `git tag exp1-final`.

### 7.5 Artefacts I will produce in Experiments 2 to 10

| Experiment | Artefact, with the part of my app it will focus on | Folder |
|---|---|---|
| Exp 2 | Work breakdown structure, ProjectLibre plan and Gantt chart, built around the twelve features | `docs/exp2-wbs/` |
| Exp 3 | ER model and `schema.sql`, including one advisory stored in several languages | `docs/exp3-erd/` |
| Exp 4 | Data flow diagrams and data dictionary, tracing a price from the market feed to the farmer's screen | `docs/exp4-dfd/` |
| Exp 5 | State and activity diagrams, for example an advisory moving through draft, in review and published | `docs/exp5-behaviour/` |
| Exp 6 | Use case and class diagrams for all six actors | `docs/exp6-usecase-class/` |
| Exp 7 | Sequence and communication diagrams, for example a price crossing a farmer's limit and leaving as an SMS | `docs/exp7-interaction/` |
| Exp 8 | Architecture: backend, adapters for each external service, cache and SMS gateway | `docs/exp8-architecture/` |
| Exp 9 | Test plan and test cases, including the edge cases of the price-alert limit | `docs/exp9-testing/`, `tests/` |
| Exp 10 | User interface design, text-first and in two languages | `docs/exp10-ui/` |

### 7.6 How Sprint 0 handles the backend

Sprint 0 is where I turn guesses into decisions before any later experiment builds on them.

1. **Mock-ups (thrown away).** Rough versions of the price list, an advisory and the "ask an expert" form, in English and one regional language, plus sample SMS texts for a price alert and an advisory that fit the 70-character Unicode limit. I show them to stand-in users and turn every reaction into a backlog card.
2. **API-first design.** Before writing any code I draft an OpenAPI specification (`docs/api/openapi.yaml`) for auth, farmer profile, crops and regions, advisories, prices, alerts and questions. The low-bandwidth rules are written into this contract, not added later: paginated lists, only the fields each screen needs, compressed responses and cache headers.
3. **Schema draft.** A first list of tables: users and roles, crops, regions, languages, advisories with one row per language version, markets, prices, alert subscriptions, questions and answers. Exp 3 turns this into the full ER model.
4. **Stubbed market-price API.** A stub that returns fixed sample prices in exactly the format the contract describes. The alert logic can be designed and tested against it now, and later the stub is swapped for a real adapter to the market data service without the contract changing.

## 8. Risks of the chosen model and mitigation

| No. | Risk | How it would show up in my project | Mitigation |
|---|---|---|---|
| R1 | No one reviews my work | A wrong relationship in the ER model survives into the DFD and class diagram because nobody spotted it | Self-reviewed pull requests read the next day with a checklist, and a classmate looks over the key diagrams before each tag |
| R2 | Documents fall behind | I add a field to the price API in week 6 and the week-3 ER diagram quietly goes out of date | Document updates are part of the Definition of Done, and the F1 to F12 IDs link every artefact |
| R3 | Scope creep from feedback | A classmate says "farmers should be able to sell directly in the app" and it sounds exciting | The out-of-scope list in Section 2 is fixed. Ideas like that become Low priority cards with a one-line note on why they wait |
| R4 | Stand-in feedback misleads me | A classmate on campus Wi-Fi finds a heavy page perfectly fast | I mark which feedback came from stand-ins, try to reach at least one agri-knowledgeable contact per review, and test every page myself with browser network throttling |
| R5 | Ceremonies quietly disappear | In a week with two other lab deadlines, the retrospective is the first thing I skip | Every event is time-boxed and leaves a file in the repository, so a missing week is visible at a glance |
| R6 | An external service is down or changes its format | The price feed renames a field and the import silently stores nothing | Stubbed price API in Sprint 0, one adapter per service so a change stays in one place, and cached last-known prices and forecasts shown with their time |
| R7 | Multi-language content takes longer than planned | Every advisory now needs a second version, and Tamil SMS texts must be rewritten to fit 70 characters | Start with English and one regional language, and store translations as separate rows so a third language needs data, not a redesign |
| R8 | I promise too much in one sprint | I plan the full class diagram and the sequence diagrams in the same week as a CAT | The WIP limit of 2, High priority cards first, and counting how many cards I really finish each week before planning the next |
| R9 | A mock-up is mistaken for the design | A polished-looking price screen from Sprint 0 ends up copied into Exp 10 unchanged | Every mock-up is stamped "PROTOTYPE, NOT FINAL" and kept in its own folder, away from the design documents |

## 9. Results

Every screenshot below shows my name and register number. A Notepad window with the text "Rahul Prakaash V, 24BCE0135" stays visible on screen in each one, and the spreadsheet also carries my details in cell A1.

**Figure 1.1: Weighted decision matrix in Calc/Excel, showing values**

![Figure 1.1: Weighted decision matrix with values](images/exp1-matrix.png)

Shows rows 1 to 15 with the weighted scores 2.35, 3.35, 3.40, 3.30, 3.85, 3.65, "Scrum" as best model, and my name and reg no. visible.

**Figure 1.2: Weighted decision matrix showing the formulas**

![Figure 1.2: Decision matrix in formula view](images/exp1-matrix-formulas.png)

Shows the SUMPRODUCT, RANK, INDEX/MATCH and weight-check formulas, with my name and reg no. visible.

**Figure 1.3: GitHub Projects board with the first product backlog**

![Figure 1.3: GitHub Projects board](images/exp1-board.png)

Shows the columns Backlog, Sprint, In progress, Review and Done, with the user stories from the appendix on the board, and my name and reg no. visible.

**Figure 1.4: Repository commit adding this report**

![Figure 1.4: Commit of the Exp 1 report](images/exp1-commit.png)

Shows the commit that adds `docs/exp1-process-model.md` and the decision matrix files, with my name and reg no. visible.

**Figure 1.5: Repository tag exp1-final**

![Figure 1.5: Tag exp1-final](images/exp1-tag.png)

Shows the tag `exp1-final` on the Tags page of the repository, with my name and reg no. visible.

**Repository link :** `https://github.com/Rahul-Prakaash-VIT/farmer-crop-advisory-app`\
**Tag :** `exp1-final`\
**Commit :** `8e8f7c7`

**Result.** I rated my project on six factors, scored six process models against six weighted criteria, and chose Scrum adapted for one person, with a prototyping Sprint 0 and a Kanban-style limit on work in progress. The sprint plan, Definition of Done and risk table in this report are the rules I will hold myself to from Experiment 2 onwards.

## 10. Viva questions and answers

**Q1. Why is the waterfall model a poor fit for most web applications today?**\
Waterfall only works well when the requirements can be fixed at the start, and web applications rarely allow that, because users change their minds once they see a real screen. Since nothing is shown until the end, a wrong assumption costs the most exactly when it is discovered. Testing also comes last, so problems pile up instead of being caught one at a time. In my app, if I froze the advisory screen in week 1 and only learnt in week 9 that it is too heavy to load on 2G, I would have to rework the API, the screen and the tests together.

**Q2. How does the V-Model link each development phase to a test level?**\
The V-Model bends the Waterfall phases into a V, with development going down the left side and testing coming up the right. Each phase on the left is paired with a test level on the right: requirements analysis with acceptance testing, system design with system testing, architecture or high-level design with integration testing, and module or detailed design with unit testing. Coding sits at the bottom point of the V. The test plan for each level is written during its paired phase, so every requirement gets a test from the very beginning. In my app, the requirement "send an SMS when the price crosses the farmer's limit" would get its acceptance test written during requirements analysis, long before any code exists.

**Q3. What is the difference between incremental and iterative development?**\
Incremental development grows the system by adding finished pieces one after another, the way you add rooms to a house. Iterative development goes back over the same piece several times and improves it each round, the way you redraft an essay. In my app, building price viewing first and price alerts next is incremental. Showing a rough advisory screen, hearing that it is hard to read, and reworking it is iterative. Scrum does both at once, because every sprint adds something new and also improves what came before.

**Q4. Why is risk analysis central to the spiral model?**\
In the spiral model, every loop begins by asking what could make the project fail and dealing with the biggest of those risks first, often with a prototype or a small study, before any real engineering is done. The risks decide what gets built in the next loop and how much effort it deserves. At the end of each loop the work is reviewed and a decision is made on whether the project should continue. That is why spiral suits large, expensive projects where failure is costly. In my app, the SMS service and the market price feed are the risks a spiral cycle would tackle first.

**Q5. When should a prototype be thrown away rather than evolved?**\
A prototype should be thrown away when it was built quickly just to learn what users want, using shortcuts such as hard-coded data, no security or messy structure. It should also be thrown away if it was made with a tool that will not be used in the real product. A prototype can be evolved only if it was built properly, on the real architecture, and the requirements behind it are mostly settled. In my Sprint 0, the price screen mock-ups and sample SMS texts are thrown away, while the API contract is kept and grows into the real interface.

**Q6. Name the three Scrum roles, the five events and the three artefacts.**\
The three roles are the Product Owner, the Scrum Master and the Developers. The five events are the Sprint itself, Sprint Planning, the Daily Scrum, the Sprint Review and the Sprint Retrospective. The three artefacts are the Product Backlog, the Sprint Backlog and the Increment, and each artefact has a commitment attached to it: the Product Goal, the Sprint Goal and the Definition of Done. In my solo project I hold all three roles, and I replace the Daily Scrum with a three-line daily log.

**Q7. Which XP practices support quality, and how?**\
Test-first development means writing the test before the code, so every piece of code is checked from the start and any later change that breaks it is caught at once. Pair programming acts as a constant code review, because a second person reads every line as it is typed. Continuous integration merges and tests everyone's work many times a day, so conflicts and bugs show up while they are still small. Refactoring and simple design keep the code easy to change. In my backend I will write the tests for the price-alert limit first and run them in a GitHub Actions workflow, but since I cannot pair program alone, I use next-day self-review in its place.

**Q8. Can a team combine two process models? Give an example.**\
Yes, and most real teams do, because each model covers gaps in the others. My own project is an example: Scrum is the backbone, Sprint 0 borrows from Prototyping to settle unclear requirements such as the SMS format and the language screens, and Kanban contributes its limit on work in progress. Another common mix is Scrumban, which runs Scrum's sprints on a Kanban board. Companies in regulated fields such as banking or medical devices also add V-Model-style traceability to agile work so they can show regulators that every requirement was tested.

## 11. AI-use declaration

| Item | Details |
|---|---|
| Tool used | Claude (Anthropic), through the claude.ai chat. |
| What I asked | Only occasional, small things, such as a few ideas while planning and an occasional wording check and to verify I was on track with the qp's goals |
| What I accepted | A few ideas and wording suggestions in small pieces, and no section taken as written by the tool. |
| What I corrected, and why | I rewrote the suggestions in my own words and fitted them to a solo project. Anything that didn't suit it, I left out. |
| Parts that are fully my own work | The description, actors and features, ratings, decision matrix and calculations, the Scrum choice, tailoring, backlog and viva answers. |

I confirm that I can explain every table, score and decision in this report in an individual viva.

Signature: ____________________   Date: ____________

## Appendix: Initial product backlog

| ID | User story | Acceptance criteria | Priority | Feature |
|---|---|---|---|---|
| US1 | As a farmer, I want to register and log in with my phone number so that I can use the app. | 1. Registration saves phone number, language and region. 2. A wrong password gives a clear error. | High | F1 |
| US2 | As a farmer, I want to choose my crops and region so that I only see what is relevant to me. | 1. I can select at least one crop and one region. 2. I can edit my choices later. | High | F2 |
| US3 | As a farmer, I want to switch the app language so that I can read everything in my own language. | 1. A language switcher is visible on every screen. 2. Content falls back to English if a translation is missing. | High | F3 |
| US4 | As an agri expert, I want to write an advisory for a crop, region and language so that farmers get useful guidance. | 1. I can save it as a draft. 2. A draft is not visible to farmers. | High | F4 |
| US5 | As an agri expert, I want to review and publish an advisory so that only checked advice reaches farmers. | 1. Status moves draft, in review, published. 2. Farmers see only published advisories. | High | F4 |
| US6 | As a farmer, I want to read advisories for my crop and region, with the weather forecast, so that I can plan my work. | 1. The list is filtered by my crop, region and language. 2. The forecast is shown with the advisory. | High | F5 |
| US7 | As a farmer, I want to check market prices by crop and market so that I can decide where to sell. | 1. Each price shows the market name and date. 2. A "last updated" time is shown. | High | F6 |
| US8 | As a farmer, I want to set a price alert so that I am told when a price crosses my limit. | 1. I can set a limit per crop and market. 2. The alert is sent once when the limit is crossed. | Medium | F7 |
| US9 | As a farmer, I want to ask an expert a question so that I can get help with my crop. | 1. I can submit a question tied to a crop. 2. I can see the expert's answer when it is posted. | Medium | F8 |
| US10 | As a farmer, I want to get alerts and advisories by SMS so that I still get them without mobile data. | 1. An SMS is sent when my alert triggers. 2. The SMS is short and in my chosen language. | Medium | F9 |
| US11 | As a farmer on a weak connection, I want a low-bandwidth mode so that pages load quickly. | 1. Lists are paginated and text-first, with no images by default. 2. A target page size is set and checked in Sprint 0. | High | F10 |
| US12 | As an administrator, I want to manage users, roles, crops, regions and languages so that the app data stays correct. | 1. I can add, edit and deactivate each item. 2. Changes show up in the farmer's choices. | Medium | F11 |
| US13 | As the system, I want to fetch prices and weather from the external services so that data stays current. | 1. A stub returns sample data in the agreed format. 2. If a service is down, the last known data is shown with its time. | High | F12 |
