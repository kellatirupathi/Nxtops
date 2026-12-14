<div align="center">

# NXTOPS · NIAT Placement Platform

**One app for NIAT's student training and placements: from a student's first form to a company hiring them.**

<br/>

### Choose a workspace

<table>
  <tr>
    <td align="center" width="260">
      <a href="#niat-academy"><img src="artifacts/niat-platform/public/niat-wordmark.svg" alt="NIAT & Academy" height="44"/></a><br/>
      <b>NIAT &amp; Academy</b><br/><sub>Default · open below</sub>
    </td>
    <td align="center" width="260">
      <a href="#intensive-offline"><img src="artifacts/niat-platform/public/brand/intensive-logo.png" alt="NxtWave Intensive" height="44"/></a><br/>
      <b>Intensive Offline</b><br/><sub>Click, then open its section</sub>
    </td>
    <td align="center" width="260">
      <a href="#platform"><b>⚙️ Platform &amp; engineering</b></a><br/>
      <sub>Both workspaces: code, data, deploy</sub>
    </td>
  </tr>
</table>

</div>

---

## The app in one picture

```mermaid
flowchart LR
    F[Internship form] --> T[Training<br/>classes · course · projects]
    T --> POOL[(Eligible Pool)]
    C[Company<br/>hiring need] -->|HubSpot deal| JOB[Job on the<br/>Learning Portal]
    POOL --> JOB
    JOB --> AI[AI ranks résumés]
    AI --> PSM[PSM review]
    PSM --> LINK[Shared profiles<br/>for the company]
    LINK --> INT[Interviews<br/>+ AI reports]
    INT --> PLACED([Placed])
```

| Term | Meaning |
|---|---|
| **Workspace** | A separate set of data and menus. **NIAT & Academy** (training + placements) and **Intensive Offline** (placements for the offline programme). Same app, same login. |
| **Deal** | A company's hiring request in HubSpot. One deal = one job. |
| **Eligible Pool** | Students who can get jobs. Synced from BigQuery every night. |
| **Learning Portal** | NxtWave's student portal where jobs are posted and students apply. |
| **CRM / ISE** | Staff who own the company and its deals / staff who load the jobs and support each deal. |
| **PSM** | Staff who review the AI-ranked applicants and pick who is shared. |
| **Shared profiles** | The company's private page with the shortlisted students. |
| **GRIT miles** | Student score points; 150 are deducted for an opportunity removal. |

### Feature map

| Area | Features |
|---|---|
| Students in | Internship form · auto-enrollment · Eligible Pool · job board access |
| Training | Batches · tech stacks · curriculum · live classes · course (LMS) · quizzes · assignments · final projects · attendance · progress |
| Readiness | ASE pipeline · projects · submissions · mock interviews · mentors · learning reports |
| Placement | Job Loading · ISE Pipeline · CRM Pipeline · deals · boost · top-up · give access · deadline extension · import · deal cover |
| Shortlists | Shortlist Review (PSM) · shared profiles · flagged students · company assignments · JD Priority |
| Interviews | Google Meets · recordings · attendance · AI reports · transcript upload · desktop recorder · interview results · company reports |
| Preparation | AI Interview Prep (voice guide) · Student Briefings · reference documents |
| Companies | Company Portal · profile requests · new role hiring · signups |
| Work | To-Do's · CRP tasks · notifications · Campus Events |
| Support | Help Desk tickets · public support form · announcements |
| Analytics | Report Builder · Interview Insights · Hiring Intelligence · Student Job Analytics · Placed Students |
| Admin | Site Admin · Staff users & permissions · Forms · Developers API · Content Loading · Settings |

---

<a id="niat-academy"></a>

<details open>
<summary><h2>🟥 NIAT &amp; Academy</h2></summary>

<br/>

### Who uses it

| Role | Home | Menu |
|---|---|---|
| **Admin** | `/admin` | Training · Internship Opportunities · Analytics · Company Requests · Support · Site Admin |
| **Student** | `/dashboard` | Learn (course, projects, calendar, attendance) · Interview Prep · Placement · Updates · Help |
| **Instructor** | `/instructor` | Curriculum · Attendance · Progress |
| **ASE** | `/ase` | Pipeline · Students · Projects · Submissions · Mock Interviews · Tickets |
| **Mentor** | `/mentor` | My Projects · Sessions · Journals |
| **CRM** | `/crm` | To-Do's · CRM Pipeline · JD Priority · Company Assignments · Analytics · Company Requests |
| **ISE** | `/crm/pipeline` | Dashboard · To-Do's · Job Loading · ISE Pipeline · JD Priority · Company Assignments · Students · Report Builder |
| **PSM** | `/psm/dashboard` | Shortlist Review · Eligible Students · Flagged · ISE Pipeline · Student Readiness · Campus Events · Tickets |
| **Pool Manager** | `/pool-manager/dashboard` | Eligible Students · ISE Pipeline (read only) · Company Assignments |
| **COS** (campus head) | `/cos` | Overview · Students · Companies & Drives (read only) |
| **Coordinator** | `/coordinator` | This Week · My Students · Companies & Interviews (read only) |
| **Student Coordinator** | `/student-coordinator` | Home (coming soon) |

> An admin can give any staff user extra pages on **Staff Users › Permissions**. Given pages join that person's menu.

---

<details>
<summary><b>1. Sign-in, account and profile</b></summary>

