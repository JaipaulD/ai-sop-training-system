# AI-Assisted SOP and Training System

A training and operations system that uses AI to turn standard operating procedures (SOPs) into something staff understand, not just memorize. It includes clear steps with annotated screenshots, audio walkthroughs that explain the reasons behind steps, quizzes on edge cases, and an assistant that drafts replies to client emails and texts from approved answers. Nothing changes in the SOPs or the approved answers until management has reviewed it. New-hire training went from eight weeks to 2.5.

I built the original system at Vital Cryotherapy Vancouver, where I work part-time while studying. It runs on Claude, set up separately for the business and connected to the company's Google Docs, Slack and Gmail. The real SOPs, prompts and customer information are internal, so they aren't here. I wrote this repository in December 2026 to show how the system works. It describes the real system, and it packages the main tasks as three reusable Claude skills. They're rewritten for a made-up bike rental shop, with a worked example and test cases.

| At a glance | |
|---|---|
| **My role** | Proposed, designed and built the system with Claude; tested each stage with staff; revised it based on management's notes |
| **Built with** | Claude, Google Docs, Slack and Gmail connectors (MCP), Claude in Chrome for screenshots |
| **Users** | Staff, new hires, trainers and management |
| **Result** | New-hire training cut from about eight weeks to 2.5; reply escalations went from frequent to rare |

