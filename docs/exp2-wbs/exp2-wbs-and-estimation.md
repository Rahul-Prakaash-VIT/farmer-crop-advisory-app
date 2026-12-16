# Part 2: Experiment 2, Work Breakdown Structure and Estimation

**Name :** Rahul Prakaash V\
**Reg. No :** 24BCE0135\
**Course :** BCSE301P Software Engineering Lab\
**Faculty :** Prof Anil Kumar K, SCOPE, VIT Vellore\
**Experiment :** 2 of 10, Work breakdown structure and estimation (lab sessions 2 and 3)\
**Date :** 16-12-2026

## 12. Aim, tools and what I carry over from Part 1

**Aim.** To break the Farmer Crop Advisory and Market Price App into pieces small enough that I can estimate each one honestly, look at those same pieces through four different lenses, and turn the estimates into a dated plan that tells me whether one person can actually finish this in a semester.

| Tool | What I used it for | Version |
|---|---|---|
| ProjectLibre | Tasks, dependencies, milestones, Gantt chart, network diagram, baseline | 1.9.8 |
| LibreOffice Calc or Excel | COCOMO and PERT calculation sheet | Excel 2019 (16.0.10417.20251) |
| Excalidraw | The four WBS views (Figures 2.1 to 2.4), used in place of draw.io because I wanted them to look like quick sketches | Web app (excalidraw.com) |
| Git and GitHub | Committing `docs/exp2-wbs/` and tagging `exp2-final` | 2.49.0 |

**Inputs from Part 1.** Everything in this experiment starts from decisions I already made in Experiment 1:

- the fixed feature list F1 to F12, which every work package below points back to
- the six actors, three human and three external systems
- the semester scope, with the marketplace, payments and trader accounts kept out
- the process model, which is Scrum for one person, in one-week sprints, starting with a prototyping Sprint 0
- the 13 user stories in the Part 1 appendix

If a work package here cannot be traced to one of those, it does not belong in the WBS.

## 13. Brief theory

A work breakdown structure is a family tree of the work. The top box is the whole project, each level below splits its parent into smaller deliverables, and the leaves are work packages: pieces that one person owns, that can be estimated with some confidence, and that take roughly 8 to 80 hours. The rule that holds the tree together is the 100% rule: the children of any box must add up to all of that box's work and nothing extra. A missing child means work I will forget to plan for, and an extra child means scope that nobody asked for.

The same work packages can be grouped in different ways. A product-based WBS groups them by what gets built. A process-based WBS groups them by life-cycle phase. A geographic WBS groups them by where the work happens, and a role-based WBS groups them by who is responsible. The packages stay the same in every view, and only the grouping changes.

Estimation then comes from two directions. Basic COCOMO works top-down: it guesses the size of the finished code and converts that into effort, duration and team size using formulas fitted to historical projects. Three-point (PERT) estimation works bottom-up: for each work package I give an optimistic, a most likely and a pessimistic duration, and the weighted average Te = (O + 4M + P) ÷ 6 becomes the planning figure, with σ = (P − O) ÷ 6 as a measure of how unsure I am. Comparing the two is more useful than trusting either one on its own.

## 14. Product-based WBS

I built this view first, because it follows the architecture I will actually code. I drew all four views in Excalidraw, and the editable `.excalidraw` files sit next to the images in `docs/exp2-wbs/`, so I can reopen and change them when the WBS changes. In every view, the diamond is the whole project (level 0), the square boxes are the level-1 elements, and the circles are the work packages. Each level-1 box is a deliverable tied to one or two features, and level 9 holds the work that belongs to no single feature but still has to be done: Sprint 0, the design documents, testing, ceremonies and deployment.

**Figure 2.1: Product-based WBS, 9 deliverables and 22 work packages**

![Figure 2.1: Product-based WBS](images/exp2-wbs-product.png){width=100%}

**Checking the 100% rule.** I checked the rule at two levels. At level 2, I asked of every deliverable "if all of its packages were done, would anything be left?". That question is what added 9.4 (ceremonies) and 9.5 (deployment). Without them the tree looked complete but quietly left out about 30 hours of real work. At level 1, the hours below must add up to the whole project, and they do:

| Level 1 deliverable | Work packages | Hours | Share of total |
|---|---|---|---|
| 1 Accounts and profiles (F1, F2) | 1.1, 1.2 | 34.0 | 9.2% |
| 2 Advisories (F4, F5) | 2.1, 2.2, 2.3 | 44.7 | 12.1% |
| 3 Market prices and alerts (F6, F7) | 3.1, 3.2 | 30.7 | 8.3% |
| 4 Farmer questions to experts (F8) | 4.1, 4.2 | 21.3 | 5.8% |
| 5 Language and low-bandwidth layer (F3, F10) | 5.1, 5.2 | 35.3 | 9.6% |
| 6 Notifications and SMS (F9) | 6.1, 6.2 | 26.7 | 7.2% |
| 7 Administration (F11) | 7.1, 7.2 | 21.3 | 5.8% |
| 8 External data integration (F12) | 8.1, 8.2 | 37.3 | 10.1% |
| 9 Project management, documents and release (All) | 9.1, 9.2, 9.3, 9.4, 9.5 | 118.0 | 31.9% |
| **0 Whole system** | **22 packages** | **369.3** | **100%** |

Every package sits between 8 and 80 hours, which is the size the manual asks for. The smallest are 4.1, 6.2 and 7.2 at 8.7 hours each, and the largest is 9.2, the design documents, at 45.3 hours. I treat one plan day as about 4 hours of focused work, since this project shares my week with other courses.

## 15. The same work through three other lenses

### 15.1 Process-based view

**Figure 2.2: Process-based WBS**