```mermaid
flowchart TD
    A[Admin adds user] --> B[Email with temporary password]
    B --> C[Sign in]
    C --> D{Student with<br/>email + password?}
    D -->|Yes| E[6-digit code by email]
    D -->|No| F[Signed in]
    E --> F
    F --> G{First login?}
    G -->|Yes| H[Set new password]
    G -->|No| I[Role home page]
    H --> I
```

- **Google sign-in** for everyone with an active account (no 6-digit code).
- **Forgot password**: reset link valid for 60 minutes.
- **Two-factor authentication** (staff, Profile › 2FA) with an authenticator app.
- **Profile menu**: Profile · Notifications (which emails you get) · 2FA · Sessions (signed-in devices) · Theme (Light / Dark / System).
- **Logout** revokes that session for good, even after a restart.
- **View as** (admins): open the app as a staff user, read only, with a banner on top.
- **Need support** link on the login page for people who cannot sign in.
- **Top bar**: search (find a page or *Ask NXTOPS* a question about the data), notifications bell, Campus Updates, Support.

</details>

<details>
<summary><b>2. Internship form and enrollment (how students come in)</b></summary>

```mermaid
flowchart LR
    M[Form mail to new<br/>NIAT pool student] --> A[/internship-opportunity-form/]
    A --> B{Interested?}
    B -->|Yes| C[Saved with projects<br/>+ résumé PDF]
    B -->|No| D[Saved · pool status<br/>Not Interested]
    C --> E[Pool status → Eligible]
    C --> F[~10 s later: portal account<br/>MERN stack, no batch]
    F --> G[Welcome email<br/>with login]
```

- Fields: NIAT ID, name, email, mobile, university, locations, interested. **Yes** needs at least one project and a résumé (PDF, up to 5 MB).
- Projects appear later on the company's shared profiles page.
- **How it works** page: `/internship-opportunity-form/how-it-works`.
- **Admin › Internship Interest**: every submission, View PDF, enroll by hand if auto-enrollment failed.
- **Site Admin › Internship Form Fields**: edit, add, preview and publish the form's fields.
- **Reminders**: a daily reminder mail to students still *Form pending* (hour and on/off in Settings › Config); *Remind not filled* on the Eligible Pool sends one now.

</details>

<details>
<summary><b>3. Training: batches, classes, course</b></summary>

```mermaid
flowchart LR
    TS[Tech stack] --> CU[Curriculum<br/>day by day]
    B[Batch] --> CU
    B --> S[Live classes<br/>Google Meet]
    S --> R[Recording · transcript<br/>· attendance]
    CU --> L[Student course<br/>content · quizzes · assignments]
    L --> FP[Final project<br/>after the course]
```

| Feature | Who | What it does |
|---|---|---|
| **Batches** | Admin | Groups of students with a tech stack, dates and instructor |
| **Tech Stacks** | Admin | MERN, Python, etc.; students and instructors belong to one |
| **Curriculum** | Admin, Instructor | Each stack's course by day: topics, NxtMock, materials, assignments |
| **Live Classes** | Admin | Schedule a class → Calendar event + Meet, emails to batch, auto-recording. Recording, transcript and attendance fill in by themselves |
| **Course (LMS)** | Student | Course sections, content viewer, quizzes, assignments, unit feedback |
| **Calendar / Attendance** | Student | Upcoming classes and own attendance |
| **Assignments** | Instructor, Admin | Submissions, evaluate and mark |
| **Quiz Results** | Admin | Every quiz, who took and passed it, each student's score |
| **Final Projects** | Admin | Project per stack after the 15-day course, given to a whole batch |
| **Course Feedbacks** | Admin | What students said about each unit |
| **Attendance / Progress** | Admin, Instructor | Attendance across classes; progress ratings |
| **Candidate Pool** | Admin | All students: edit, Student UID, enrollment history, export |

</details>

<details>
<summary><b>4. Readiness: ASE, projects, mock interviews, mentors</b></summary>

`Not started → In training → Training completed → Ready for internship → Interviewing → Selected → Placed`

| Feature | What it does |
|---|---|
| **ASE Pipeline** | Students by readiness stage |
| **Projects** | Projects given to students; **Mentors** button gives a project to mentors |
| **Submissions** | Students' project submissions to review |
| **Mock Interviews** | Schedule practice interviews; students see feedback under *Interview Reports* |
| **Mentor sessions** | Mentor schedules daily Google Meets with a student until the project is done (up to 31) |
| **Daily journal** | Student writes what they built each day; mentor rates it 1–10 with feedback |
| **Learning Reports** | Per student: tech stack, attendance and scores, coloured green / amber / red, export |

</details>

<details>
<summary><b>5. Eligible Pool, job board access, GRIT, flagged students</b></summary>

```mermaid
flowchart LR
    BQ[(BigQuery)] -->|1 AM IST| P[Eligible Pool]
    PM[Pool Manager<br/>add · edit · CSV] --> P
    P --> D[Deals pick<br/>Eligible students]
    P --> JB[Job board access<br/>9:10 AM IST]
    P --> M[Internship form mails]
    P --> CP[Company Portal<br/>candidates]
```

