# Worked example: Harbourline Bike Rentals (made-up business)

This example follows one change through the system, from a staff suggestion to the staff announcement, using all three skills.

---

## 1. The approved SOP section (black)

**5.1 Extend a rental**
1. Open **Rentals > Active**.
2. Find the rental by the customer's name or bike number.
3. Check whether the bike is reserved after the current rental ends.
4. If the bike is free, select **Extend** and choose the number of hours.
5. Charge the extension at the hourly rate.
6. Tell the customer their new return time. Use Script 1.

**5.2 Edge cases**
- **If the bike is reserved after the current rental:** don't extend it. Offer a different bike. Use Script 2.

---

## 2. A staff suggestion (red)

A counter staff member copied step 5 and wrote:

> 5. Charge the extension at the hourly rate. `[RED - suggestion]` For extensions over 3 hours, charge the half-day rate instead. It's cheaper for the customer once they pass 3 hours, and they keep asking us why it costs more than a half-day rental.

---

## 3. The review packet (`sop-editor`, Mode 2)

**Slack alert to management**
> New suggestion on **Rental extensions, step 5.1.5**, from counter staff: charge the half-day rate for extensions over 3 hours instead of the hourly rate. [Link to section]

**What else would change if it's approved**
- Approved answer "How much does it cost to extend?" in the answers library.
- Quiz question 3 for this SOP.

**Upsides and downsides** (management asked for these)
- Upside: removes a pricing complaint staff hear often.
- Upside: matches what a customer would pay for a new half-day rental, so the price feels fair.
- Downside: lowers revenue on longer extensions.
- Question: How many extensions run over 3 hours? Answering that would show how big the revenue change is.

**A question back to the author** (management asked Claude to draft it)
> Here's how I read your suggestion: once an extension goes past 3 hours, we stop charging hourly and charge the half-day rate for the whole extension. Is that what you had in mind, or did you mean only the hours past 3?

> **Staff member:** The whole extension. That's what customers expect, since it's what a new half-day rental would cost.

**Asking all staff for input** (a pricing change affects everyone at the counter)
> **Proposed change: extension pricing.** For extensions over 3 hours, charge the half-day rate instead of the hourly rate. This changes what you quote at the counter and by text. Vote for or against, or add a comment, by Friday.
>
> Result: 6 for, 1 against. The one comment asked for a printed rate card at the counter, which was added.

---

## 4. A principle review (`sop-editor`, Mode 3)

**Management note (transcribed from a voice note):** "Source: *Influence* by Robert Cialdini. The idea I liked is social proof. People feel better about a choice when they hear others make it too. Can you look at our scripts for when we have to change someone's plans?"

**Request:** Review Script 2 using the note above.

**Principle, restated:** People are more comfortable with a choice when they know others like them have made it.

**Script 2: The bike is reserved**
> "I'm sorry, that bike is booked after you. I can switch you to another one."
>
> `[BLUE - AI suggestion]` "That bike's booked right after you, but I can switch you to the [model]. It's the one most of our riders pick for the seawall."

*How it applies the principle:* It tells the customer that other riders choose the replacement bike, so switching feels like a normal choice rather than settling for less. *Only use this if it's true.*

---

## 5. After approval: quiz and announcement

Management discussed both suggestions, approved them and implemented them. Implementing the change sent the Slack announcement automatically, and the quiz was updated to match.

**Updated quiz question (`quiz-builder`)**
> 3. A customer wants to keep their bike for 4 more hours. What do you charge?
> a) 4 hours at the hourly rate  b) The half-day rate  c) A full-day rate
> Answer: b. Source: 5.1, step 5

**Staff announcement in Slack**
> **Updated: Rental extensions (5.1, step 5).** Extensions over 3 hours are now charged at the half-day rate. [Link to section]
> Why: customers were paying more to extend than they would for a new half-day rental, and it was one of our most common complaints at the counter. Please also review the new Script 2 for when a bike is reserved.

---

## 6. A client email (`client-reply`)

**Client email**
> Hi, I've got a bike until 2pm today. Can I keep it until 6? And do you rent child seats?

**Draft reply**
> Hi there,
>
> Thanks for riding with us today! Yes, you can keep your bike until 6pm as long as it isn't booked after you. Since that's an extension of more than 3 hours, it's charged at our half-day rate. Just reply to confirm, and we'll take care of it.
>
> `[ESCALATED - answer pending]`
>
> Enjoy the rest of your ride,
> Harbourline Bike Rentals

**For the staff member**
- Approved answers used: "Extending a rental", "Extension pricing"
- Escalate: child seats (not in the approved answers library)
- Check before sending: confirm the bike isn't reserved after 2pm.