![Figure 2.2: Process-based WBS](images/exp2-wbs-process.png){width=100%}

| Level 1 element | Work packages | Hours | Share |
|---|---|---|---|
| 1 Project management | 9.4 | 16.7 | 5% |
| 2 Requirements | 9.1 | 17.3 | 5% |
| 3 Design | 5.1, 9.2 | 58.7 | 16% |
| 4 Implementation | 1.1, 1.2, 2.1, 2.2, 2.3, 3.1, 3.2, 4.1, 4.2, 5.2, 6.1, 6.2, 7.1, 7.2, 8.1, 8.2 | 238.0 | 64% |
| 5 Testing | 9.3 | 25.3 | 7% |
| 6 Deployment | 9.5 | 13.3 | 4% |
| **Total** | **22** | **369.3** | **100%** |

This view shows something the product view hides: almost two thirds of my hours are implementation. That fits a backend-focused project, but it also warns me that the requirements and design boxes are thin. If Sprint 0 is rushed, the 238 hours of implementation will be built on guesses.

### 15.2 Geographic view

The manual suggests imagining a team split across two cities. I work alone, so for me "where" means the places where different parts of the work can actually be done:

- **VIT Vellore campus:** most coding and documents, plus reviews with the classmates who stand in for farmers and experts.
- **Off-campus: home and a low-signal area.** Some work cannot be tested properly on campus Wi-Fi. The text-first pages (5.2), the Tamil SMS templates (6.2) and system testing (9.3) need a real weak mobile network and a basic phone, which is the network Selvi actually has.
- **Cloud and external services:** the adapters for the market data, weather and SMS services, and the deployment itself, which run on infrastructure I do not own.

**Figure 2.3: Geographic WBS**

![Figure 2.3: Geographic WBS](images/exp2-wbs-geographic.png){width=100%}

| Level 1 element | Work packages | Hours | Share |
|---|---|---|---|
| 1 VIT Vellore campus | 1.1, 1.2, 2.1, 2.2, 2.3, 3.1, 3.2, 4.1, 4.2, 5.1, 7.1, 7.2, 9.1, 9.2, 9.4 | 244.7 | 66% |
| 2 Off-campus: home and a low-signal area | 5.2, 6.2, 9.3 | 56.0 | 15% |
| 3 Cloud and external services | 6.1, 8.1, 8.2, 9.5 | 68.7 | 19% |
| **Total** | **22** | **369.3** | **100%** |

The useful part is the off-campus 15%. Those 56 hours cannot happen during a normal week in the hostel, so I plan them for weekends and the semester break rather than finding out in April that I never tested on 2G.

### 15.3 Role-based view

In a team, this view answers "who is accountable for what". For me it answers a different question: how my own time splits across the hats I wear.

**Figure 2.4: Role-based WBS**

![Figure 2.4: Role-based WBS](images/exp2-wbs-role.png){width=100%}

| Level 1 element | Work packages | Hours | Share |
|---|---|---|---|
| 1 Product owner | 6.2, 9.1 | 26.0 | 7% |
| 2 Scrum master | 9.4 | 16.7 | 5% |
| 3 Architect | 5.1, 9.2 | 58.7 | 16% |
| 4 Backend developer | 1.1, 1.2, 2.1, 2.2, 2.3, 3.1, 3.2, 4.1, 4.2, 5.2, 6.1, 7.1, 7.2, 8.1, 8.2 | 229.3 | 62% |
| 5 Tester | 9.3 | 25.3 | 7% |
| 6 DevOps | 9.5 | 13.3 | 4% |
| **Total** | **22** | **369.3** | **100%** |

Backend developer takes 62% of the hours, which matches what I said in Part 1 about the backend being my focus. Tester gets only about 25 hours on its own package, and that is honest only because each feature package also includes its own unit tests. If I ever cut corners, it will be inside the backend packages, so that is where my next-day self-review from Part 1 matters most.

## 16. WBS dictionary

These six entries cover the packages that are either on the critical path or carry the most risk.

| ID | Description | Deliverable | Owner (hat) | Acceptance criterion |
|---|---|---|---|---|
| 9.1 | Sprint 0: rough screens for prices, an advisory and "ask an expert", sample SMS texts, a draft API contract and a draft schema | Mock-ups (thrown away), `docs/api/openapi.yaml`, schema draft | Rahul (Product owner) | At least two stand-in users have reacted to the mock-ups, and every endpoint used by US1 to US13 appears in the contract |
| 1.1 | Phone-number registration with a one-time code, login, and the farmer, expert and admin roles | Registration and login endpoints with tests | Rahul (Backend developer) | A new farmer can register and log in, and a wrong password gives a clear error (US1) |
| 2.1 | Experts write an advisory for a crop and region, with one version per language | Advisory draft endpoints, translation rows | Rahul (Backend developer) | A draft can be saved in English and Tamil and is never visible to farmers (US4) |
| 3.2 | Checks every new price against each farmer's limit and raises an alert | Alert engine with boundary tests | Rahul (Backend developer) | An alert fires exactly once when a price crosses the limit, not again for the same price (US8) |
| 6.2 | Short alert and advisory texts that fit one SMS in a regional script | Template set and a length check | Rahul (Product owner) | Every template fits 70 Unicode characters and reads correctly in Tamil (US10) |
| 8.1 | Adapter for the market price feed, with a stub for development and a cache for outages | Adapter, stub and cache with tests | Rahul (Backend developer) | If the feed is down, the last known prices are shown with their time (US13) |

## 17. Size and effort with Basic COCOMO

I used organic mode, because this is a small, familiar kind of system built by a tiny team with flexible requirements. To estimate the size, I went through the product WBS deliverable by deliverable rather than picking one round number for the whole app.