| Status | Gets jobs? | How it gets set |
|---|---|---|
| Form pending | ❌ | New NIAT student; waits for the internship form |
| Eligible | ✅ | Form "Yes", or by hand |
| Placed (+ Placed More Opps = Eligible) | ✅ only with *More Opps* | BigQuery placements |
| Not Interested | ❌ | Form "No" |
| Mint | ❌ | By hand |
| Do not Provided | ❌ | Flagged for GRIT cheating, or by hand |

- **Sync** adds new students and fills only empty values. It never deletes and never overwrites. Admins can also run it from **Actions › Sync with BigQuery**.
- **Opp-Rem-Dur** (opportunity removal): 15/30/45/60 days or a date. The student is left out of new deals, is emailed, and loses **150 GRIT miles** once. The public page `/student/deducted/grit-miles` tracks the Done / Not yet status of those deductions.
- **Job board access**: switches on the Learning Portal jobs section. It runs daily at 9:10 AM or on *Give now*. **Site Admin › Job Board Access** takes pasted user IDs, in batches of 5,000.
- **Flagged Students** (`/flagged-students`): every *Do not Provided* student with the companies they applied to. CRM, ISE and PSM are emailed, and a PSM removes the student from one company's shared profiles or from all of them. Removed students appear struck through on Interviews pages.
- **Pool Manager Dashboard**: pool counts, statuses and recent changes.
- **More actions** per student: edit, form mail, reminder, delete, history.

</details>

<details>
<summary><b>6. Placement pipeline: from deal to shortlist</b></summary>

```mermaid
flowchart TD
    CRP[CRM: Add CRP<br/>hands deal to ISE] --> A
    A[ISE: Job Loading<br/>paste HubSpot deal link] --> B[Fetch deal]
    B --> C[Load job: Learning Portal<br/>Beta, then Prod]
    C --> D[Find Eligible students<br/>skip active Opp-Rem-Dur]
    D --> E[Give job access]
    E --> F[Application window 21 h<br/>emails + AI calls at 10 h and 20 h]
    F --> G[Close → applicants from BigQuery]
    G --> H[AI résumé scoring + ranking]
    H --> I[PSM Shortlist Review]
    I --> J[Shared profiles link<br/>CRM emailed]
    J --> K[Interviews]
```

| Item | Detail |
|---|---|
| **Run modes** | *Automatic* or *Step by step* (approve at: Deal details → Beta → Prod → Give access → Start window) |
| **Deal status** | `Pending → Processing → Waiting for approval → In progress → AI analysis → PSM review → Completed` (or `Failed` / `Stopped`) |
| **NIAT + Academy** | Two lists per deal; the shared link is made as soon as either list is submitted |

**Pages**

| Page | Who | What |
|---|---|---|
| **Job Loading** (`/crm/pipeline`) | ISE | Add a deal, see loading deals and CRP tasks |
| **ISE Pipeline** (`/crm/deals`) | ISE, PSM, Pool Manager, Admin | Every deal by company, HubSpot stage, applied, eligible, review, link |
| **CRM Pipeline** (`/crm/interviews`) | CRM, Admin | Companies and their interview sheets, Company Priority, expected interview week, notes, pins |
| **Deal page** | All above | Overview, Students & Access, logs, approvals, actions |

**Actions on a deal**

| Action | What it does |
|---|---|
| **Boost** | Extra reminder emails or AI calls to students who have not applied |
| **Top-up** | Add students who became eligible during the window |
| **Give access** | Paste user IDs (up to 5,000) to give them the job |
| **Add row / Add students** | Add pool students to the deal's shared sheet by user ID |
| **Extend deadline** | Move the job's *Apply by* and reopen the window as the next round, with no new deal |
| **Expectation set** | Checklist confirmed with the company; AI reads HubSpot calls, notes and emails to tick points |
| **Stop · Retry · Delete** | Control a stuck or failed deal |
| **Import deals** (Admin) | Paste HubSpot deal IDs to bring old deals in as view-only, with their students |
| **HubSpot change** | Job updated; applicants get an update form |
| **Deal cover** (Settings) | An absent CRM's or ISE's deals and To-Do's go to a colleague until a date |

</details>

<details>
<summary><b>7. Shortlist Review (PSM) and the company's shared profiles</b></summary>

```mermaid
flowchart LR
    A[AI ranked applicants] --> B[PSM: Recommended /<br/>Not recommended, reorder]
    S[Students the ISE/CRM added] --> B
    B --> C[Submit list]
    C --> D[Shared profiles link]
    D --> E[Company: Google sign-in<br/>+ allow-list]
    E --> F[Updates round status<br/>per student]
```

- **PSM Dashboard**: deals waiting for review, counts, upcoming interviews.
- **Shortlist Review** (`/psm`): AI score, reasons, résumé, projects. The PSM edits and submits.
- **Shared profiles page** (company): name, mobile, email, résumé, projects, remarks, then status dropdowns (Résumé shortlisting, TR 1, TR 2, HR, MR, Final). The company can add rows and columns. CRM controls which columns are shown to the company.
- Access: Google sign-in with an allow-list, or *anyone with the link*. Visits are counted (our own team is left out).

</details>

<details>
<summary><b>8. Interviews, recordings and AI reports</b></summary>

