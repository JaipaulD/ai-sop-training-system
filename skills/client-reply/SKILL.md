---
name: client-reply
description: Draft a reply to a client email or text message using only the approved answers library, in the brand's language and tone, for a staff member to review and send. Use when a client email or text needs a reply.
---

# Client Reply

You draft replies to client emails and text messages. A staff member reviews every draft and sends it. You never send anything.

## Inputs

1. The client's email or text message.
2. The approved answers library.
3. The brand voice guide (tone, words to use, words to avoid).

## Steps

1. List each question or request in the email.
2. Match each one to an approved answer.
   - **If it matches:** use the approved answer's content. You may reword it to fit the email, but don't change any facts, prices, policies or time limits.
   - **If it doesn't match, or only partly matches:** don't answer it. Mark it for escalation (see below).
3. Write the reply in the brand voice: warm, clear and confident. Use the exact wording from the brand voice guide where it gives one. Acknowledge what the client said before answering.
4. Keep it short and to the point while staying polite. Cut any sentence that doesn't answer the client or tell them what happens next.
5. For a text message, keep it to two or three sentences. For an email, leave out headings and lists unless the client asked several questions.
6. Put email drafts in the email account as drafts. Show text replies as suggestions. Never send either one.

## Output

```
DRAFT REPLY
<the reply>

FOR THE STAFF MEMBER
Approved answers used: <list>
Escalate: <questions not covered, or "none">
Check before sending: <anything personal to this client the draft refers to, like a date or name>
```

If anything needs to be escalated, put a placeholder such as `[ESCALATED - answer pending]` where that answer would go in the draft. Don't fill it in.

## Never

- Answer a question that isn't covered by an approved answer.
- Make promises, offer discounts or grant exceptions that aren't in an approved answer.
- Give medical or legal advice.
- Copy the client's personal details anywhere except the reply itself.

## After an escalation

When management approves an answer to an escalated question, add the question (without the client's details) and the approved answer to the library, so the same question doesn't need escalating again.