| Component | Estimated lines of code | What drives the size |
|---|---|---|
| Accounts and profiles | 550 | OTP flow, three roles, profile with crops and region |
| Advisories | 800 | Draft, review and publish states, one row per language, weather on the feed |
| Market prices and alerts | 700 | Filtered price queries and the limit check that must fire only once |
| Farmer questions to experts | 350 | Two simple flows, ask and answer |
| Language and low-bandwidth layer | 600 | Fallback rules, trimmed responses, cache headers, text-first pages |
| Notifications and SMS | 400 | Gateway adapter, delivery status, retries, 70-character templates |
| Administration | 450 | Create, edit and deactivate for five master lists |
| External data integration | 550 | Two adapters, a stub and a cache for each feed |
| Deployment scripts and configuration | 200 | CI workflow, environment settings |
| **Total** | **4,600** (4.6 KLOC) | Tests not counted, as COCOMO counts delivered code |

With KLOC = 4.6:

- **Effort:** E = 2.4 × 4.6^1.05 = 2.4 × 4.965 ≈ **11.92 person-months**
- **Duration:** D = 2.5 × 11.92^0.38 = 2.5 × 2.564 ≈ **6.41 months**
- **Average staff:** 11.92 ÷ 6.41 ≈ **1.86 people**
- **Cost:** I assume ₹40,000 per person-month, a rough figure for an entry-level developer, so the cost is 11.92 × ₹40,000 ≈ **₹4.77 lakh**

**Why I do not believe COCOMO here, and what I learnt from that.** COCOMO says this app needs almost two people for six and a half months. My bottom-up PERT total in Section 18 is 369 hours, which is about 2.43 person-months at 152 working hours per month, or about ₹0.97 lakh at the same rate. That is a gap of nearly five times. Working the formula backwards, 2.43 person-months corresponds to only about 1 KLOC in COCOMO's eyes. So either I am wildly optimistic, or COCOMO's built-in productivity is far below what I will get for this kind of project. I think it is mostly the second:

- COCOMO was fitted to industrial projects from around 1980, with their formal reviews, hand-overs and full documentation.
- My code reuses a modern web framework, and none of that framework code is in my 4.6 KLOC.
- I am not counting the hours a company would spend on meetings and coordination.

I still keep the COCOMO figure, because it is the honest answer to "what would this cost as a real product built by a small company?". For my own semester, I plan with the bottom-up numbers.

## 18. Three-point (PERT) estimates

All durations are in plan days of about 4 hours. Where a package depends on something outside my control, I made the pessimistic value much wider than the optimistic one.

| ID | Work package | O | M | P | Te (days) | σ (days) | Hours |
|---|---|---|---|---|---|---|---|
| 1.1 | Registration and OTP login | 3 | 5 | 9 | 5.33 | 1.00 | 21.3 |
| 1.2 | Crop and region profile | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 2.1 | Advisory drafts in two languages | 3 | 4 | 8 | 4.50 | 0.83 | 18.0 |
| 2.2 | Review and publish workflow | 2 | 3 | 6 | 3.33 | 0.67 | 13.3 |
| 2.3 | Advisory feed with weather | 2 | 3 | 6 | 3.33 | 0.67 | 13.3 |
| 3.1 | Price viewing API | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 3.2 | Price alert engine | 3 | 4 | 8 | 4.50 | 0.83 | 18.0 |
| 4.1 | Ask a question | 1 | 2 | 4 | 2.17 | 0.50 | 8.7 |
| 4.2 | Expert answer queue | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 5.1 | Translation store and English fallback | 2 | 3 | 6 | 3.33 | 0.67 | 13.3 |
| 5.2 | Lean responses, caching and text-first pages | 3 | 5 | 10 | 5.50 | 1.17 | 22.0 |
| 6.1 | SMS gateway adapter and delivery status | 2 | 4 | 9 | 4.50 | 1.17 | 18.0 |
| 6.2 | SMS templates within 70 Unicode characters | 1 | 2 | 4 | 2.17 | 0.50 | 8.7 |
| 7.1 | Users and roles | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 7.2 | Crops, regions and languages lists | 1 | 2 | 4 | 2.17 | 0.50 | 8.7 |
| 8.1 | Market data adapter with stub and cache | 3 | 5 | 12 | 5.83 | 1.50 | 23.3 |
| 8.2 | Weather adapter | 2 | 3 | 7 | 3.50 | 0.83 | 14.0 |
| 9.1 | Sprint 0: mock-ups, API contract, schema draft | 3 | 4 | 7 | 4.33 | 0.67 | 17.3 |
| 9.2 | Design documents for Exp 2 to 8 and 10 | 8 | 11 | 16 | 11.33 | 1.33 | 45.3 |
| 9.3 | Test plan and system testing (Exp 9) | 4 | 6 | 10 | 6.33 | 1.00 | 25.3 |
| 9.4 | Sprint planning, reviews, retros and logs | 3 | 4 | 6 | 4.17 | 0.50 | 16.7 |
| 9.5 | Cloud deployment, CI and release tags | 2 | 3 | 6 | 3.33 | 0.67 | 13.3 |
| | **Total** | | | | **92.33** | **3.88** (√ of summed variances) | **369.3** |

A few rows are worth explaining:

- **8.1 Market data adapter (O 3, M 5, P 12).** This has the widest spread. If the price feed is clean, it is a quick job. If it changes format or goes offline, I am writing the stub and the cache under pressure. The long tail pulls Te up to 5.83 days, almost a day above the most likely value.
- **6.1 SMS gateway (O 2, M 4, P 9).** Getting the first test message delivered to a real phone is the uncertain part, not the code.
- **9.2 Design documents (O 8, M 11, P 16).** This is the largest package, because it covers seven experiments' worth of diagrams. Its spread is narrow in relative terms, because I control all of it.

