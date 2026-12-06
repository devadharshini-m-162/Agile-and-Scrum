# Agile and Scrum – Day 3 and Day 4 Assignments
**Hexaware Technologies | Mavericks Segue | Python Track – Day 3 Assignment**  
**Author:** Devadharshini M  
**GitHub Profile:** [devadharshini-m-162](https://github.com/devadharshini-m-162)  
**Repository:** [Agile-and-Scrum](https://github.com/devadharshini-m-162/Agile-and-Scrum)

---

## Table of Contents
1. [Overview & Objectives](#overview--objectives)
2. [Set 1 – Online Grocery Delivery Application](#set-1--online-grocery-delivery-application)
   - [1.1 Product Vision Statement & Scrum Roles](#11-product-vision-statement--scrum-roles)
   - [1.2 Epics & User Stories (12 Stories)](#12-epics--user-stories-12-stories)
   - [1.3 INVEST Checklist & Story Refinements](#13-invest-checklist--story-refinements)
   - [1.4 Acceptance Criteria (Given / When / Then)](#14-acceptance-criteria-given--when--then)
   - [1.5 MoSCoW Prioritisation & Planning Poker Estimation](#15-moscow-prioritisation--planning-poker-estimation)
   - [1.6 JIRA Board, Definition of Ready (DoR) & Definition of Done (DoD)](#16-jira-board-definition-of-ready-dor--definition-of-done-dod)
   - [1.7 JIRA Board Screenshots & Sprint Planning](#17-jira-board-screenshots--sprint-planning)
3. [Set 2 – Insurance Claims Portal](#set-2--insurance-claims-portal)
   - [2.1 Product Vision & Waterfall vs. Agile Comparison](#21-product-vision--waterfall-vs-agile-comparison)
   - [2.2 Epics & User Stories (13 Stories)](#22-epics--user-stories-13-stories)
   - [2.3 INVEST Review & Vertical Story Splitting](#23-invest-review--vertical-story-splitting)
   - [2.4 Acceptance Criteria (Given / When / Then)](#24-acceptance-criteria-given--when--then)
   - [2.5 Planning Poker Estimation & Outlier Discussion](#25-planning-poker-estimation--outlier-discussion)
   - [2.6 JIRA Board Structure, Workflow States & DoD](#26-jira-board-structure-workflow-states--dod)
   - [2.7 Scrum Roles, Events, and Artifacts Note](#27-scrum-roles-events-and-artifacts-note)
4. [Set 3 – Hospital Appointment Booking Application](#set-3--hospital-appointment-booking-application)
   - [3.1 Product Vision & Stakeholder Role Mapping](#31-product-vision--stakeholder-role-mapping)
   - [3.2 Epics & User Stories (13 Stories)](#32-epics--user-stories-13-stories)
   - [3.3 INVEST Review & Refinement for Independence and Testability](#33-invest-review--refinement-for-independence-and-testability)
   - [3.4 Acceptance Criteria (Given / When / Then)](#34-acceptance-criteria-given--when--then)
   - [3.5 Business Value vs. Effort Matrix & Story Point Rationale](#35-business-value-vs-effort-matrix--story-point-rationale)
   - [3.6 JIRA Backlog, DoR & DoD Checklists](#36-jira-backlog-dor--dod-checklists)
5. [Artifacts & JIRA CSV Import Templates](#artifacts--jira-csv-import-templates)

---

# Overview & Objectives
This comprehensive workshop covers foundational Agile and Scrum engineering practices across three practical enterprise case studies:
1. **Online Grocery Delivery Application** (E-Commerce & Logistical Delivery)
2. **Insurance Claims Portal** (FinTech / InsurTech Self-Service Portal)
3. **Hospital Appointment Booking Application** (HealthTech Patient Roster & Consultation)

For every case study, the end-to-end Scrum lifecycle is exercised: Product Vision crafting, stakeholder & role analysis (with anti-patterns), Epic decomposition, INVEST evaluation, BDD-style Acceptance Criteria (`Given / When / Then`), relative estimation (Fibonacci Planning Poker), MoSCoW prioritization, and Definition of Ready (DoR) / Definition of Done (DoD) contracts.

---

# Set 1 – Online Grocery Delivery Application

### Business Scenario
A regional supermarket chain is launching a customer-facing grocery ordering and home-delivery mobile application. Management requires an estimated, prioritised backlog and initial sprint configuration before Sprint 1 begins.

---

### 1.1 Product Vision Statement & Scrum Roles

#### Product Vision Statement
> **For** busy urban households and local grocery shoppers  
> **Who** desire fresh produce and daily essentials delivered accurately to their doorstep within hours  
> **The** *FreshCart Grocery Delivery Platform*  
> **Is a** unified web and mobile shopping solution  
> **That** provides effortless product discovery, intelligent delivery slot booking, instant online payment, and live courier tracking  
> **Unlike** conventional supermarket phone orders and sluggish legacy web stores  
> **Our product** guarantees real-time store inventory sync, contactless instant checkout, and transparent GPS delivery status with 99.5% on-time fulfillment.

#### Scrum Roles & Anti-Patterns
1. **Product Owner (PO)**:
   - *Core Responsibility*: Maximises the value of the product resulting from work of the Scrum Team; owns and orders the Product Backlog, conveys business goals, and acts as sole decision-maker for scope.
   - *Anti-Pattern — The Proxy PO / Micro-manager*: Dictates technical implementation (e.g. telling developers how to write SQL queries or design UI components) instead of defining *what* and *why*; or acts as a passive messenger without decision-making authority, needing executive sign-off for every backlog refinement.
2. **Scrum Master (SM)**:
   - *Core Responsibility*: Serves the team and organisation by coaching Scrum principles, removing operational impediments, facilitating Scrum events, and protecting the team from external disruptions.
   - *Anti-Pattern — The Command-and-Control Project Manager*: Treats daily scrums as status reporting sessions to assign tasks directly to team members, creates administrative gatekeeping, and manages timesheets instead of fostering self-organising agility.
3. **Developers (Cross-Functional Development Team)**:
   - *Core Responsibility*: Creates a plan for the Sprint (Sprint Backlog), builds increments meeting the Definition of Done (DoD), and maintains shared technical ownership.
   - *Anti-Pattern — Siloed "Not My Job" Mentality*: Backend engineers, frontend developers, and QA engineers working in hand-off queues inside the sprint (e.g., throwing unverified code over the wall to QA on the last day of the sprint), refusing to collaborate across functional boundaries.

---

### 1.2 Epics & User Stories (12 Stories)

#### Epics:
1. **Browse and Search (EPIC-1)**: Shoppers can find the groceries they want quickly by text search, categorical hierarchies, and faceted filters.
2. **Cart and Checkout (EPIC-2)**: Shoppers can build a cart, apply offers/coupons, and complete orders through secure digital payments.
3. **Delivery Tracking (EPIC-3)**: Shoppers can pick an ideal delivery time window and track their courier's progress live on a map.
4. **Account and Orders (EPIC-4)**: Shoppers can sign up, save home/office addresses, and review past order histories for one-tap repeat orders.

#### User Stories Table:
| Story ID | Epic | User Story (As a / I want / So that) | Story Points | MoSCoW |
|:---|:---|:---|:---:|:---:|
| **OGDA-5** | Browse & Search | **As a** shopper, **I want** to search for groceries by name or brand, **so that** I can find specific items without manual catalogue browsing. | 3 | Must have |
| **OGDA-6** | Browse & Search | **As a** shopper, **I want** to browse items organized by categories and sub-categories (Produce, Dairy, Snacks), **so that** I can explore items when I do not have a specific keyword. | 3 | Must have |
| **OGDA-7** | Browse & Search | **As a** shopper, **I want** to filter search results by price range, diet (organic/vegan), and sort by popularity, **so that** I quickly select the best options for my household. | 5 | Should have |
| **OGDA-8** | Cart & Checkout | **As a** shopper, **I want** to add, edit quantities, and delete items in my shopping cart, **so that** I have full control over my order before paying. | 3 | Must have |
| **OGDA-9** | Cart & Checkout | **As a** shopper, **I want** to apply promotional coupon codes at checkout, **so that** I can redeem discounts and store rewards. | 3 | Could have |
| **OGDA-10**| Cart & Checkout | **As a** shopper, **I want** to pay securely using UPI, debit/credit cards, or net banking, **so that** I can complete my order cashless and securely. | 8 | Must have |
| **OGDA-11**| Delivery Tracking | **As a** shopper, **I want** to choose a specific delivery date and 1-hour time slot at checkout, **so that** my groceries arrive when I am available at home. | 5 | Must have |
| **OGDA-12**| Delivery Tracking | **As a** shopper, **I want** to view live GPS location tracking of the delivery partner on a map, **so that** I know the exact arrival time. | 13 | Should have |
| **OGDA-13**| Delivery Tracking | **As a** shopper, **I want** to receive push notifications when my order is packed, dispatched, and out for delivery, **so that** I remain updated without checking the app continuously. | 5 | Could have |
| **OGDA-14**| Account & Orders | **As a** shopper, **I want** to register and login using mobile number OTP authentication, **so that** I can securely access my account without remembering passwords. | 5 | Must have |
| **OGDA-15**| Account & Orders | **As a** shopper, **I want** to save multiple delivery addresses with nicknames (Home, Office, Parents), **so that** I can pick my target address in one click. | 2 | Should have |
| **OGDA-16**| Account & Orders | **As a** returning shopper, **I want** to view past order history and reorder previous carts with a single tap, **so that** I can repeat weekly staple purchases easily. | 5 | Could have |

---

### 1.3 INVEST Checklist & Story Refinements

Every user story was evaluated against the **INVEST** guidelines:
- **I**ndependent: Can be planned, developed, and delivered without blocking on another story.
- **N**egotiable: Captures intent without fixing low-level technical constraints prematurely.
- **V**aluable: Delivers clear, tangible value to the end customer or business.
- **E**stimable: Well understood so developers can assign relative story points.
- **S**mall: Sized appropriately to comfortably complete within one single sprint iteration.
- **T**estable: Accompanied by unambiguous acceptance criteria verified by automated or manual tests.

#### Stories Failing INVEST & Rewrites:
1. **Initial Flawed Story 1 (Failed S & E - Compound Epic-sized story)**:
   - *Draft*: *"As a shopper, I want to manage my complete cart and pay through any method including crypto, international cards, and buy-now-pay-later with automated fraud checks, so that I finish my order."*
   - *Flaw*: Violates **Small** and **Estimable**. It merges cart modification, payment gateway integration, fraud detection, and multiple payment provider APIs into a monolithic block.
   - *Rewritten Story*: Split into **OGDA-8** (*Add, remove, and update items in cart*, 3 pts) and **OGDA-10** (*Pay online with standard UPI or domestic card*, 8 pts).
2. **Initial Flawed Story 2 (Failed I & T - Technical implementation without user testability)**:
   - *Draft*: *"As a developer, I want to create a MongoDB collection with Redis caching so that searches load fast."*
   - *Flaw*: Violates **Independent**, **Valuable**, and **Testable** (from a user perspective). It is written as a technical task rather than customer value, and cannot be validated as a deliverable user capability.
   - *Rewritten Story (OGDA-5)*: *"As a shopper, I want to search for groceries by name, so that I can find the items I need without scrolling through the whole catalogue."* Acceptance criteria test sub-500ms query response times directly through the UI.

---

### 1.4 Acceptance Criteria (Given / When / Then)

#### 1. OGDA-5: Search products by name (Positive)
```gherkin
Scenario: Shopper searches for an existing item
  Given the shopper is on the home screen
  When the shopper enters "Almond Milk" in the search bar and taps enter
  Then the system displays matching product cards containing "Almond Milk"
  And each card shows product title, image, unit price, and an "Add to Cart" button.
```

#### 2. OGDA-8: Add, remove and update items in cart (Positive)
```gherkin
Scenario: Updating quantity in cart updates subtotal
  Given the shopper has 1 unit of "Greek Yogurt" ($2.50) in the cart
  When the shopper taps the "+" button to increment quantity to 3
  Then the item quantity displays "3"
  And the cart subtotal immediately updates to "$7.50" without reloading the page.
```

#### 3. OGDA-11: Choose a delivery slot (Positive)
```gherkin
Scenario: Choosing an available delivery window
  Given the shopper has reached the checkout schedule step
  When the shopper selects tomorrow's date and the "10:00 AM - 12:00 PM" slot
  Then the slot is temporarily locked for 10 minutes
  And the selected delivery window is reflected in the order summary.
```

#### 4. OGDA-14: Register and log in with mobile OTP (Positive)
```gherkin
Scenario: Successful login with valid OTP
  Given an unregistered or existing user enters a valid 10-digit mobile number
  When the user inputs the correct 6-digit OTP received via SMS within 60 seconds
  Then the user session is authenticated
  And the user is redirected to the home screen with user profile active.
```

#### 5. OGDA-9: Apply a promo code at checkout (Negative Scenario)
```gherkin
Scenario: Applying an expired or invalid promo code
  Given the shopper has a cart value of $35.00
  When the shopper types the promo code "EXPIRED50" and clicks "Apply"
  Then the system displays an error banner: "Invalid or expired promo code. Please check and try again."
  And no discount is deducted from the cart subtotal.
```

---

### 1.5 MoSCoW Prioritisation & Planning Poker Estimation

#### Reference Story Justification
- **Reference Story Chosen**: **OGDA-5 (Search products by name) = 3 Story Points**.
- *Rationale*: Searching an indexed database table by name is a well-understood, standard development effort involving a search input component, an indexed API endpoint, and a grid view. It has minimal complexity, low risk, and zero external payment dependencies, making it an ideal anchor baseline (3 pts) to measure smaller stories (e.g. Save Address = 2 pts) and complex stories (Payment integration = 8 pts, Live tracking = 13 pts).

#### Planning Poker Breakdown & Backlog Table:
- Total Backlog Size: **55 Story Points**
- Must Have: 27 pts (49%) | Should Have: 20 pts (36%) | Could Have: 8 pts (15%)

| Story ID | Summary | MoSCoW Priority | Points | Sprint Assigned |
|:---|:---|:---:|:---:|:---:|
| OGDA-14 | Register and log in with mobile OTP | Must | 5 | Sprint 2 |
| OGDA-5  | Search products by name (Reference) | Must | 3 | Sprint 1 |
| OGDA-6  | Browse products by category | Must | 3 | Backlog |
| OGDA-7  | Filter and sort search results | Should | 5 | Sprint 2 |
| OGDA-8  | Add, remove and update items in cart | Must | 3 | Sprint 2 |
| OGDA-9  | Apply a promo code at checkout | Could | 3 | Sprint 1 |
| OGDA-10 | Pay online with UPI or card | Must | 8 | Sprint 2 |
| OGDA-11 | Choose a delivery slot | Must | 5 | Sprint 1 |
| OGDA-12 | Track order status live | Should | 13 | Backlog |
| OGDA-13 | Get delivery notifications | Could | 5 | Sprint 1 |
| OGDA-15 | Save multiple delivery addresses | Should | 2 | Sprint 2 |
| OGDA-16 | View order history and reorder | Could | 5 | Backlog |

---

### 1.6 JIRA Board, Definition of Ready (DoR) & Definition of Done (DoD)

#### Definition of Ready (DoR)
A user story can be pulled into a Sprint only if:
1. Story is written in standard format (`As a... I want... So that...`) with clear business value.
2. Acceptance Criteria are documented in `Given / When / Then` format, covering at least one edge/negative case.
3. Dependencies (UI designs, external payment gateway sandbox, endpoints) are identified and unblocked.
4. The story has been reviewed by the team and estimated in Fibonacci story points ($\le 13$ pts).
5. Non-functional requirements (security, browser/OS support, performance latency) are defined.
6. The Product Owner has formally prioritized and approved the story.

#### Definition of Done (DoD)
A story is marked as **Done** only when:
1. Code is written, peer-reviewed, and merged into the main branch via pull request.
2. Unit test coverage reaches $\ge 80\%$, with all automated tests passing in CI/CD pipeline.
3. Acceptance criteria verified and signed off by QA in the staging environment.
4. Zero critical or high-severity SonarQube/security vulnerabilities detected.
5. End-user documentation/release notes updated.
6. Deployed and verified on the staging/pre-production environment.

---

### 1.7 JIRA Board Screenshots & Sprint Planning

The JIRA board has been configured for the project **Online Grocery Delivery Application (OGDA)**:
- **Sprint 1 (23 Nov – 7 Dec)**: 4 work items (16 story points: OGDA-13, OGDA-11, OGDA-5, OGDA-9).
- **Sprint 2 (30 Nov – 14 Dec)**: 5 work items (23 story points: OGDA-15, OGDA-8, OGDA-10, OGDA-14, OGDA-7).
- **Remaining Backlog**: 3 work items (21 story points: OGDA-6, OGDA-12, OGDA-16).

*(Screenshots captured from live JIRA workspace and preserved under `screenshots/` directory)*:
- Backlog Overview: `screenshots/jira_backlog_overview.jpg`
- Active Sprints View: `screenshots/jira_sprints_overview.jpg`

---

# Set 2 – Insurance Claims Portal

### Business Scenario
An insurance provider is building a responsive self-service digital portal where policyholders lodge motor and health claims, upload supporting bills and repair documents, and track settlement status in real time without calling contact centres.

---

### 2.1 Product Vision & Waterfall vs. Agile Comparison

#### Product Vision Statement
> **For** policyholders who have experienced an unexpected loss, accident, or medical event  
> **Who** require a transparent, hassle-free way to lodge claims and receive settlements quickly  
> **The** *ClaimsDirect Insurance Self-Service Portal*  
> **Is a** secure, automated claims processing and tracking web platform  
> **That** enables 5-minute digital claim filing, immediate document and damage photo upload, automated fraud verification, and real-time status updates  
> **Unlike** lengthy manual paper claims, physical branch visits, and opaque call-centre queues  
> **Our product** reduces claim turnaround time from 21 days to under 48 hours with 100% transparent audit trails.

#### Waterfall vs. Agile Comparison
| Dimension | Waterfall Model | Agile (Scrum) Framework | Why Agile Suits Insurance Claims Portal |
|:---|:---|:---|:---|
| **Requirements Management** | Fixed upfront in exhaustive specifications; scope changes require formal Change Requests. | Dynamic, prioritized product backlog refined iteratively based on user testing and claim auditor feedback. | Regulatory compliance, insurance policies, and third-party repair guidelines change frequently; Agile accommodates shifting rules smoothly. |
| **Delivery Model** | Single monolithic release at the end of the project lifecycle (typically 9–18 months). | Incremental delivery of functional vertical slices every 2-week Sprint. | Fast time-to-market: Policyholders get core claim submission immediately in Sprint 1, while advanced document OCR and automated payment payouts follow in later sprints. |
| **Risk & Quality Management** | Testing deferred to late verification phase; bugs and architectural flaws detected when costly to fix. | Continuous integration, sprint reviews, and automated testing built into Definition of Done each sprint. | Prevents fraud vulnerabilities early; ensures claim calculations and data privacy validations are thoroughly tested each sprint. |
| **Customer Feedback** | Customer only sees the working software at user acceptance testing (UAT) near rollout. | Stakeholders and real policyholders review working software at the end of every 2 weeks during Sprint Review. | Allows direct feedback from claim handlers, fraud investigators, and claimants to refine UI flows and reduce submission abandonment. |

---

### 2.2 Epics & User Stories (13 Stories)

#### Epics:
1. **Claim Registration (CR)**: Policyholders can register and submit new claims smoothly with policy validation.
2. **Document Upload (DU)**: Policyholders can attach digital proofs, police FIRs, hospital invoices, and repair estimates.
3. **Claim Tracking (CT)**: Real-time visual progress tracker, query response window, and audit timeline for active claims.
4. **Settlement Notifications (SN)**: Automated multi-channel alerts (SMS/Email) and financial payout breakdown summaries.

#### User Stories Breakdown:
| Story ID | Epic | User Story (As a / I want / So that) | Story Points | Priority |
|:---|:---|:---|:---:|:---:|
| **ICP-1** | Claim Registration | **As an** insured customer, **I want** to initiate a claim by entering my policy number and incident date, **so that** the portal can verify active coverage and open a claim draft. | 3 | Must |
| **ICP-2** | Claim Registration | **As an** insured customer, **I want** to enter the incident type, time, and narrative location details, **so that** the claims adjuster understands the circumstances of the event. | 5 | Must |
| **ICP-3** | Claim Registration | **As an** insured customer, **I want** to record third-party vehicle and witness contact details, **so that** the insurer can coordinate liability and subrogation. | 3 | Should |
| **ICP-4** | Claim Registration | **As an** insured customer, **I want** to review an editable summary of my claim before final submission, **so that** I confirm all entered details are accurate. | 2 | Must |
| **ICP-5** | Document Upload | **As a** claimant, **I want** to upload photos of vehicle/property damage and repair estimates (PDF/JPG/PNG up to 10MB), **so that** assessors can inspect evidence. | 3 | Must |
| **ICP-6** | Document Upload | **As a** system security admin, **I want** all uploaded files scanned for malware and validated for legitimate file signatures, **so that** malicious uploads are blocked instantly. | 5 | Must |
| **ICP-7** | Document Upload | **As a** claimant, **I want** to categorize and tag each uploaded file (Police FIR, Hospital Bill, Repair Quote), **so that** the claim reviewer quickly identifies required documents. | 2 | Should |
| **ICP-8** | Claim Tracking | **As a** claimant, **I want** to view a visual 4-stage progress bar (*Submitted $\rightarrow$ Under Review $\rightarrow$ Assessment $\rightarrow$ Settled*), **so that** I know my claim's current status at a glance. | 5 | Must |
| **ICP-9** | Claim Tracking | **As a** claimant, **I want** to view adjuster queries and submit written clarifications or missing documents online, **so that** claim blockers are resolved without delays. | 5 | Should |
| **ICP-10**| Claim Tracking | **As a** compliance auditor, **I want** an immutable, timestamped chronological audit trail of all adjuster notes and state changes, **so that** regulatory compliance is guaranteed. | 3 | Could |
| **ICP-11**| Settlement Notifications | **As a** claimant, **I want** to receive real-time SMS and email alerts whenever my claim advances to the next stage or needs action, **so that** I am immediately informed. | 3 | Must |
| **ICP-12**| Settlement Notifications | **As a** claimant, **I want** to view an itemized financial settlement breakdown (Approved claim, Deductibles, Depreciation, Net Payout), **so that** I understand the approved payment. | 5 | Should |
| **ICP-13**| Settlement Notifications | **As a** policyholder, **I want** to toggle my notification preferences between SMS, email, and WhatsApp, **so that** I receive alerts through my preferred communication channel. | 2 | Could |

---

### 2.3 INVEST Review & Vertical Story Splitting

#### Flawed Horizontal Layer Story (Failing INVEST):
- *Anti-Pattern Example*:
  - Story A: *"As a developer, build the claim registration Oracle DB schema and stored procedures."* (Technical DB layer)
  - Story B: *"As a developer, create the backend Spring Boot REST endpoints for claim registration."* (Technical API layer)
  - Story C: *"As a developer, build the React HTML/CSS frontend form."* (Technical UI layer)
- *Why it fails*: Horizontally sliced technical stories deliver **zero end-to-end customer value** independently. If only Story A and B are completed in Sprint 1, the user cannot file a claim.

#### Vertical Slice Refactoring (INVEST Compliant):
Instead of slicing by architectural layers, the feature was split vertically across all layers (DB + API + UI) into thin slices of end-user functionality:
1. **Vertical Slice 1 (ICP-1: Basic Claim Draft Initiation)**: User enters policy number and incident date; system verifies policy database, returns policyholder name, and creates a draft claim with unique ID.
2. **Vertical Slice 2 (ICP-2: Incident Specifics Capture)**: Extends the active claim draft with incident description, category picker, and location input with field validation.
3. **Vertical Slice 3 (ICP-4: Review & Final Submission)**: End-to-end confirmation screen that finalizes the draft and locks editing.

---

### 2.4 Acceptance Criteria (Given / When / Then)

#### Scenario 1: Successful Policy Verification and Initiation (Positive)
```gherkin
Scenario: Policyholder initiates claim with valid active policy
  Given the policyholder navigates to the "Lodge a Claim" screen
  When the policyholder enters active policy number "POL-984210" and incident date "18-Nov-2026"
  Then the system verifies the policy status as "Active"
  And displays the policyholder name "Devadharshini M" and vehicle registration number
  And generates a draft claim reference number with an active "Next" step.
```

#### Scenario 2: Policy Expired Validation Failure (Negative Scenario)
```gherkin
Scenario: Policyholder attempts to initiate claim with an expired policy
  Given the policyholder is on the "Lodge a Claim" screen
  When the policyholder enters policy number "POL-110022" which expired on "01-Jan-2026"
  And selects incident date "15-Nov-2026"
  Then the system rejects the submission
  And displays an inline error message: "Policy POL-110022 was not active on the incident date. Please verify the policy details or contact customer support."
  And prevents navigation to the incident details form.
```

#### Scenario 3: Future Incident Date Validation Failure (Negative Scenario)
```gherkin
Scenario: Claimant enters an incident date in the future
  Given the policyholder has entered a valid active policy number
  When the policyholder inputs an incident date that is after today's date
  Then the system flags the date input field with error "Incident date cannot be in the future"
  And disables the "Proceed" button.
```

#### Scenario 4: Review and Final Submission (Positive)
```gherkin
Scenario: Successful final claim submission
  Given the policyholder has completed all mandatory incident information
  When the policyholder checks the declaration checkbox and clicks "Submit Claim"
  Then the system changes the claim status to "Submitted"
  And displays a success screen with Claim Tracking ID "CLM-2026-7842"
  And sends a confirmation SMS and email within 60 seconds.
```

---

### 2.5 Planning Poker Estimation & Outlier Discussion

#### Estimation Scale:
Modified Fibonacci sequence ($1, 2, 3, 5, 8, 13$).
- **Reference Story**: **ICP-1 (Basic claim initiation by policy number) = 3 Story Points**.

#### Outlier Discussion Record (Story ICP-8: Visual Claim Progress Bar & Sub-status Engine):
- **Round 1 Votes**:
  - Developer 1 (Junior Frontend): **2 Points** ("It's just a simple 4-step progress stepper UI component in Material UI/Bootstrap.")
  - Developer 2 (Senior Backend): **13 Points** ("The UI is simple, but the backend must aggregate state transitions across legacy AS400 claims databases, external garage inspection services, and payment engines, with webhook synchronization.")
  - Developer 3 (Fullstack): **8 Points**
- **Discussion & Resolution**:
  Developer 1 recognized that the story was not just static UI; it required real-time state synchronization and handling legacy system delays. Developer 2 agreed that polling/caching could simplify the first iteration. The team converged on **5 Story Points** for Sprint 1 by scoping out legacy asynchronous reconciliation into an architectural backlog item.
- **Total Backlog Size**: **44 Story Points**

---

### 2.6 JIRA Board Structure, Workflow States & DoD

#### Workflow States:
1. `To Do`: Backlog items refined, meeting DoR, and committed to the sprint.
2. `In Progress`: Actively being engineered by the developer.
3. `In Review`: Code pushed, pull request open, and undergoing peer review & static security analysis.
4. `Done`: Merged, automated tests passed, verified by QA against acceptance criteria in staging.

#### Attached Definition of Done (DoD):
- [ ] Code adheres to clean coding standards and passes SonarQube quality gate ($0$ blocker/critical bugs).
- [ ] All `Given / When / Then` acceptance criteria verified in test environment.
- [ ] Automated unit test coverage $\ge 80\%$ with all integration tests green.
- [ ] Security vulnerability scan (SAST/DAST) completed for file uploads and PII fields.
- [ ] API endpoints documented in Swagger / OpenAPI spec.
- [ ] Responsive design verified across desktop, tablet, and mobile viewport widths.
- [ ] Product Owner formally accepts the story during the Sprint Review.

---

### 2.7 Scrum Roles, Events, and Artifacts Note

#### 1. Roles
- **Product Owner**: Defines insurance business rules, prioritises claims workflow, and interfaces with legal/underwriting departments.
- **Scrum Master**: Facilitates sprint ceremonies, tracks team velocity, resolves impediments (e.g. sandbox credentials for payment gateways), and protects team from scope churn.
- **Developers**: Self-organising cross-functional team of frontend, backend, security, and QA engineers who deliver a potentially shippable increment every sprint.

#### 2. Events (Cadence based on 2-week Sprint)
- **Sprint Planning (4 hrs / 2-week sprint)**: The team and PO establish the Sprint Goal, select prioritized backlog items, and break them down into technical tasks.
- **Daily Scrum (15 mins)**: Daily standup to synchronize progress: What did I do yesterday? What will I do today? What blockers are in my way?
- **Sprint Review (2 hrs)**: Live demonstration of the working claims portal increment to stakeholders (claims managers, policyholders) to collect actionable feedback.
- **Sprint Retrospective (1.5 hrs)**: Internal team inspection of people, relationships, processes, and tools: What went well? What didn't? Action plan for continuous improvement.

#### 3. Artifacts
- **Product Backlog**: Living, prioritised list of all features, enhancements, and bug fixes for the portal.
- **Sprint Backlog**: The subset of Product Backlog items selected for the sprint, plus the delivery plan.
- **Increment**: The cumulative sum of all completed backlog items meeting the DoD, delivered as a working, tested release candidate.
- **Commitments**: Each artifact has a commitment: *Product Goal* (Product Backlog), *Sprint Goal* (Sprint Backlog), and *Definition of Done* (Increment).

---

# Set 3 – Hospital Appointment Booking Application

### Business Scenario
A multi-speciality hospital network requires a mobile application enabling patients to search doctors, book clinic visits, reschedule or cancel existing slots with instant quota release, and receive automated SMS/WhatsApp reminders.

---

### 3.1 Product Vision & Stakeholder Role Mapping

#### Product Vision Statement
> **For** patients seeking prompt medical care across multi-speciality clinics  
> **Who** struggle with crowded hospital booking counters and long phone wait times  
> **The** *CarePulse Hospital Appointment & Patient Companion App*  
> **Is a** patient-centric mobile scheduling and consultation management platform  
> **That** enables instant specialist discovery, real-time doctor slot booking, friction-free rescheduling, and automated appointment reminders  
> **Unlike** traditional manual reception counters and fragmented booking calls  
> **Our product** eliminates double-booking, reduces patient waiting room times by 60%, and delivers instant appointment confirmation with 24/7 self-service convenience.

#### Stakeholder to Scrum Role Mapping
| Stakeholder | Mapped Scrum Role | Role Justification & Responsibilities |
|:---|:---|:---|
| **Hospital Medical Director / Chief Operations Officer** | **Product Owner (PO)** | Holds strategic authority over clinical priorities, doctor availability policies, and patient satisfaction goals; maximizes system value and owns the product backlog. |
| **Agile Coach / Delivery Facilitator** | **Scrum Master (SM)** | Guides the clinical IT engineering team in Scrum practices, eliminates roadblocks between hospital departments, and facilitates sprint cadence. |
| **Mobile App Developers, Cloud Engineers & QA Testers** | **Developer** | Engineers who design, code, secure, and test the mobile app (iOS/Android) and hospital EHR/HIS integration APIs. |
| **Patients & Family Caregivers** | **Customer / End-User** | External consumers who interact with the appointment scheduling app; provide feedback during usability testing and reviews. |
| **Consultant Doctors & Clinic Receptionists** | **Internal Customer / Key Stakeholder** | Internal end-users who configure clinic hours, consult patients, and rely on the calendar roster to manage patient queues. |

---

### 3.2 Epics & User Stories (13 Stories)

#### Epics:
1. **Appointment Booking (AB)**: Search doctors by specialty/branch, select available calendar slots, and confirm appointments.
2. **Rescheduling and Cancellation (RC)**: Self-service modification of appointment dates/times or immediate cancellation with slot release.
3. **Reminders and Notifications (RN)**: Automated push notifications, SMS alerts, and calendar integrations before visits.
4. **Doctor Schedule Management (DSM)**: Clinic administration and physician tooling for working hours, slot intervals, and emergency leave.

#### Backlog User Stories:
| Story ID | Epic | User Story (As a / I want / So that) | Story Points | Business Value | Effort |
|:---|:---|:---|:---:|:---:|:---:|
| **HBA-1** | Appointment Booking | **As a** patient, **I want** to search doctors by medical specialty and hospital branch location, **so that** I can find the right physician close to home. | 3 | High | Low |
| **HBA-2** | Appointment Booking | **As a** patient, **I want** to view real-time available consultation time slots on a calendar, **so that** I can pick a slot that fits my schedule. | 5 | High | Medium |
| **HBA-3** | Appointment Booking | **As a** patient, **I want** to lock and confirm my selected appointment slot with a booking reference ID, **so that** my consultation time is secured. | 5 | High | Medium |
| **HBA-4** | Appointment Booking | **As a** patient, **I want** to add a short note describing my symptoms when booking, **so that** the doctor can prepare before my consultation. | 2 | Low | Low |
| **HBA-5** | Rescheduling & Cancellation | **As a** patient, **I want** to view all my upcoming and past appointments in one screen, **so that** I can keep track of my consultation schedule. | 3 | High | Low |
| **HBA-6** | Rescheduling & Cancellation | **As a** patient, **I want** to reschedule an existing appointment to an alternate date or time, **so that** I can accommodate sudden calendar changes without losing priority. | 5 | High | Medium |
| **HBA-7** | Rescheduling & Cancellation | **As a** patient, **I want** to cancel my appointment with one tap, **so that** the slot is immediately released for other waiting patients. | 3 | High | Low |
| **HBA-8** | Reminders & Notifications | **As a** patient, **I want** to receive an SMS and push reminder 24 hours and 2 hours before my appointment, **so that** I do not forget my scheduled visit. | 3 | High | Low |
| **HBA-9** | Reminders & Notifications | **As a** patient, **I want** to tap "Confirm" or "Cancel" directly inside the SMS/push reminder message, **so that** the hospital knows my attendance status in advance. | 5 | Medium | Medium |
| **HBA-10**| Reminders & Notifications | **As a** patient, **I want** to export my confirmed appointment to Google Calendar or Apple Calendar, **so that** it integrates into my personal planner. | 2 | Low | Low |
| **HBA-11**| Doctor Schedule Management | **As a** doctor or receptionist, **I want** to set weekly consultation hours and appointment slot intervals (e.g., 15 mins), **so that** booking slots are generated automatically. | 5 | High | Medium |
| **HBA-12**| Doctor Schedule Management | **As a** doctor, **I want** to block out dates or hours for unexpected emergencies or leave, **so that** patients cannot book slots when I am unavailable. | 3 | High | Low |
| **HBA-13**| Doctor Schedule Management | **As a** doctor, **I want** to view today's patient consultation roster ordered chronologically, **so that** clinic appointments run on time. | 3 | High | Low |

---

### 3.3 INVEST Review & Refinement for Independence and Testability

#### 1. Story Failing Independence:
- *Original Flawed Story*: *"As a patient, I want to reschedule my appointment only after the payment refund from the previous appointment has been settled by finance, so that my account balance is clean."*
- *Flaw*: Violates **Independent (I)**. Ties appointment scheduling to external financial accounting and banking clearance batches. If refund takes 5 business days, the patient cannot reschedule care.
- *Refinement (HBA-6)*: *"As a patient, I want to reschedule an upcoming appointment to an alternate open slot, so that I keep continuity of care."* (Payment adjustment or transfer is decoupled and handled via credit transfer or at reception).

#### 2. Story Failing Testability:
- *Original Flawed Story*: *"As a patient, I want the appointment booking application to be user-friendly, responsive, and provide great doctor recommendations, so that I feel satisfied."*
- *Flaw*: Violates **Testable (T)** and **Small (S)**. "User-friendly" and "great doctor recommendations" are subjective, non-verifiable statements with no clear pass/fail criteria.
- *Refinement (HBA-1)*: *"As a patient, I want to filter and search doctors by medical department and branch location, so that I can consult the right specialist nearby."* Acceptance criteria test exact match count, branch filtering, and response time $< 400$ ms.

---

### 3.4 Acceptance Criteria (Given / When / Then)

#### Scenario 1: Successful Appointment Booking (Positive)
```gherkin
Scenario: Patient successfully books an open slot
  Given Dr. Sharma has an open consultation slot on "25-Nov-2026 at 10:30 AM"
  When patient Rahul selects this slot and taps "Confirm Booking"
  Then the system reserves the slot and deducts it from the available pool
  And generates Booking Reference "APT-2026-9014"
  And displays confirmation screen with doctor name, clinic address, and time.
```

#### Scenario 2: Concurrent Booking Collision / Slot Already Taken (Negative Scenario)
```gherkin
Scenario: Slot is booked by another patient while viewing
  Given Patient A and Patient B both open Dr. Sharma's schedule for "25-Nov-2026 at 11:00 AM"
  When Patient A confirms and completes booking first at 10:01:05 AM
  And Patient B taps "Confirm Booking" on the same slot at 10:01:08 AM
  Then the system detects the concurrency lock
  And displays an alert banner: "Sorry, this time slot was just booked by another patient. Please select an alternate slot."
  And refreshes the schedule grid with the latest availability without losing patient inputs.
```

#### Scenario 3: Appointment Cancellation with Immediate Slot Release (Positive)
```gherkin
Scenario: Patient cancels appointment and slot becomes instantly available
  Given patient Rahul has a confirmed appointment "APT-2026-9014" for tomorrow at 02:00 PM
  When Rahul clicks "Cancel Appointment" and confirms the cancellation dialog
  Then the appointment status is updated to "Cancelled"
  And the 02:00 PM slot is immediately released back to "Available" in Dr. Sharma's public calendar
  And a cancellation confirmation SMS is sent to Rahul.
```

---

### 3.5 Business Value vs. Effort Matrix & Story Point Rationale

#### Business Value vs. Effort Prioritisation Matrix
```
   HIGH VALUE
        │  [Quick Wins - Sprint 1]          [Major Projects - Sprint 2]
        │  • HBA-1 (Search Doctor - 3 pts)   • HBA-2 (Real-time Calendar - 5 pts)
        │  • HBA-5 (View Appts - 3 pts)      • HBA-3 (Lock & Confirm - 5 pts)
        │  • HBA-7 (Cancel Slot - 3 pts)     • HBA-6 (Reschedule Slot - 5 pts)
        │  • HBA-8 (Automated SMS - 3 pts)   • HBA-11 (Doctor Hours Setup - 5 pts)
        │  • HBA-12 (Block Leave - 3 pts)    
        │  • HBA-13 (Doctor Roster - 3 pts)  
        │─────────────────────────────────────────────────────────────
        │  [Fill-ins / Later]               [Reconsider / Deprioritise]
        │  • HBA-4 (Symptom Note - 2 pts)    • HBA-9 (2-Way Interactive SMS - 5 pts)
        │  • HBA-10 (Calendar Sync - 2 pts)
        └───────────────────────────────────────────────────────────── LOW VALUE
       LOW EFFORT                                           HIGH EFFORT
```

#### Why a Story Point Differs from an Hour
| Attribute | Story Points (Relative Estimation) | Ideal Hours (Time Estimation) |
|:---|:---|:---|
| **Measurement Target** | Relative size, overall complexity, uncertainty, and cognitive effort compared to an anchor story. | Duration of pure clock time spent executing the task. |
| **Developer Experience Bias** | Independent of individual experience: a 5-point story is 5 points for both junior and senior developers. | Heavily subjective: a senior developer may take 2 hours while a junior requires 8 hours for the exact same task. |
| **Accounting for Unknowns** | Automatically factors in uncertainty, architectural risk, and testing friction using non-linear Fibonacci numbers ($1, 2, 3, 5, 8, 13$). | Pressures developers to give falsely precise estimates ("4 hours") that break as soon as minor blockers arise. |
| **Team Calibration** | Enables stable **Velocity** calculations (e.g. 25 points / sprint), which normalizes over time regardless of member shifts. | Requires micromanaged timesheets, encourages padding, and rarely reflects real team throughput. |

- **Planning Poker Summary**: Total Backlog Size = **44 Story Points**. Sprint 1 velocity target = 20 pts (focusing on Quick Wins & Core Booking).

---

### 3.6 JIRA Backlog, DoR & DoD Checklists

#### Definition of Ready (DoR) Checklist (6 Mandatory Items):
1. [ ] **Format Validation**: Story adheres to `As a... I want... So that...` syntax with distinct persona and business goal.
2. [ ] **Acceptance Criteria**: Minimum of 3 Given/When/Then scenarios recorded, including error/concurrency paths.
3. [ ] **Cross-System Dependencies**: Hospital Information System (HIS) API endpoints, database locks, and SMS gateway credentials verified.
4. [ ] **Sizing**: Story sized collaboratively using Planning Poker and fits comfortably within a single sprint ($\le 8$ pts).
5. [ ] **UX / UI Assets**: Mobile wireframes and clinical workflow mockups attached and reviewed by the medical team.
6. [ ] **PO Approval**: Signed off and prioritized in the backlog by the Product Owner.

#### Definition of Done (DoD) Checklist (6 Mandatory Items):
1. [ ] **Code Quality & Review**: Code completed, passes linter checks, and approved by at least one peer reviewer via PR.
2. [ ] **Automated Testing**: Unit test coverage $\ge 80\%$, with end-to-end booking/cancellation API regression tests passing.
3. [ ] **HIPAA & Data Privacy Compliance**: Patient identifiable medical information (symptoms, phone numbers) encrypted in transit and at rest.
4. [ ] **QA Verification**: All acceptance scenarios (including concurrency/duplicate booking prevention) validated on mobile test devices.
5. [ ] **CI/CD Deployment**: Increment automatically built, tested, and deployed to the staging environment.
6. [ ] **PO Acceptance**: Live demo conducted during Sprint Review and signed off by the Product Owner.

---

# Artifacts & JIRA CSV Import Templates
To easily replicate or import these complete sets into JIRA or your GitHub repository, the structured CSV import files are included in the workspace:
1. `grocery_jira_import.csv` (Set 1: Online Grocery Delivery Application - 16 issues)
2. `insurance_claims_jira_import.csv` (Set 2: Insurance Claims Portal - 17 issues)
3. `hospital_booking_jira_import.csv` (Set 3: Hospital Appointment Booking Application - 17 issues)
4. `screenshots/` (Set 1 JIRA Backlog and Sprint planning verification images)

---

# Day 4 – Doing Scrum – Sprint Simulation

Day 4 applies Scrum practices during active-sprint situations: sprint planning, capacity, daily stand-ups, backlog refinement, scope changes, impediments, sprint review, retrospective, burndown, Definition of Done, and CI/CD mapping.

## Set 1 – Digital Wallet Application

- Two sprints: Wallet Foundation and Refund Change
- Average velocity from previous sprints: 22.67, planned target: 23 points
- Day 4 refund-to-wallet scope change with explicit swap decision
- Task breakdown with hour estimates for three stories
- Day 3 stand-up for three developers
- Impediment log for payment-provider dependencies
- Ten-day burndown data and trend interpretation
- Sprint review, retrospective actions, and pipeline mapping

## Set 2 – Airline Web Check-in

- Two sprints: Check-in Core and Boarding Experience
- Capacity: 6 members × 8 days × 70% focus = 33.6 person-days
- Conservative commitment: 23 story points
- Seat-upgrade story marked blocked by payment-gateway sandbox outage
- Impediment owner, escalation path, expected resolution, and Scrum Master action
- Refinement split for an oversized upgrade story
- Sprint Review agenda and demonstration script
- Asynchronous stand-up for a distributed team

## Set 3 – E-Learning Platform

- Two sprints: Learning Core and Launch Change
- Original commitment: 29 points against velocity of 30
- Day 6 certificate-download request with a documented scope swap
- Certificate eligibility and download treated as a thin vertical slice
- 21-point completed velocity because an 8-point assessment was only 80% complete
- Start–Stop–Continue retrospective with three SMART actions
- Unit-test, lint, review, and pipeline mapping to the Definition of Done

## Jira evidence to capture

For each Day 4 project, capture:

1. CSV import preview showing the epics, stories, parent relationships, and Sprint field.
2. Backlog grouped by Sprint 1 and Sprint 2 with priorities and story points visible.
3. Active board showing `To Do`, `In Progress`, `In Review`, and `Done`.
4. Story detail showing Summary, Description, Epic, Sprint, Priority, Story Points, and acceptance criteria.
5. The mid-sprint change or blocked state relevant to that scenario.
6. Sprint Report/Burndown and Retrospective evidence.

The Jira import files use the current `WorkType`, `Parent`, `Sprint`, `Priority`, `Labels`, and `Story point estimate` fields. Create the named sprints in Jira before importing, then map the CSV `Sprint` column to the Jira Sprint field.