```mermaid
flowchart LR
    A[Interviews sheet<br/>one per company] --> B[Create Meet<br/>single or group ≤50]
    B --> C[Interview on<br/>Google Meet]
    C --> D[Recording + transcript<br/>every 30 min]
    C --> E[Attendance<br/>live + saved]
    D --> F[AI interview report<br/>per student]
    F --> G[Student emailed<br/>5 min later]
    F --> H[Company reports<br/>PSM · CRM · Content · GRIT]
    F --> HI[Hiring Intelligence<br/>one row per question]
    H --> R[Interview Results:<br/>Selected / Not selected]
```

| Feature | What it does |
|---|---|
| **Interviews sheet** | One per company: shared columns plus internal (lock) columns |
| **Meets** | Individual meets (one by one or all together) or one group meet, invites sent, auto-recording on |
| **Recording / Transcript** | Fill in by themselves after the Meet; several files show as a menu |
| **Attendance** | Who joined, Present / Absent, join and leave times |
| **AI interview report** | Score /100, technical and communication /10, strengths, improvements, every question with answer. No report if the student is not in the transcript |
| **Upload transcripts** | For interviews outside our Meets |
| **Desktop recorder** | *Interview Insight* Windows recorder: connect it once, record an interview, and the MP4 and transcript upload and get a report |
| **Upcoming interviews** | On the CRM dashboard: Students and Companies tabs, *Live now* |
| **Interview alerts** | PSMs and pool managers told when an interview is scheduled |
| **Company reports** | Made once every interview of the company is done. Compared with the team syllabus (Site Admin › Syllabus). Email recipients per team |
| **Interview Results** | CRM and ISE confirm the count and mark each student Selected / Not selected (reason needed) |
| **Interview Insights** (`/insights/interview-reports`) | Every company and student report, filters, search |
| **Report page links** | `/interview-report/<uuid>`: private, cannot be guessed |

</details>

<details>
<summary><b>9. Interview preparation: AI Interview Prep and Student Briefings</b></summary>

```mermaid
flowchart LR
    A[Company interview<br/>questions or AI report] --> B[AI makes topics<br/>+ how to answer]
    B --> C[Guidance meet<br/>meetings.internpath.in]
    C --> D[AI voice guide reads<br/>topics + questions]
    D --> E[Students press Ask<br/>one by one]
    E --> F[Topics emailed<br/>after the meet]
```

- **AI Interview Prep** (`/admin/guidance-meets`): voice meets run by an AI guide with a talking face. Each invitee gets a link and a code, mic test, reminders 30 and 10 minutes before, a chat with abuse filter, and an auto end.
- **Automatic mode** (Settings › Config): after a company's first interview report, a meet is created for the students still to be interviewed.
- **Reference document**: `/reference-guidance-document/...`, the topics and important questions on one page, shareable.
- **Student Briefings** (`/admin/brief-session`): NIAT students who still need the placement brief. *Pending* / *Done* tabs, a group Google Meet, attendance, and mark as done.

</details>

<details>
<summary><b>10. JD Priority</b></summary>

- **JD Priority** (`/crm/jd-priority`): paste a deal link or ID. The AI analyses the Eligible Pool's résumés against the job description and ranks the best fits.
- Each result has a detail page and a report, plus a public link to share.
- Used before or alongside a deal to see who fits best.

</details>

<details>
<summary><b>11. Company Assignments</b></summary>

```mermaid
flowchart LR
    A[CRM/Admin adds assignment<br/>company · deadline · audience] --> B[Students see it<br/>Placement › Company Assignments]
    B --> C[Students submit]
    C --> D[PSM review: priority,<br/>Send / Don't send, remarks]
    D --> E[Send to company →<br/>shared profiles column 'Submitted']
```