**How likely am I to finish on time?** If I add up all 22 packages, as a solo developer must, the expected total is 92.33 plan days with σ ≈ 3.88 days. That σ comes from adding the variances and taking the square root, not from adding the σ values directly. With a target of 95 plan days:

z = (95 − 92.33) ÷ 3.88 ≈ 0.69, which gives about a **75%** chance of finishing in time.

Pushing the target to 100 plan days raises that to about 98%. A 75% chance is good, but not comfortable, and it is the reason the last sprint review in my plan sits after the expected finish rather than on it.

## 19. Calculation sheet layout

The sheet has the COCOMO block at the top left, the lines-of-code breakdown beside it, and the PERT table underneath.

| Cell(s) | Content |
|---|---|
| A1, A2 | My name and register number, then the sheet title |
| D5 to E13 | The nine components and their estimated lines of code |
| B5 | `=SUM(E5:E13)/1000` (KLOC) |
| B6 | `=2.4*B5^1.05` (effort, person-months) |
| B7 | `=2.5*B6^0.38` (duration, months) |
| B8 | `=B6/B7` (average staff) |
| B9, B10 | `40000`, then `=B6*B9` (COCOMO cost) |
| B11, B12, B13 | `152` hours per person-month, `=H39/B11` (bottom-up person-months), `=B12*B9` (bottom-up cost) |
| B14 | `4` hours per plan day |
| A16 to I16 | Headers: ID, Work package, O, M, P, Te, Sigma, Hours, Variance |
| Row 17, then filled down to row 38 | `=(C17+4*D17+E17)/6`, `=(E17-C17)/6`, `=F17*$B$14`, `=G17^2` |
| Row 39 | `=SUM(F17:F38)`, `=SQRT(I39)`, `=SUM(H17:H38)`, `=SUM(I17:I38)` |
| B41 to B43 | Target `95`, z `=(B41-F39)/G39`, chance `=NORMSDIST(B42)` |

When everything is entered correctly, the sheet shows:

- KLOC 4.6, effort 11.92, duration 6.41 and staff 1.86
- COCOMO cost ₹4,76,614
- bottom-up effort 2.43 person-months, costing ₹97,193
- Te total 92.33, sigma 3.88 and 369.33 hours
- z 0.69 and a chance of 75%

The same sheet as a CSV file, ready to import (in Calc, tick "Evaluate formulas"):

```csv
"Name: Rahul Prakaash V, Reg No: 24BCE0135",,,,,,,,
"BCSE301P Exp 2: COCOMO and PERT sheet, Farmer Crop Advisory and Market Price App",,,,,,,,
,,,,,,,,
Basic COCOMO (organic mode),,,Component,Estimated LOC,,,,
KLOC,=SUM(E5:E13)/1000,,Accounts and profiles,550,,,,
Effort E (person-months),=2.4*B5^1.05,,Advisories,800,,,,
Duration D (months),=2.5*B6^0.38,,Market prices and alerts,700,,,,
Average staff,=B6/B7,,Farmer questions to experts,350,,,,
Assumed cost per person-month (Rs),40000,,Language and low-bandwidth layer,600,,,,
COCOMO cost (Rs),=B6*B9,,Notifications and SMS,400,,,,
Hours per person-month,152,,Administration,450,,,,
Bottom-up effort (person-months),=H39/B11,,External data integration,550,,,,
Bottom-up cost (Rs),=B12*B9,,Deployment scripts and configuration,200,,,,
Hours per plan day,4,,Total LOC,=SUM(E5:E13),,,,
,,,,,,,,
ID,Work package,O (days),M (days),P (days),Te (days),Sigma (days),Hours,Variance
1.1,Registration and OTP login,3,5,9,=(C17+4*D17+E17)/6,=(E17-C17)/6,=F17*$B$14,=G17^2
1.2,Crop and region profile,2,3,5,=(C18+4*D18+E18)/6,=(E18-C18)/6,=F18*$B$14,=G18^2
2.1,Advisory drafts in two languages,3,4,8,=(C19+4*D19+E19)/6,=(E19-C19)/6,=F19*$B$14,=G19^2
2.2,Review and publish workflow,2,3,6,=(C20+4*D20+E20)/6,=(E20-C20)/6,=F20*$B$14,=G20^2
2.3,Advisory feed with weather,2,3,6,=(C21+4*D21+E21)/6,=(E21-C21)/6,=F21*$B$14,=G21^2
3.1,Price viewing API,2,3,5,=(C22+4*D22+E22)/6,=(E22-C22)/6,=F22*$B$14,=G22^2
3.2,Price alert engine,3,4,8,=(C23+4*D23+E23)/6,=(E23-C23)/6,=F23*$B$14,=G23^2
4.1,Ask a question,1,2,4,=(C24+4*D24+E24)/6,=(E24-C24)/6,=F24*$B$14,=G24^2
4.2,Expert answer queue,2,3,5,=(C25+4*D25+E25)/6,=(E25-C25)/6,=F25*$B$14,=G25^2
5.1,Translation store and English fallback,2,3,6,=(C26+4*D26+E26)/6,=(E26-C26)/6,=F26*$B$14,=G26^2
5.2,"Lean responses, caching and text-first pages",3,5,10,=(C27+4*D27+E27)/6,=(E27-C27)/6,=F27*$B$14,=G27^2
6.1,SMS gateway adapter and delivery status,2,4,9,=(C28+4*D28+E28)/6,=(E28-C28)/6,=F28*$B$14,=G28^2
6.2,SMS templates within 70 Unicode characters,1,2,4,=(C29+4*D29+E29)/6,=(E29-C29)/6,=F29*$B$14,=G29^2
7.1,Users and roles,2,3,5,=(C30+4*D30+E30)/6,=(E30-C30)/6,=F30*$B$14,=G30^2
7.2,"Crops, regions and languages lists",1,2,4,=(C31+4*D31+E31)/6,=(E31-C31)/6,=F31*$B$14,=G31^2
8.1,Market data adapter with stub and cache,3,5,12,=(C32+4*D32+E32)/6,=(E32-C32)/6,=F32*$B$14,=G32^2
8.2,Weather adapter,2,3,7,=(C33+4*D33+E33)/6,=(E33-C33)/6,=F33*$B$14,=G33^2
9.1,"Sprint 0: mock-ups, API contract, schema draft",3,4,7,=(C34+4*D34+E34)/6,=(E34-C34)/6,=F34*$B$14,=G34^2
9.2,Design documents for Exp 2 to 8 and 10,8,11,16,=(C35+4*D35+E35)/6,=(E35-C35)/6,=F35*$B$14,=G35^2
9.3,Test plan and system testing (Exp 9),4,6,10,=(C36+4*D36+E36)/6,=(E36-C36)/6,=F36*$B$14,=G36^2
9.4,"Sprint planning, reviews, retros and logs",3,4,6,=(C37+4*D37+E37)/6,=(E37-C37)/6,=F37*$B$14,=G37^2
9.5,"Cloud deployment, CI and release tags",2,3,6,=(C38+4*D38+E38)/6,=(E38-C38)/6,=F38*$B$14,=G38^2
Total,,,,,=SUM(F17:F38),=SQRT(I39),=SUM(H17:H38),=SUM(I17:I38)
,,,,,,,,
Target finish (plan days),95,,,,,,,
z value,=(B41-F39)/G39,,,,,,,
Chance of finishing by the target,=NORMSDIST(B42),,,,,,,
,,,,,,,,
```