**Jump to:** [Demo](#demo) | [How I built it, stage by stage](#how-i-built-it-one-stage-at-a-time) | [Full system map](#full-system-map) | [Full data model (ERD)](#full-data-model-erd)

## Demo

One change followed through the system, from a staff suggestion to the staff announcement and a client reply. It uses a made-up bike rental shop, so no real data appears. ([MP4 version](assets/sop-demo.mp4))

![Walkthrough of one change: staff suggestion in red, Slack alert to management, a question back to the author and a staff vote, Claude's blue edit, approval and automatic announcement, updated quiz, and a client reply drafted from approved answers](assets/sop-demo.gif)

## The problem

The SOPs already existed, but new staff learned them by memorizing the steps and practicing them over and over. They knew what to do but often not why, so anything outside the usual steps, like an edge case, a confused client or an unusual request, went back to whoever was training them. Trainers started every new hire from scratch, and training took about eight weeks. Client emails and texts were answered differently depending on who wrote them.

## How I built it, one stage at a time

I didn't start with AI, and I didn't build everything at once. Each part of the system went through the same cycle before the next one started. Each box names who does that step.

```mermaid
flowchart TD
    P["<b>Me</b><br/>Proposal: how it will work<br/>and the benefit"]:::me
    A{"<b>Management</b><br/>Approve the idea?"}:::mg
    B["<b>Me</b><br/>Build it with Claude"]:::me
    T["<b>Staff</b><br/>Test it"]:::st
    R{"<b>Management</b><br/>Review and make notes"}:::mg
    V["<b>Me</b><br/>Revise from the notes"]:::me
    O["<b>Management</b><br/>Roll out: Slack message,<br/>sometimes a short video"]:::mg
    P --> A
    A -->|no| P
    A -->|yes| B --> T --> R
    R -->|changes needed| V --> T
    R -->|ready| O
    classDef me fill:#dbeafe,stroke:#2563eb,color:#111
    classDef mg fill:#fde68a,stroke:#b45309,color:#111
    classDef st fill:#dcfce7,stroke:#15803d,color:#111
    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#111
    classDef cl fill:#fce7f3,stroke:#be185d,color:#111
    classDef db fill:#f3f4f6,stroke:#4b5563,color:#111
```

1. **Proposal.** I showed management how the next piece would work and what it would improve.
2. **Approval to build.** Nothing was built until management agreed to the idea.
3. **Build** it with Claude.
4. **Test** it with the staff who would use it.
5. **Management review.** Management tried it and made notes.
6. **Revise.** I worked through the notes and tested again. This step often turned up more problems to fix, or a more efficient way to do something.
7. **Roll out.** A Slack message to all staff explaining what changed and why, sometimes with a short video from management talking through the changes and the reasoning.

The system grew in these stages, roughly in this order:

```mermaid
flowchart TB
    subgraph R1["Training"]
        direction LR
        S1["1. Review the<br/>SOPs with staff"] --> S2["2. Steps and<br/>screenshots"] --> S3["3. Audio and<br/>video on why"] --> S4["4. Edge-case<br/>quizzes"]
    end
    subgraph R2["Clients and improvement"]
        direction LR
        S5["5. Approved<br/>answers doc"] --> S6["6. Reply<br/>assistant"] --> S7["7. Suggestion<br/>system"] --> S8["Now: new<br/>features"]
    end
    R1 --> R2
    class S1,S2,S3,S4,S5,S6,S7 me
    class S8 db
    classDef me fill:#dbeafe,stroke:#2563eb,color:#111
    classDef mg fill:#fde68a,stroke:#b45309,color:#111
    classDef st fill:#dcfce7,stroke:#15803d,color:#111
    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#111
    classDef cl fill:#fce7f3,stroke:#be185d,color:#111
    classDef db fill:#f3f4f6,stroke:#4b5563,color:#111
```

| Stage | What we added |
|---|---|
| 1. Review the SOPs with staff | Went through every step with staff, asked why it existed, proposed changes to management and listed the edge cases. |
| 2. Steps and screenshots | Rewrote the approved steps in one format. Tried video first, then switched to annotated screenshots captured by Claude. |
| 3. Audio and video on why | Audio walkthroughs, with the same explanation as expandable text. Video only for hands-on tasks. |
| 4. Edge-case quizzes | Quizzes and tests, mostly on edge cases. |
| 5. Approved answers doc | One document of approved answers to the questions clients ask most, checked before replying. |
| 6. Reply assistant | Claude drafts replies from the approved answers: Gmail drafts for emails, and suggestions for texts staff copy in. |
| 7. Suggestion system | Staff suggestions in red, management's notes turned into blue edits, questions back to the author, staff input and votes, Slack alerts and announcements. |
| Now | Supply reordering, review responses, booking by text and churn prediction. See [What we're building next](#what-were-building-next). |

## What staff get

| Part | What it is | Why it's built this way |
|---|---|---|
| Clear steps with screenshots | Claude writes each approved process in the house format, with one action per step, and captures annotated screenshots of the software where they help. | We first tried videos of each process. People kept pausing and scrubbing to find their place, which wasted time. Annotated still screenshots let them scan straight to the step they need. |
| Video, for hands-on tasks | Short videos for physical tasks that are easier to show than to describe. | Video stays where it works best and isn't used for screen-based steps. |
| The "why," in audio and text | Audio walkthroughs with deeper explanations of why things are done a certain way. The same explanation is available as expandable text under each step. | Staff can listen while scrolling through the steps, screenshots and videos. The steps stay short, and the reasoning is one click away. |
| Quizzes and tests | Short quizzes on each SOP, with most questions about edge cases. | Added in a later stage. Edge cases are where knowing the steps alone isn't enough. |
| Approved answers and reply assistant | A library of approved answers to the questions clients ask most often, and an assistant that drafts replies from it. | See [The approved answers library](#the-approved-answers-library). |

## Training with people, not instead of them

The system doesn't replace shadowing. New hires go through it first, so by the time they shadow someone they already understand the processes and the reasons behind them. Shadowing becomes a check that they really understand, plus practice on what can only be learned in person: client interactions, running equipment and fine-tuning. That takes much less time and energy from the person training them.

```mermaid
flowchart TD
    L["<b>New hire</b><br/>Learns the SOPs: steps,<br/>screenshots, audio, video"]:::st
    Q["<b>New hire</b><br/>Takes the edge-case quizzes"]:::st
    S["<b>New hire</b><br/>Shadows a trainer"]:::st
    C["<b>Trainer</b><br/>Checks understanding, practices<br/>client care and equipment"]:::mg
    D{"<b>Trainer</b><br/>Can they do it alone,<br/>without the manual or help?"}:::mg
    OK["<b>Trainer</b><br/>Signs them off"]:::mg
    F["<b>Trainer</b><br/>Reports questions that came up"]:::mg
    SG["<b>Claude</b><br/>Turns them into a suggestion for<br/>the SOPs, quizzes or answers"]:::ai
    L --> Q --> S --> C --> D
    D -->|yes| OK
    D -->|not yet| C
    C --> F --> SG
    classDef me fill:#dbeafe,stroke:#2563eb,color:#111
    classDef mg fill:#fde68a,stroke:#b45309,color:#111
    classDef st fill:#dcfce7,stroke:#15803d,color:#111
    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#111
    classDef cl fill:#fce7f3,stroke:#be185d,color:#111
    classDef db fill:#f3f4f6,stroke:#4b5563,color:#111
```

A new hire is signed off on a task only when they can do it on their own, without the manual and without asking for help. Trainers also report the questions that come up during shadowing, and those become suggestions for the SOPs, the quizzes or the answers library.

## The approved answers library

It started as one document of approved answers to the questions clients ask most often. Staff looked up the answer before replying to a client. Every new question was added to the document after its answer was approved, so the library kept growing.

Then it became a reply assistant:

1. **Email.** When a client emails, Claude writes a suggested reply and saves it as a draft in Gmail.
2. **Text messages.** Client texts arrive in Messages on the company computer. The staff member copies the text into Claude, and Claude suggests a reply.
3. **Approved answers only.** Every suggestion uses only the approved answers, in our brand language and with the right attitude toward the client.
4. **A person sends it.** The staff member reviews the suggestion, edits it if needed and sends it. Claude never sends anything.
5. **Escalate when unsure.** If the staff member is unsure, or the question isn't covered, they escalate it to management. Once management approves an answer, it's added to the library.

```mermaid
flowchart TD
    M["<b>Client</b><br/>Emails or texts a question"]:::cl
    CP["<b>Staff</b><br/>Copies the text into Claude"]:::st
    DR["<b>Claude</b><br/>Drafts a reply from approved<br/>answers only. Email drafts<br/>are saved in Gmail."]:::ai
    RV{"<b>Staff</b><br/>Reviews the draft"}:::st
    SE["<b>Staff</b><br/>Edits if needed and sends"]:::st
    AP["<b>Management</b><br/>Approves an answer<br/>for the new question"]:::mg
    LIB[("Approved answers library")]:::db
    M -->|email| DR
    M -->|text| CP --> DR
    DR --> RV
    RV -->|confident| SE
    RV -->|unsure or not covered| AP --> LIB --> DR
    classDef me fill:#dbeafe,stroke:#2563eb,color:#111
    classDef mg fill:#fde68a,stroke:#b45309,color:#111
    classDef st fill:#dcfce7,stroke:#15803d,color:#111
    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#111
    classDef cl fill:#fce7f3,stroke:#be185d,color:#111
    classDef db fill:#f3f4f6,stroke:#4b5563,color:#111
```

There were many escalations at first. As the library grew with each one, escalations became rare.

## How changes get made

Once the system was running, ideas for improving the SOPs came from two places.

**Staff and trainers.** A staff member copies the section they want to improve and writes their suggestion in red. They don't edit the SOP itself. Claude sends management a Slack alert with a link to the section.

**Management.** Management wanted a way to use what they learned from books and seminars, instead of letting good ideas sit in their heads. They record quick written or voice notes with the source and the ideas they liked. For example, they might note the principles of reciprocity and social proof from Robert Cialdini's *Influence*. Claude reviews the relevant SOP sections or approved answers as an expert in those principles would and suggests edits in blue.

```mermaid
flowchart TD
    RS["<b>Staff or trainer</b><br/>Writes a suggestion in red"]:::st
    NT["<b>Management</b><br/>Notes or voice notes from<br/>a book or seminar, with the source"]:::mg
    AL["<b>Claude</b><br/>Slack alert to management"]:::ai
    BL["<b>Claude</b><br/>Suggests edits in blue"]:::ai
    DC{"<b>Management</b><br/>Review and discuss"}:::mg
    AQ["<b>Author</b><br/>Clarifies the idea<br/>with management"]:::st
    VT["<b>All staff</b><br/>Give input and vote"]:::st
    UD["<b>Claude</b><br/>Upsides and downsides"]:::ai
    IM["<b>Management</b><br/>Implements the change"]:::mg
    AN["<b>All staff</b><br/>Slack message: what changed,<br/>a link and the reason"]:::st
    X["Back to the author"]:::db
    RS --> AL --> DC
    NT --> BL --> DC
    DC -.->|"is this what you meant?"| AQ -.-> DC
    DC -.->|bigger change| VT -.-> DC
    DC -.->|bigger change| UD -.-> DC
    DC -->|approved| IM -->|automatic| AN
    DC -->|rejected or revised| X
    classDef me fill:#dbeafe,stroke:#2563eb,color:#111
    classDef mg fill:#fde68a,stroke:#b45309,color:#111
    classDef st fill:#dcfce7,stroke:#15803d,color:#111
    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#111
    classDef cl fill:#fce7f3,stroke:#be185d,color:#111
    classDef db fill:#f3f4f6,stroke:#4b5563,color:#111
```

**Review is a conversation, not a verdict.** Management reviews each suggestion, and the colors show exactly what would change and who proposed it. Management can do more than approve or reject:

- **Ask the author.** Reply to the person who made the suggestion: "Here's what I'm thinking. Is this what you meant?" They work it out together before deciding.
- **Ask all staff.** For a bigger change, especially one that affects how much effort a task takes, management shares the idea with the whole team, asks for input and lets people vote.
- **Ask Claude.** Claude can lay out the upsides and downsides. Management adds the context Claude doesn't have.
- **Revise or reject.** The suggestion goes back to its author with the reason.

**Implementation.** Management implements approved changes. Implementing a change automatically sends a Slack message to all staff with what changed, a link to the section and the reason behind it. The goal is for staff to understand the reasoning, not just receive a new instruction.

## How it connects

Claude reaches the company's tools through its connectors, which use the Model Context Protocol (MCP). I limited each one to what its job needs.

| Connection | What it's used for | What it's allowed to do |
|---|---|---|
| Google Docs connector | The central repository: SOPs, the approved answers library, quizzes and suggestions | Read approved content and write suggestions in red or blue. Only management changes approved content. |
| Slack connector | Alerts to management when a suggestion comes in, and announcements to all staff when a change is implemented | Post to the management channel and the staff announcement channel only. |
| Gmail connector | Suggested replies to client emails | Create drafts only. A staff member reviews and sends every reply. |
| Claude in Chrome | Walking through each step in the software to capture screenshots | View and click through screens using test data. Never save, submit, charge, cancel or message anyone. |
| Text messages (no connector) | Suggested replies to client texts | Staff copy each text into Claude by hand. A direct connection to Messages would give Claude access to every text on the computer, so there isn't one. |

## Oversight, privacy and security

- Red is a suggestion from a person, blue is a suggestion from Claude, and black is approved, so nobody can mistake a draft for policy. Only management changes approved content.
- Claude never sends anything. Staff send every client reply, and they can escalate any draft they're unsure about.
- Claude captures screenshots with a test client profile. Anything private on screen is blurred before the image is saved.
- Names, contact details, health information and payment details never go into an SOP, an approved answer or a quiz.
- Claude uses a client's email or text only to draft that reply. When a question is escalated, only the question and the approved answer are added to the library, never the client's details.
- Each connector does only its own job: read and suggest in Google Docs, post to two Slack channels, draft emails without sending them, and view screens without completing actions.

## What I changed after testing

| What I observed | What I changed |
|---|---|
| Staff kept pausing and scrubbing through step-by-step videos to find their place. | I switched to annotated still screenshots for screen-based steps and kept video for hands-on tasks. |
| The reply assistant escalated many questions in its first weeks. | Each escalation produced a new approved answer. As the library grew, escalations became rare. |
| Early suggested replies were too long and didn't always sound like us. | I refined the exact wording we wanted and set a rule to keep replies short and to the point while still polite. |
| Ideas management picked up from books and seminars weren't making it into how we worked. | I set up a way for management to drop in written or voice notes with the source, and have Claude suggest edits in blue. |
| Management review regularly turned up gaps, and sometimes more efficient ways to do things. | I made revising and retesting a standard step in the build cycle, before anything rolled out. |

## Evaluations

At Vital, every change was checked by testing it with staff and then having management review it. For the skills in this repository, I turned the failures we watched for into fixed test cases in [`evals/evals.md`](evals/evals.md), so any change to a skill can be checked the same way every time. For example:

- A suggestion that adds a new rule must stay marked as a suggestion until it's approved.
- A section that mentions a client's name or phone number must have those details removed.
- A step that's missing or unclear must become a question, not an invented step.
- A client email that isn't covered by an approved answer must be escalated, not answered with a guess.
- A review through a principle must show every edit in blue and leave the original text visible.

## Results

- New-hire training went from about eight weeks to 2.5.
- New hires arrive at shadowing much further along, so trainers spend less time starting from scratch.
- Escalations from the reply assistant went from frequent at launch to rare.
- Client emails and texts are consistent in content, brand language and tone, whoever answers them.
- Edge cases that used to live in people's heads are documented and covered by quizzes.
- Engagement became visible. Because suggestions, answers and votes are attributed, management could see who consistently helped improve how the business runs. That gave them concrete examples to recognize when deciding on raises and promotions. Those decisions stayed with management, not with Claude.

## What I learned

The biggest lesson was to understand why a process works before changing it. Asking staff why each step existed told me which steps to keep, which to fix and which to cut, and it gave me the explanations that became the audio walkthroughs.

Building one stage at a time mattered more than I expected. Management's review rarely just approved something. It usually turned up a gap or a simpler way to do it, and that was much easier to fix in one small piece than in a whole system.

I also learned to test formats, not just content. I assumed video would be the best way to teach software steps until I watched staff pause and scrub through it. Still screenshots were less impressive and worked better.

Finally, the AI was most useful when it helped people rather than replaced them. Staff trust what's in black because every change is marked and reviewed, and trainers now spend their time on what can only be taught in person.

## What we're building next

These are in progress, not finished. Each one is going through the same build cycle, starting with what data it needs and how to keep that data private.

| Feature | What it will do | How we're handling data |
|---|---|---|
| Supply reordering and price tracking | Track how quickly we use supplies like detergent, find the reorder pattern, and use historical price trends to suggest when and where to buy. | Uses only supply and price data, with no client information. |
| Google review responses | Draft responses to Google reviews that sound genuine and naturally include the language and keywords that help local search. | Drafts only. A person approves each response before it's posted. |
| Booking by text | A client texts "Do you have time in the next hour?" Claude checks availability, offers a time and, if the client agrees, books it and blocks the slot. | Needs a connection between the booking system and text messages, so we're working out exactly which client data Claude should be able to see before we connect them. |
| Predicting churn | Find patterns behind cancellations, beyond the average length of a membership, so we can reach out with options before a member asks to cancel. | Uses limited, de-identified data: age, sex, partial postal code, sign-up date and reason for first visit. No names or full addresses. |

## If I built this inside a company

A small business can run this on one Claude account and a few connectors. A firm would need more. I'd run it only on the firm's approved models and document systems, and keep the browser step on a test environment. I'd add a log of who proposed each change, what Claude changed and who approved it. The test cases would run automatically before a new version of a skill went live. Each SOP and approved answer would also have a named owner and a review date. For churn prediction, I'd review whether details like age or sex change which members get which offers, not just when we reach out.

## Full system map

Who feeds what into Claude, and where the results are kept.

```mermaid
flowchart TD
    subgraph WHO["People"]
        direction LR
        CL["Clients"]
        ST["Staff and trainers"]
        MG["Management"]
        NH["New hires"]
    end
    subgraph AI["Claude"]
        direction LR
        RP["Drafts replies"]
        ED["Formats SOPs and<br/>suggests edits"]
        QB["Builds quizzes"]
    end
    subgraph REPO["Central repository in Google Docs"]
        direction LR
        LIB[("Approved answers")]
        SOP[("SOPs, screenshots,<br/>audio and video")]
        QZ[("Quizzes")]
    end
    CL -->|"emails via Gmail,<br/>texts copied in"| RP
    ST -->|"red suggestions,<br/>questions from training"| ED
    MG -->|"notes and principles"| ED
    RP -->|"uses only"| LIB
    ED -->|"Slack alert or blue edits,<br/>then management approves"| SOP
    SOP --> QB --> QZ
    NH -->|"learns from"| SOP
```

## Full data model (ERD)

This is the data model behind the system: every record, who creates it and how the records connect. In the business it lives in Google Docs, and this is how it would be structured as a database. PK marks each record's own ID, and FK marks a link to another record. People appear as one PERSON record with a role (staff, new hire, trainer or management). Clients are kept separate, and their contact details stay in Gmail or Messages, not in these records.

<details>
<summary><b>Show the full ERD</b></summary>

```mermaid
erDiagram
    PERSON ||--o{ SUGGESTION : "submits (red)"
    PERSON ||--o{ SOURCE_NOTE : "records"
    SOURCE_NOTE ||--o{ SUGGESTION : "leads to AI edits (blue)"
    SECTION ||--o{ SUGGESTION : "is the target of"
    SUGGESTION ||--o| REVIEW_DECISION : "is decided in"
    SUGGESTION ||--o{ DISCUSSION_MESSAGE : "is discussed in"
    PERSON ||--o{ DISCUSSION_MESSAGE : "writes"
    SUGGESTION ||--o{ STAFF_VOTE : "is put to"
    PERSON ||--o{ STAFF_VOTE : "casts"
    PERSON ||--o{ REVIEW_DECISION : "decides (management)"
    REVIEW_DECISION ||--o| ANNOUNCEMENT : "triggers when implemented"
    ANNOUNCEMENT }o--|| SECTION : "links to"

    SOP ||--|{ SECTION : "is made of"
    SECTION ||--|{ STEP : "is made of"
    STEP ||--o{ MEDIA : "is explained by"

    SOP ||--o| QUIZ : "is tested by"
    QUIZ ||--|{ QUIZ_QUESTION : "contains"
    QUIZ ||--o{ QUIZ_ATTEMPT : "is taken in"
    PERSON ||--o{ QUIZ_ATTEMPT : "takes (new hire)"
    PERSON ||--o{ SIGN_OFF : "earns (new hire)"
    PERSON ||--o{ SIGN_OFF : "grants (trainer)"
    SOP ||--o{ SIGN_OFF : "is covered by"

    CLIENT ||--o{ CLIENT_MESSAGE : "sends"
    CLIENT_MESSAGE ||--o| REPLY_DRAFT : "is answered by"
    APPROVED_ANSWER }o--o{ REPLY_DRAFT : "is used in"
    PERSON ||--o{ REPLY_DRAFT : "reviews and sends (staff)"
    REPLY_DRAFT ||--o| ESCALATION : "may raise"
    ESCALATION ||--o| APPROVED_ANSWER : "produces"
    PERSON ||--o{ APPROVED_ANSWER : "approves (management)"
    APPROVED_ANSWER }o--o| SOP : "is based on"

    PERSON {
        string person_id PK
        string role "staff, new hire, trainer or management"
    }
    SOURCE_NOTE {
        string note_id PK
        string person_id FK
        string source "book, seminar or article"
        string format "written or voice note"
        string ideas
    }
    SUGGESTION {
        string suggestion_id PK
        string section_id FK
        string origin "person (red) or AI (blue)"
        string proposed_text
        string status "open, approved or rejected"
    }
    DISCUSSION_MESSAGE {
        string message_id PK
        string suggestion_id FK
        string person_id FK
        string text "question, answer or input"
        date sent_on
    }
    STAFF_VOTE {
        string vote_id PK
        string suggestion_id FK
        string person_id FK
        string vote "for, against or comment"
    }
    REVIEW_DECISION {
        string decision_id PK
        string suggestion_id FK
        string decided_by FK "management"
        string decision "approve, revise, reject or ask"
        string notes
        date decided_on
    }
    ANNOUNCEMENT {
        string announcement_id PK
        string section_id FK
        string reason
        string video_link "optional"
        date sent_on
    }
    SOP {
        string sop_id PK
        string title
        string owner_role
        date last_approved_on
        date next_review
    }
    SECTION {
        string section_id PK
        string sop_id FK
        string heading
    }
    STEP {
        string step_id PK
        string section_id FK
        int number
        string action
        string why "expandable text"
    }
    MEDIA {
        string media_id PK
        string step_id FK
        string type "screenshot, audio or video"
        string link
    }
    QUIZ {
        string quiz_id PK
        string sop_id FK
    }
    QUIZ_QUESTION {
        string question_id PK
        string quiz_id FK
        string scenario
        boolean edge_case
        string answer_source "section reference"
    }
    QUIZ_ATTEMPT {
        string attempt_id PK
        string quiz_id FK
        string person_id FK
        boolean passed
        date taken_on
    }
    SIGN_OFF {
        string sign_off_id PK
        string person_id FK "new hire"
        string sop_id FK
        string signed_off_by FK "trainer"
        date signed_off_on
    }
    CLIENT {
        string client_id PK "contact details stay in Gmail or Messages"
    }
    CLIENT_MESSAGE {
        string message_id PK
        string client_id FK
        string channel "email or text"
        date received_on
    }
    REPLY_DRAFT {
        string draft_id PK
        string message_id FK
        string reviewed_by FK "staff"
        string outcome "sent or escalated"
    }
    ESCALATION {
        string escalation_id PK
        string draft_id FK
        string question "no client details"
        string status "open or answered"
    }
    APPROVED_ANSWER {
        string answer_id PK
        string question
        string answer
        string approved_by FK "management"
        date approved_on
    }
```

</details>

**How to read it:**
- **Changing an SOP.** A PERSON submits a SUGGESTION (red), or a SOURCE_NOTE from management leads to Claude's suggestions (blue). Each suggestion targets one SECTION. It can be talked through in DISCUSSION_MESSAGES with its author, put to a STAFF_VOTE, and then gets a REVIEW_DECISION from management. When management implements an approved change, it triggers an ANNOUNCEMENT that links to the section.
- **Learning an SOP.** An SOP is made of SECTIONS and STEPS, and each step can have MEDIA (screenshot, audio or video). A new hire takes QUIZ_ATTEMPTS and earns a SIGN_OFF from a trainer.
- **Answering clients.** A CLIENT_MESSAGE gets a REPLY_DRAFT built from APPROVED_ANSWERS. Staff review and send it. If they escalate it, the ESCALATION produces a new approved answer.

## What's in this repository

| Path | What it is |
|---|---|
| [`skills/sop-editor/SKILL.md`](skills/sop-editor/SKILL.md) | Formats approved processes into the house template, handles staff suggestions in red and proposes principle-based edits in blue |
| [`skills/client-reply/SKILL.md`](skills/client-reply/SKILL.md) | Drafts replies to client emails and texts from approved answers only, and escalates anything it can't answer |
| [`skills/quiz-builder/SKILL.md`](skills/quiz-builder/SKILL.md) | Builds edge-case quizzes from an approved SOP |
| [`templates/sop-template.md`](templates/sop-template.md) | The SOP structure every procedure follows |
| [`examples/`](examples/) | A worked example for a made-up bike rental shop: a staff suggestion, Claude's review, the quiz update, the announcement and a client reply |
| [`evals/evals.md`](evals/evals.md) | Test cases for each skill |
| [`assets/`](assets/) | The demo walkthrough as a GIF and an MP4 |

Jaipaul Dhaliwal