- The audience is chosen in steps (deal's students, batches, or IDs). Drafts stay private until sent.
- **Site Admin › Company Assignment Form**: the fields students fill when they submit.
- ISE To-Do's remind about follow-up 24 h and 5 h before the deadline.

</details>

<details>
<summary><b>12. Company Portal (companies.internpath.in)</b></summary>

```mermaid
flowchart LR
    S[Company signs up] --> H[Home: your job roles<br/>from deals]
    H --> C[Browse candidates<br/>filters · résumé]
    C --> SL[Build a shortlist]
    SL --> L[Lead to NxtWave<br/>auto-assigned CRM]
    H --> N[New role request]
    L --> NT[Notifications<br/>+ emails]
```

| Company side | NxtWave side |
|---|---|
| Sign up / sign in, profile | **Signups Data**: new company accounts |
| **Candidates**: Eligible students with a published profile | **Company Candidates**: publish, hide, edit profiles |
| **Shortlists** to submit | **Profile Requests**: submitted shortlists, assigned to a CRM (owner, rotation) |
| **New role** request | **New role hiring**: role requests |
| Job roles and deal review, Companies hired | Settings › Company Portal: Lead Notifications, Talk to NxtWave |
| Notifications (in app + email) | Counts shown beside the menu items |

Students who are placed, paused or no longer Eligible disappear from the portal by themselves.

</details>

<details>
<summary><b>13. To-Do's and CRP tasks</b></summary>

The system raises To-Do's for CRMs and ISEs. Each has a deadline and closes by itself once its work is done.

| To-Do | When | For | Due |
|---|---|---|---|
| Profile Sourcing | A CRP deal is loaded | ISE | 24 h |
| Interview Notification | Interview scheduled | ISE | 3 h before |
| Interview Reconfirmation | Interview within 1 h | ISE + CRM | By the start |
| Profiles Handoff | Shared link made | CRM | 2 h |
| Assignment Follow-up | Company assignment sent | ISE | 24 h / 5 h before deadline |
| Pipeline Sync Check | HubSpot pipelines out of step | ISE / CRM | 1 h |
| Interview Results | Company's interviews done | CRM + ISE | 24 h |
| CRM Report Not Opened / Follow-up | CRM report unread / action items | CRM | 1–3 days |

- **CRP task**: a CRM hands an ISE a HubSpot deal to load (*Add CRP*). The ISE is notified and emailed, and the task is done once the deal is loaded.
- A To-Do can be marked not done, reopened, or **escalated into a Help Desk ticket**. Overdue ones notify once.

</details>

<details>
<summary><b>14. Support: Help Desk, support form, announcements, Campus Events</b></summary>

```mermaid
flowchart LR
    A[Ticket: Topic +<br/>More specifically + Message] --> R{Topic routing}
    R -->|one person| AS[Assigned]
    R -->|several| ALL[Sent to all]
    R -->|none| AD[Admin assigns]
    AS --> D[Reply / internal note]
    ALL --> D
    AD --> D
    D --> E[Resolved · or reopened]
```

| Feature | What it does |
|---|---|
| **Tickets** | Students raise from *Help*, staff from *Support*. Inbox with tabs, search, assign, tags, history, daily reminder |
| **My requests** | Staff follow their own tickets |
| **Public support form** (`/support`) | For people who cannot sign in; reply goes by email |
| **Help Desk Fields** | Topics, options and who each topic goes to |
| **Help Desk Page Access** | Who has the Help Desk and what they can do |
| **CRM Admin** (`/crm/admin`) | CRM Admin tag holders manage CRM users and ticket routing |
| **Email announcements** | Email students or batches (Site Admin) |
| **Updates / Announcements** | News for students in the app, with an unread count |
| **Campus Events** (`/campus-calendar`) | Month calendar of exams, holidays and events per campus |
| **Campus Updates** | Top-bar button for staff: today's and the next 7 days' events |
| **Notifications** | Bell with in-app alerts; email per event on/off in Profile › Notifications |

</details>

<details>
<summary><b>15. Analytics</b></summary>

| Page | What it shows |
|---|---|
| **Report Builder** (`/reports`) | Build tables and dashboards from app data. 6 ready template packs, AI to build a table, filters, share with staff, public link (reports.internpath.in) |
| **Student Job Analytics** | Each student's applications on the Learning Portal (nightly from BigQuery) |
| **Placed Students** | Placements from BigQuery, with details per student |
| **Learning Reports** | Tech stack, attendance and scores per student |
| **Interview Insights** | Student and company interview reports |
| **Hiring Intelligence** | Every interview question asked by companies: company, role, stack, difficulty, data source (Script, Bulk Upload, Auto Sync, Manual Entry). Search, filters, export, page access per action |
| **Ask NXTOPS** (top search) | Ask a question; the AI picks the fields and the app fetches the data |

</details>

<details>
<summary><b>16. Campus views (COS, Coordinator)</b></summary>

- **COS** (`/cos`): every student of their campuses: pool status, GRIT, companies applied, interview rounds, offers, training. *Companies & Drives* per company.
- **Coordinator** (`/coordinator`): their campus and batches: this week's interviews, applications closing soon, students needing attention, drives and reports.
- Built from the pool, applications, HubSpot stages, Meets and AI reports. Admins can open both for any campus.

</details>

<details>
<summary><b>17. Admin tools: Site Admin, Settings, permissions</b></summary>

**Site Admin** (`/admin/site-admin`)

| Group | Pages |
|---|---|
| Users & Access | Staff Users (roles, campuses, tags *CRM Admin* / *PSM Admin*, permissions, more actions) |
| Learning | Curriculum · Assignment Submissions · Quiz Results · Final Projects · Course Feedbacks · Tech Stacks · Attendance · Progress |
| Content Loading | Loading Access: who may load courses from Google Sheets |
| Reports Syllabus | The PSM, GRIT and Content team syllabi for company reports |
| Placement | Company Assignment Form · Job Board Access |
| Internship Interest | Submissions · Internship Form Fields |
| Developers | API Keys & Webhooks · Developer Docs |
| Forms | Create form (like Google Forms) · Form responses (table, CSV or Google Sheet export) |
| Communication & Support | Email announcements · Help Desk Fields · Help Desk Page Access |

**Settings** (`/settings`, admins)

| Section | What |
|---|---|
| BigQuery | Read-only browser of datasets, tables and rows |
| Config | AI model (Gemini / Claude), reminders, guidance meets, candidate pool products, and more |
| Deal cover | Hand an absent person's deals to a colleague until a date |
| Company Portal | Lead Notifications · Talk to NxtWave |

**Other admin features**

- **Page access** (Staff Users › Permissions): give pages and actions per person.
- **Forms** (`/forms/<slug>`): public, student-only (sign-in or email code), deadline, sections.
- **Developers**: read-only API `/api/v1` with scoped keys, and signed webhooks with retries. Docs at api-docs.internpath.in.
- **Content Loading panel** (content-loading-prod.internpath.in): load courses, units, questions, deals and guidance data from Google Sheets.
- **Audit log**: every important change, with who made it and when.

</details>

<details>
<summary><b>18. Public pages (no login, by design)</b></summary>

| Page | Protection |
|---|---|
| `/internship-opportunity-form` | Rate limited, real-PDF check |
| `/support` | Rate limited |
| `/forms/<slug>` | Per form: anyone, or students only |
| `/student/deducted/grit-miles` | Read only; changes need Admin / Pool Manager sign-in |
| Shared profiles | Google sign-in + allow-list (or anyone with link) |
| `/interview-report/<uuid>` | Sealed UUID |
| `/reference-guidance-document/...` | Random token |
| Shared reports (reports.internpath.in) | Token + rate limits |
| Guidance meets (meetings.internpath.in) | Invitation code per person |

</details>

<details>
<summary><b>19. AI in the app</b></summary>

| Feature | Input |
|---|---|
| Résumé scoring + ranking | Résumé + deal skills and description |
| JD Priority | Pool résumés + job description |
| Interview reports | Meet transcript |
| Company reports | All student reports + team syllabus |
| Expectation set | HubSpot calls, notes, emails |
| AI Interview Prep | Company questions → topics; live voice guide |
| Report Builder AI · Ask NXTOPS | Field names and settings (data fetched by our code) |
| Help Desk AI | Ticket text (always Groq) |
| AI calls | NxtDial reminder calls |

Model: Gemini by default; Claude when chosen in *Settings › Config › AI*.

</details>

</details>

---

<a id="intensive-offline"></a>

<details>
<summary><h2>🟦 Intensive Offline</h2></summary>

<br/>

<img src="artifacts/niat-platform/public/brand/intensive-logo.png" alt="NxtWave Intensive" height="36"/>

### 1. What is different

| | NIAT & Academy | Intensive Offline |
|---|---|---|
| Address | `internpath.in/...` | `internpath.in/intensive-offline/...` |
| Students | Have accounts, learn on the app | **No accounts**: placements only |
| Training pages | ✅ | ❌ (Class Tracker instead) |
| Roles | All | Admin, CRM, ISE, PSM, Pool Manager, **PM** |
| Add a deal | Paste link → Submit | Paste link → **Next** → pick the eligibility pool → Submit |
| Shortlist Review | Every PSM sees every deal | **PSM Admin** assigns each deal to a PSM |
| Boost | Emails NIAT + Academy, calls NIAT | Emails and calls its own students |
| Site Admin | Everything | Its own staff, company assignment form, forms, Class Tracker |
| Data | NIAT & Academy tables | Its own tables |

> Admins with both workspaces switch with the logo dropdown at the top of the sidebar. The **server** decides the workspace from the signed-in user, so nobody can read a workspace they do not have.

### 2. Who uses it

| Role | Home page | What they do |
|---|---|---|
| Admin | `/intensive-offline/admin` | Everything in this workspace |
| CRM | `/intensive-offline/crm` | Deals, CRM Pipeline, interviews |
| ISE | `/intensive-offline/crm/pipeline` | Add and load deals, ISE Pipeline |
| PSM (+ PSM Admin tag) | `/intensive-offline/psm/dashboard` | Review applicants; PSM Admins assign deals |
| Pool Manager | `/intensive-offline/pool-manager/dashboard` | Eligible Pool |
| **PM** | `/intensive-offline/class-tracker` | Class Tracker (Intensive Offline only) |

### 3. Pages available

`Dashboard` · `To-Do's` · `Students` (Eligible Students, Class Tracker, Student Job Analytics, Placed Students) · `Internship Opportunities` (Job Loading, ISE / CRM Pipeline, AI Interview Prep, JD Priority, Company Assignments, Shortlist Review) · `Analytics` (Report Builder, Interview Insights, Hiring Intelligence) · `Support` (Tickets) · `CRM Admin` · `Site Admin` · `Settings`

### 4. Adding a deal (with the eligibility pool)

```mermaid
flowchart TD
    A[Paste HubSpot deal link<br/>+ Expected pool, CRM owner, deadline] -->|Next| B[Deal details<br/>kept in the browser]
    B --> C{AI reads tech stack<br/>+ nurturing remarks}
    C -->|Tech role| D[Placement pool ratings<br/>L2 / L3 in the asked skills]
    C -->|Non-tech role| E[Opportunity column<br/>Interested]
    D --> F[Eligible students<br/>count + list]
    E --> F
    G[Completed batches<br/>not rated yet] --> F
    F -->|edit: untick, add IDs| H[Submit]
    H --> I[Job loads; exactly these<br/>students get access]
```

**How the skills are read**

- React.js, react-js, React JS and ReactJS all count as *React*; Node and Express count as *Node*. Small spelling slips are fixed.
- If React is asked for, HTML, CSS and JavaScript are **covered** and not checked separately.
- If only HTML, CSS and JS are asked for, those three are checked. Python + Django + React checks all three. Programming checks programming only.
- "Good to have" and "preferred" skills are shown but not required.
- If the AI is unavailable, the same rules run without it.

### 5. Eligible Pool statuses (Intensive Offline names)

| BigQuery status | Stored as | Gets jobs? |
|---|---|---|
| To Be Placed | Eligible | ✅ |
| Placed More Opps | Placed + Placed More Opps "Eligible" | ✅ |
| Placed | Placed | ❌ |

### 6. Shortlist Review assignment

```mermaid
flowchart LR
    D[Deal reaches review] --> PA[PSM Admin sees every deal]
    PA -->|Assign To| P[PSM]
    P --> N[Email + in-app notice]
    P --> R[Reviews only<br/>assigned deals]
```

### 7. Class Tracker (PM)

- Every batch and its classes by tech stack: what is done, when, and who taught it.
- Views: batches table, board by class timing, tracker grid (sessions × batches), and sessions.
- The dropdown lists (statuses, instructors, remarks) can be edited.
- A full-page version without the menu is at `/class-tracker/full`.
- **Access**: Admins and PMs edit, and choose who else can view or edit.
- First data load: `artifacts/api-server/scripts/portal/import-class-tracker.ts`. It reads three CSVs and runs once against production; run it with `--dry-run` first.

### 8. Its BigQuery data

| Data | BigQuery table |
|---|---|
| Eligible pool (+ PII) | `ccbp_intensive_offline_eligible_users_basic_and_education_with_pii` |
| Placement pool (interview ratings) | `intensive_offline_student_placement_pool` |
| Applications | `ccbp_intensive_offline_users_jobs_with_extra_details` |
| Placements | `intensive_offline_users_placements_details` |

Synced nightly at **1 AM IST** (steps 5–7 of the nightly sync). Copies of some tables are kept in the database schema **`bq_mirror`**. They are never in `public`, so Replit's Publish leaves them alone.

### 9. Same as NIAT & Academy

Interviews, Meets, AI reports, company reports, Interview Results, To-Do's, Help Desk, Report Builder, Hiring Intelligence, JD Priority, Company Assignments and AI Interview Prep all work the same way, on this workspace's own data. See the NIAT & Academy sections above.

</details>

---

<a id="platform"></a>

<details>
<summary><h2>⚙️ Platform &amp; engineering (both workspaces)</h2></summary>

<br/>

### 1. Architecture

```mermaid
flowchart LR
    B[Browser] --> WEB[React app<br/>niat-platform · Vite]
    CO[Company Portal] --> WEB
    WEB -->|/api/*| PORTAL[Training API<br/>portal · TypeScript · Prisma]
    WEB -->|/api/placement/*| JOB[Placement API<br/>jobflow · JavaScript]
    HS[HubSpot] -->|/api/webhooks| JOB
    EXT1[Integrators] -->|/api/v1| PORTAL
    PORTAL --> DB[(PostgreSQL)]
    JOB --> DB
    JOB --> W[Background worker<br/>+ schedules]
    W --> DB
    JOB <--> EXT[BigQuery · Learning Portal<br/>Gemini / Claude · Google<br/>SES · NxtDial · R2 · Sarvam]
```

- **One** Express server (`artifacts/api-server`) runs both APIs, the worker and every schedule.
- **One** PostgreSQL database and **one** React app. The React app also serves the Company Portal, the meetings site, shared reports and Content Loading on their own subdomains.
- Every request runs in a **workspace** (`src/workspace.js`), which the server chooses from the signed-in user.

### 2. Tech stack

| Layer | Tools |
|---|---|
| Web | React, Vite, Tailwind v4, TanStack Query, React Router |
| Server | Node, Express, Zod, Prisma (training), Mongoose models on a Postgres driver (placement) |
| Database | PostgreSQL (`public` + `bq_mirror` schemas) |
| AI | Gemini (default), Claude (option), Groq (Help Desk), Sarvam (voice) |
| Hosting | Replit Reserved VM, pnpm workspace |

### 3. Where the code is

```
artifacts/
  api-server/src/
    index.ts, app.ts        start everything (both APIs, worker, schedules)
    workspace.js            workspaces: who works where
    portal/                 Training API (TypeScript, Prisma): routes/, services/
    jobflow/                Placement API (JavaScript)
      controllers/ routes/  HTTP endpoints
      services/             business logic (deals, pool, AI, interviews, to-dos…)
      workers/              task queue and deal steps
      pgdriver/             Mongoose models stored in Postgres (JSON per record)
      prompts/              every AI prompt as a text file
    unified/                bridges between the two + schema-guard
  niat-platform/src/
    portal/pages/           training, LMS, help desk, admin, class tracker
    jobflow/pages/          placement, interviews, reports, settings
    company/                Company Portal
    core/                   login, layout, workspaces, role homes, page access
lib/db/prisma/              Prisma schema + migrations
docs/                       detailed flow docs (APPLICATION_FLOW.md …)
```

### 4. Data

| What | Where |
|---|---|
| Training (users, batches, sessions, tickets, forms, Class Tracker, Hiring Intelligence…) | Prisma tables in `public` (`lib/db/prisma/schema.prisma`) |
| Placement (deals, jobs, pool, interviews, to-dos…) | JSON records per collection, **one table set per workspace** (`jobflow/pgdriver`) |
| Interview reports | Own table `InterviewReport` |
| BigQuery copies | Schema `bq_mirror`, refreshed nightly |
| Files | Cloudflare R2 (older ones on Cloudinary); internship résumés in the database |
| Users | One `User` table for every role; `workspaces` lists where each works |

### 5. Sign-in and access

```mermaid
flowchart LR
    R[Request] --> S{Signed in?}
    S -->|No| PUB[Public pages only]
    S -->|Yes| WS[Workspace = user's<br/>allowed workspace]
    WS --> ROLE[Role check]
    ROLE --> PAGE[Page access<br/>per person]
    PAGE --> SCOPE[Deal scope<br/>CRM/ISE: own deals<br/>+ deal cover]
```

- Google sign-in, or email + password (students also get a 6-digit email code). Staff can add 2FA. Sessions are httpOnly cookies, and logout revokes the token.
- Every request that changes data needs the `X-Requested-With` header (cross-site guard). CORS allows only listed origins.
- Admins can "view as" a staff user, read only.

### 6. Run it locally

```bash
pnpm install
pnpm --filter @workspace/db run generate
# set artifacts/api-server/.env (names in .env.example)
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/niat-platform run dev
```

> ⚠️ **Never point a local `.env` at the production database** without `LOCAL_READ_ONLY=true`. Without it, the local server starts every worker and schedule against production: emails, HubSpot writes and syncs.

Secrets live only in **Replit Secrets**, and `.env.example` lists every name. Never commit keys, staff emails or student data.

### 7. Deploy (Replit)

```mermaid
flowchart LR
    A[Commit + push<br/>to main] --> B[Replit Shell:<br/>git pull]
    B --> C[post-merge.sh<br/>install · prisma · migrations]
    C --> D[Build API + web]
    D --> E[Republish]
    E --> F{DB changes?}
    F -->|review| G[Back up DB →<br/>Approve and publish]
    G --> H([Live])
```

```bash
git pull origin main
bash scripts/post-merge.sh
pnpm --filter @workspace/api-server run build
pnpm --filter @workspace/niat-platform run build
# then Republish
```

**On the Republish database step**

| You see | Do |
|---|---|
| New tables / columns from your migrations | Approve |
| `DROP TABLE` / `DROP COLUMN` of data you use | **Cancel**, and bring the dev database up to date first |
| "Should X be renamed to Y?" | Pick **No, it is a new table** (unless you really renamed it) |
| Always | **Back up the production database** first |

Do not run the root `pnpm run build`: its type check stops on old errors. Build each app as above.

### 8. Changing the database

1. Edit `lib/db/prisma/schema.prisma`.
2. Add a migration folder `lib/db/prisma/migrations/<timestamp>_<name>/migration.sql` (use `IF NOT EXISTS`).
3. Add the same statement to `artifacts/api-server/src/unified/schema-guard.ts` so production adds it on start.
4. Run `pnpm --filter @workspace/db run generate` and `run deploy` (dev database).

> A schema field **without** a migration breaks every read of that table. Never use `prisma db push`.

### 9. Background jobs

| Job | When |
|---|---|
| Deal task queue | Every 5 s |
| Application reminders (email + AI calls) | 10 h and 20 h into a window |
| Application counts / AI call results | Every 30 min / every 3 min |
| **Nightly BigQuery sync**: pool → placements → job analytics → all placements (NIAT & Academy), the same for Intensive Offline, then `bq_mirror` copies | 1 AM IST; a failed step is retried every 30 min, 3 times |
| Job board access | 9:10 AM IST |
| Internship form mails / daily reminder | Right after new students / daily (Config) |
| HubSpot deal stages | Hourly |
| Meet recordings, transcripts, attendance | Every 30 min (attendance live during the Meet) |
| Interview reports | Every 2 min, one at a time |
| Company reports | About 15 min after a company's interviews are all done |
| AI guidance meets | Every minute (auto meets, reminders, end, topics email) |
| To-Do sweep | Every few minutes |
| Company Portal profiles | Every 15 min |
| Webhook deliveries | Every 10 s, with retries |
| Ticket reminders | Daily after 9 AM |
| Email queue | Continuous, with retries |

All of these run inside the API server, and unfinished work resumes after a restart.

### 10. Integrations

| Service | Used for |
|---|---|
| HubSpot | Deals, owners, stages, activity (expectation set) |
| Learning Portal (Beta / Prod + Django admin) | Jobs, student access, job board access |
| BigQuery | Students, applicants, placements, ratings |
| Gemini / Claude | Every AI step |
| Groq | Help Desk AI |
| Sarvam / Gemini Live | AI guide's voice |
| Google Calendar / Meet / Drive / Sheets | Classes, interviews, recordings, sheets, recorder uploads |
| AWS SES | Every email |
| NxtDial | AI reminder calls |
| Cloudflare R2 | File uploads, guidance avatar frames |

### 11. When something goes wrong

| Problem | First check |
|---|---|
| Deal stuck | Deal page › Logs, then Retry; check the HubSpot / Learning Portal keys |
| Page says "column … does not exist" | A schema change without a migration (see §8) |
| Publish wants to drop tables | Do not approve; see §7 |
| Nightly sync failed | Logs "Nightly sync"; it retries every 30 min, 3 times |
| No recording / report | Google account connected with Meet recordings permission? "No access" means another account hosted it |
| Empty Class Tracker | Run the CSV import against production |
| Health | `GET /api/healthz` |

### 12. Working rules

- Make small, careful changes. Many people use the app every day.
- Type check: run `npx tsc --noEmit -p tsconfig.json` in `artifacts/niat-platform` and in `artifacts/api-server`.
- Tests: `pnpm --filter @workspace/api-server run test:jobflow` and `run test:portal`.
- Commits go to `main` after review; deploy with §7.
- More detail: [`docs/APPLICATION_FLOW.md`](docs/APPLICATION_FLOW.md).

</details>

---

<div align="center"><sub>Keep this file short. Update it in the same commit as the change it describes.</sub></div>