## 20. Schedule in ProjectLibre

### 20.1 Project settings

- **Start date:** Monday 14 December 2026, the week Sprint 0 runs, as planned in Part 1.
- **Calendar:** standard, Monday to Friday. I mark any holidays I take off as non-working days.
- **Durations:** the Te values rounded to one decimal place. One plan day stands for about 4 focused hours, so I read the resource histogram as "busy or free", not as an exact hour count.
- **Resource:** one person, Rahul Prakaash V, assigned at 100% to every task.

### 20.2 Tasks, dependencies and indentation

I typed the rows in this order so that the row numbers match the predecessor column. Level-1 rows become summary tasks once their packages are indented under them. The logical links are the real finish-to-start dependencies between packages.

| Row | Task name (indent level) | Duration | Logical predecessors (rows) | Extra link for levelling (row) |
|---|---|---|---|---|
| 1 | **1 Accounts and profiles** (level 1, summary) | auto | | |
| 2 | 1.1 Registration and OTP login (level 2) | 5.3d | 27 | already linked |
| 3 | 1.2 Crop and region profile (level 2) | 3.2d | 2, 22 | 21 |
| 4 | **2 Advisories** (level 1, summary) | auto | | |
| 5 | 2.1 Advisory drafts in two languages (level 2) | 4.5d | 15, 21 | 19 |
| 6 | 2.2 Review and publish workflow (level 2) | 3.3d | 5 | 10 |
| 7 | 2.3 Advisory feed with weather (level 2) | 3.3d | 6, 25, 3 | already linked |
| 8 | **3 Market prices and alerts** (level 1, summary) | auto | | |
| 9 | 3.1 Price viewing API (level 2) | 3.2d | 24, 3 | 12 |
| 10 | 3.2 Price alert engine (level 2) | 4.5d | 9, 19 | 13 |
| 11 | **4 Farmer questions to experts** (level 1, summary) | auto | | |
| 12 | 4.1 Ask a question (level 2) | 2.2d | 3 | 5 |
| 13 | 4.2 Expert answer queue (level 2) | 3.2d | 12, 21 | 9 |
| 14 | **5 Language and low-bandwidth layer** (level 1, summary) | auto | | |
| 15 | 5.1 Translation store and English fallback (level 2) | 3.3d | 22 | 18 |
| 16 | 5.2 Lean responses, caching and text-first pages (level 2) | 5.5d | 7, 9, 13 | already linked |
| 17 | **6 Notifications and SMS** (level 1, summary) | auto | | |
| 18 | 6.1 SMS gateway adapter and delivery status (level 2) | 4.5d | 27 | 28 |
| 19 | 6.2 SMS templates within 70 Unicode characters (level 2) | 2.2d | 18, 15 | 3 |
| 20 | **7 Administration** (level 1, summary) | auto | | |
| 21 | 7.1 Users and roles (level 2) | 3.2d | 2 | 15 |
| 22 | 7.2 Crops, regions and languages lists (level 2) | 2.2d | 27 | 2 |
| 23 | **8 External data integration** (level 1, summary) | auto | | |
| 24 | 8.1 Market data adapter with stub and cache (level 2) | 5.8d | 27 | 22 |
| 25 | 8.2 Weather adapter (level 2) | 3.5d | 27 | 24 |
| 26 | **9 Project management, documents and release** (level 1, summary) | auto | | |
| 27 | 9.1 Sprint 0: mock-ups, API contract, schema draft (level 2) | 4.3d | (none) | (first) |
| 28 | 9.2 Design documents for Exp 2 to 8 and 10 (level 2) | 11.3d | 27 | 25 |
| 29 | 9.3 Test plan and system testing (Exp 9) (level 2) | 6.3d | 10, 16, 28 | already linked |
| 30 | 9.4 Sprint planning, reviews, retros and logs (level 2) | 4.2d | (none) | 31 |
| 31 | 9.5 Cloud deployment, CI and release tags (level 2) | 3.3d | 29 | already linked |

### 20.3 Sprint review milestones

One-week sprints means a review every Friday. Two Fridays fall on holidays, so those reviews move to the Thursday before.

| Row | Milestone (duration 0) | Date |
|---|---|---|
| 32 | Sprint 0 review | Fri 18 Dec 2026 |
| 33 | Sprint 1 review | Thu 24 Dec 2026 (moved from Christmas) |
| 34 | Sprint 2 review | Thu 31 Dec 2026 (moved from New Year's Day) |
| 35 | Sprint 3 review | Fri 8 Jan 2027 |
| 36 | Sprint 4 review | Fri 15 Jan 2027 |
| 37 | Sprint 5 review | Fri 22 Jan 2027 |
| 38 | Sprint 6 review | Fri 29 Jan 2027 |
| 39 | Sprint 7 review | Fri 5 Feb 2027 |
| 40 | Sprint 8 review | Fri 12 Feb 2027 |
| 41 | Sprint 9 review | Fri 19 Feb 2027 |
| 42 | Sprint 10 review | Fri 26 Feb 2027 |
| 43 | Sprint 11 review | Fri 5 Mar 2027 |
| 44 | Sprint 12 review | Fri 12 Mar 2027 |
| 45 | Sprint 13 review | Fri 19 Mar 2027 |
| 46 | Sprint 14 review | Fri 26 Mar 2027 |
| 47 | Sprint 15 review | Fri 2 Apr 2027 |
| 48 | Sprint 16 review | Fri 9 Apr 2027 |
| 49 | Sprint 17 review | Fri 16 Apr 2027 |
| 50 | Sprint 18 review | Fri 23 Apr 2027 |

In the logical plan (exp2-plan-logical.xml), which I used for Figures 2.7 and 2.9, I kept only the reviews up to Sprint 6 (Fri 29 Jan 2027). Later reviews would push the project end past the last task, give every task slack, and stop ProjectLibre from showing a critical path. The levelled plan keeps all 19 reviews.

### 20.4 Critical path

With only the logical links in place, as if I had unlimited helpers, the network looks like this:

| ID | Work package | Depends on | Duration | Earliest start | Earliest finish | Slack |
|---|---|---|---|---|---|---|
| 9.1 | **Sprint 0: mock-ups, API contract, schema draft** | Start | 4.3 | 0.0 | 4.3 | 0 (critical) |
| 9.4 | Sprint planning, reviews, retros and logs | Start | 4.2 | 0.0 | 4.2 | 34.8 |
| 1.1 | **Registration and OTP login** | 9.1 | 5.3 | 4.3 | 9.6 | 0 (critical) |
| 7.2 | Crops, regions and languages lists | 9.1 | 2.2 | 4.3 | 6.5 | 3.0 |
| 8.1 | Market data adapter with stub and cache | 9.1 | 5.8 | 4.3 | 10.1 | 10.6 |
| 8.2 | Weather adapter | 9.1 | 3.5 | 4.3 | 7.8 | 12.8 |
| 9.2 | Design documents for Exp 2 to 8 and 10 | 9.1 | 11.3 | 4.3 | 15.6 | 13.8 |
| 6.1 | SMS gateway adapter and delivery status | 9.1 | 4.5 | 4.3 | 8.8 | 13.9 |
| 5.1 | Translation store and English fallback | 7.2 | 3.3 | 6.5 | 9.8 | 3.0 |
| 7.1 | **Users and roles** | 1.1 | 3.2 | 9.6 | 12.8 | 0 (critical) |
| 1.2 | Crop and region profile | 1.1, 7.2 | 3.2 | 9.6 | 12.8 | 5.7 |
| 6.2 | SMS templates within 70 Unicode characters | 6.1, 5.1 | 2.2 | 9.8 | 12.0 | 12.9 |
| 2.1 | **Advisory drafts in two languages** | 5.1, 7.1 | 4.5 | 12.8 | 17.3 | 0 (critical) |
| 4.1 | Ask a question | 1.2 | 2.2 | 12.8 | 15.0 | 5.7 |
| 3.1 | Price viewing API | 8.1, 1.2 | 3.2 | 12.8 | 16.0 | 7.9 |
| 4.2 | Expert answer queue | 4.1, 7.1 | 3.2 | 15.0 | 18.2 | 5.7 |
| 3.2 | Price alert engine | 3.1, 6.2 | 4.5 | 16.0 | 20.5 | 8.9 |
| 2.2 | **Review and publish workflow** | 2.1 | 3.3 | 17.3 | 20.6 | 0 (critical) |
| 2.3 | **Advisory feed with weather** | 2.2, 8.2, 1.2 | 3.3 | 20.6 | 23.9 | 0 (critical) |
| 5.2 | **Lean responses, caching and text-first pages** | 2.3, 3.1, 4.2 | 5.5 | 23.9 | 29.4 | 0 (critical) |
| 9.3 | **Test plan and system testing (Exp 9)** | 3.2, 5.2, 9.2 | 6.3 | 29.4 | 35.7 | 0 (critical) |
| 9.5 | **Cloud deployment, CI and release tags** | 9.3 | 3.3 | 35.7 | 39.0 | 0 (critical) |

The critical path is **9.1 → 1.1 → 7.1 → 2.1 → 2.2 → 2.3 → 5.2 → 9.3 → 9.5**, which comes to 39.0 plan days and would finish on Thu 4 Feb 2027. It runs straight through the advisory chain: an advisory cannot be drafted until users, roles and the translation store exist, and the low-bandwidth work (5.2) has to wait for the screens it slims down. If any of those packages slips, the whole project slips by the same amount. Market prices, SMS and the design documents all have slack.

ProjectLibre did not apply the two links out of 1.1 (to 1.2 and 7.1) when it scheduled the imported plan, so I pinned 1.2 and 7.1 with a Start No Earlier Than date of Fri 25 Dec 2026, 1:48 pm, the moment 1.1 finishes. All dates then match the table above, but ProjectLibre colours the chain red only from 7.1 onwards (Figures 2.7 and 2.9), because in its view 9.1 and 1.1 no longer drive 7.1.

### 20.5 Resources and levelling

The logical plan has several packages running side by side in the week after Sprint 0, for example 7.2, 8.1, 8.2, 6.1 and 9.2. That is fine for a team, but every one of them is assigned to me, so the resource histogram shows me booked at several hundred percent. I did not rely on automatic levelling. I levelled by hand, which also forced me to decide the order of work myself. I added one extra finish-to-start link from each task to the one before it, following the order of earliest start with critical tasks first:

9.1 → 1.1 → 7.2 → 8.1 → 8.2 → 9.2 → 6.1 → 5.1 → 7.1 → 1.2 → 6.2 → 2.1 → 4.1 → 3.1 → 4.2 → 3.2 → 2.2 → 2.3 → 5.2 → 9.3 → 9.5 → 9.4

The ceremonies package 9.4 goes last. In reality it is spread as an hour or so every week, so in the plan it works as a small buffer at the end. After levelling, the histogram stays at 100% throughout, and the plan totals 92.3 plan days, finishing on **Wed 21 Apr 2027**.

For the same reason as in Section 20.4, I also gave every package a Start No Earlier Than date in this order, so ProjectLibre keeps the levelled sequence. Figure 2.8 shows the result.

That gap, from 4 February to 21 April, is the clearest lesson of this experiment. For a solo developer, the real critical path is not a chain of tasks, it is me. Speeding up any single package by a day moves the finish date by a day, whether or not it is on the logical critical path. Only cutting scope or finding a second person would change that.

### 20.6 Baseline and export

After levelling I saved the baseline, so I can compare it with what actually happens in later sprints. I exported the Gantt chart as a PDF and committed `exp2-plan.pod` to `docs/exp2-wbs/`.

## 21. Consistency check against Part 1

Every user story in the Part 1 appendix lands in at least one work package, so nothing promised in the backlog is missing from the plan.

| User story | Work package(s) | Feature |
|---|---|---|
| US1 Register and log in | 1.1 | F1 |
| US2 Choose crops and region | 1.2 | F2 |
| US3 Switch app language | 5.1 | F3 |
| US4 Write an advisory | 2.1 | F4 |
| US5 Review and publish | 2.2 | F4 |
| US6 Read advisories with weather | 2.3 | F5 |
| US7 Check market prices | 3.1 | F6 |
| US8 Set a price alert | 3.2 | F7 |
| US9 Ask an expert | 4.1, 4.2 | F8 |
| US10 Alerts by SMS | 6.1, 6.2 | F9 |
| US11 Low-bandwidth mode | 5.2 | F10 |
| US12 Manage users and master lists | 7.1, 7.2 | F11 |
| US13 Fetch prices and weather | 8.1, 8.2 | F12 |

**What matches.** Each feature from F1 to F12 has its own deliverable, and none of the out-of-scope items appear anywhere in the tree. Sprint 0 (9.1) contains exactly the four things I listed in Part 1, Section 7.6: mock-ups, the API contract, the schema draft and the stubbed price API, the last of which sits inside 8.1. The weekly milestones match one-week sprints, and the ceremonies from Part 1 have their own package (9.4).

**What changed, and why.**

- **More sprints than first planned.** The Part 1 sprint plan stopped at Sprint 8, the week of Exp 10, because it only mapped sprints to experiments. The estimate shows the build itself needs about 19 weekly sprints (Sprint 0 to Sprint 18). So sprints after Exp 10 continue with build work and no new experiment, until the end of April.
- **Building the code is now a commitment.** In Part 1 I wrote "backend code, if built". This plan treats building the backend as definite, because estimating it showed it fits in the semester, though only just.
- **The geographic view uses places, not team locations.** I work alone, so the view is built on where work can physically be done, as explained in Section 15.2.

## 22. Results

Figures 2.1 to 2.4 are in Sections 14 and 15. The screenshots below must each show my name and register number, with a Notepad window reading "Rahul Prakaash V, 24BCE0135" visible on screen, and the sheet also carries my details in cell A1.

**Figure 2.5: COCOMO and PERT calculation sheet, showing values**

![Figure 2.5: Calculation sheet with values](images/exp2-sheet-values.png)

Shows effort 11.92, duration 6.41, staff 1.86, Te total 92.33, σ 3.88 and the 75% chance, with my name and reg no. visible.

**Figure 2.6: Calculation sheet showing the formulas**

![Figure 2.6: Calculation sheet in formula view](images/exp2-sheet-formulas.png)

Shows the COCOMO, Te, σ and NORMSDIST formulas, with my name and reg no. visible.

**Figure 2.7: ProjectLibre Gantt chart with the critical path**

![Figure 2.7: Gantt chart](images/exp2-gantt.png)

Shows indented tasks, sprint review milestones and the critical path in red, with my name and reg no. visible.

**Figure 2.8: Resource histogram after levelling**

![Figure 2.8: Resource histogram](images/exp2-resource.png)

Shows my allocation staying at or below 100%, with my name and reg no. visible.

**Figure 2.9: Network diagram**

![Figure 2.9: Network diagram](images/exp2-network.png)

![Figure 2.9 (continued): Network diagram](images/exp2-network-2.png)

Shows the dependency network with the critical tasks highlighted, with my name and reg no. visible.

**Figure 2.10: Repository tag exp2-final**

![Figure 2.10: Tag exp2-final](images/exp2-tag.png)

Placeholder: `docs/exp2-wbs/images/exp2-tag.png`. Shows the tag `exp2-final` on the Tags page, with my name and reg no. visible.

**Repository link :** `[REPO-URL]`\
**Tag :** `exp2-final`\
**Commit :** `[COMMIT-HASH]`

**Result.** I broke the app into 9 deliverables and 22 work packages that satisfy the 100% rule, and viewed them by product, process, place and role. I estimated the whole system at 11.92 person-months with Basic COCOMO and at 369 hours bottom-up with PERT, and I explained the gap between the two. I then scheduled the work in ProjectLibre. The logical critical path runs through the advisory chain and would finish in early February. Because one person does every task, the levelled plan finishes on Wed 21 Apr 2027, with about a 75% chance of hitting a 95-day target.

## 23. Viva questions and answers

**Q1. State the 100% rule. Why does it matter?**\
The 100% rule says the children of any box in a WBS must cover all of that box's work, and nothing beyond it. It matters because the estimate is built by adding up the leaves. A missing leaf means the total is too low, and an extra leaf means effort is spent on scope nobody asked for. In my tree, checking the rule is what made me add 9.4 (ceremonies) and 9.5 (deployment). Without them, my total would have looked complete while missing about 30 hours.

**Q2. What makes a good work package?**\
A good work package has one clear deliverable, one owner, and an acceptance criterion that says when it is done. It is small enough to estimate with some confidence, roughly 8 to 80 hours, but large enough that tracking it is not paperwork for its own sake. It should depend on as few other packages as possible. My 3.2 price alert engine is a good example: about 18 hours, one deliverable, and a clear test that an alert fires exactly once when the limit is crossed.

**Q3. When would a geographic WBS be more useful than a product WBS?**\
A geographic WBS is more useful when the work is split across sites, such as an onshore and an offshore team, offices in different time zones, or work tied to a particular location. It makes hand-overs between places visible, and it shows which site carries the most load. In my project, the off-campus group showed that testing on a real 2G network cannot happen in the hostel, which a product view would never have told me.

**Q4. What are the three modes of COCOMO and how do they differ?**\
The three modes are organic, semi-detached and embedded. Organic suits small, experienced teams on familiar problems with flexible requirements (E = 2.4 KLOC^1.05). Semi-detached is for mixed teams and medium-sized projects with some rigid requirements (E = 3.0 KLOC^1.12). Embedded is for systems with tight hardware, software or regulatory constraints, such as avionics (E = 3.6 KLOC^1.20). The exponent grows from mode to mode, so effort rises faster than size in harder projects, and the duration exponents fall from 0.38 to 0.35 to 0.32. I used organic mode for my app.

**Q5. Why does PERT weight the most likely value by 4?**\
PERT treats each task's duration as following a beta distribution between the optimistic and pessimistic values, and (O + 4M + P) ÷ 6 is a simple approximation of that distribution's mean. Weighting M by 4 keeps the estimate close to what normally happens, while still letting a long pessimistic tail pull it upwards. My 8.1 market data adapter shows this: the most likely value is 5 days, but a pessimistic 12 pulls Te up to 5.83 days.

**Q6. What is the critical path, and what happens if a task on it slips?**\
The critical path is the longest chain of dependent tasks from start to finish, and its tasks have zero slack. Its length is the shortest time in which the project can possibly finish, so if a task on it slips by a day, the end date slips by a day, unless later work is sped up or overlapped. My logical critical path is 9.1 → 1.1 → 7.1 → 2.1 → 2.2 → 2.3 → 5.2 → 9.3 → 9.5, which is 39 plan days. Because I do every task myself, though, the real limit after levelling is my own time, which is 92 plan days.

**Q7. What is the difference between effort and duration?**\
Effort is the amount of work, measured in person-hours or person-months. Duration is the calendar time that passes from start to finish. They differ because of how many people share the work, and because of waiting and part-time availability. COCOMO's 11.92 person-months spread over 6.41 months shows the difference for a team of about two. In my plan, package 5.2 needs about 22 hours of effort but takes 5.5 plan days, because I only give the project about 4 hours a day.

## 24. AI-use declaration

| Item | Details |
|---|---|
| Tool used | Claude (Anthropic), Claude Opus 5.5, in the Claude app. An AI agent in Visual Studio Code (Claude Code extension 2.1.348) for building the sheet, the plan files and inserting screenshots. |
| What I asked | I gave Claude the Exp 2 manual and my Exp 1 report, and asked it to draft the WBS, the four WBS sketches in Excalidraw, the COCOMO and PERT estimates, the schedule and the report text. I asked the VS Code agent to build the spreadsheet and ProjectLibre plan files and to insert my screenshots. |
| What I accepted | The work packages, estimates and report wording after reviewing them, and the numbers after checking them in the spreadsheet and ProjectLibre myself. |
| What I corrected, and why | I asked for the diagrams to be redrawn several times until they matched how I wanted them sketched (shapes, spacing, arrows), and I checked that the plan in ProjectLibre matches the report. |
| Parts that are fully my own work | Running and checking the plan in ProjectLibre, all screenshots, and verifying the sheet and schedule results against the report. |

I confirm that I can explain every work package, estimate and date in this report in an individual viva.

Signature: ____________________   Date: ____________
