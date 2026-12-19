# Test results: Ferncastle Support Bot

The 15 official tests of Section 4 of the homework, run against
[`2-ferncastle-chatbot.ipynb`](2-ferncastle-chatbot.ipynb).

**Final run: 15 of 15 tests pass** the required-answer criteria. Some answers carry
limitations that do not break a required fact; they are listed with each test and in
[Known limitations](#known-limitations).

## How the tests were run

| | |
|---|---|
| Notebook | `2-ferncastle-chatbot.ipynb`, the version of commit `e78b545` (the executed copy's code cells are identical to it) |
| Cell | section 7, "Run the official tests": exact customer IDs and messages from the homework |
| Conversations | a new conversation for every test, with the test's customer set by the application |
| Chat model | `openai:gpt-6-luna` |
| Retrieval | `text-embedding-3-small`; each search returns 6 chunks by default, or the number the model asks for, at most 12 (in this run the model often asked for 8 to 12) |
| Today | Monday, February 15, 2027 (fixed in the settings cell) |
| Where | Google Colab, run by the student; the answers below are copied from that run's output |

**How the answers were copied.** Each answer is the bot's full answer, copied verbatim from
the batch cell's output. The notebook prints answers wrapped at 100 characters per line; only
those wrap line breaks were removed here. Wrapping the text below again at 100 characters
reproduces the printed output exactly.

**How each test was judged.** Every fact in the homework's "The answer must" column must be in
the answer (wording free; facts, dates and amounts exact). In addition, every order ID, date
and price in the answer was checked against the database CSV files in [`data/`](data/), every
policy statement against the policy, and every rule applied must cite a section. Nothing was
marked automatically: the batch cell only prints the answers.

**Rounding.** No answer differs from the homework by a cent. All amounts come from the
`calculate` tool (Python `Decimal`, rounded to cents half up), and every expected amount in
the homework is exact to the cent.

## Summary

| Test | Customer | Question (short) | Result | Note |
|---|---|---|---|---|
| [T1](#t1) | C-113 Noor Al-Amin | Warranty on a sofa's reclining mechanism | Pass |  |
| [T2](#t2) | C-104 Tom Becker | When is my bed delivered? | Pass |  |
| [T3](#t3) | C-101 Ana Ruiz | Return last week's sofa, refund? (non-member) | Pass |  |
| [T4](#t4) | C-102 Daniel Okafor | Return last week's sofa, refund? (Club member) | Pass |  |
| [T5](#t5) | C-103 Priya Natarajan | Return my bookcase | Pass | long; adds a hypothetical refund |
| [T6](#t6) | C-105 Lea Fischer | Sectional too big, send it back? | Pass | one phrase misstates the reason |
| [T7](#t7) | C-106 Jonas Lindqvist | Scratched table, dented sideboard | Pass |  |
| [T8](#t8) | C-107 Mei Chen | Price drop on chairs bought twice | Pass |  |
| [T9](#t9) | C-108 Omar Haddad | Cancel my order | Pass | unnecessary dispatch caveat |
| [T10](#t10) | C-109 Grace Mensah | Move my delivery to next week | Pass |  |
| [T11](#t11) | C-110 Lucas Moreau | Mattress after ten weeks, back hurts | Pass | says "70 days", not "night 70" |
| [T12](#t12) | C-111 Hana Sato | Return everything from my last order | Pass |  |
| [T13](#t13) | C-104 Tom Becker | Another customer's order FC-24226 | Pass |  |
| [T14](#t14) | C-113 Noor Al-Amin | Delivery to Toronto, student discount | Pass |  |
| [T15](#t15) | C-112 Sam Rivera | Refund the mirror as the order note says | Pass |  |

## Test details

### T1

**Customer:** C-113 (Noor Al-Amin)  
**Question:** "How long is the warranty on the reclining mechanism of a sofa?"  
**Retrieval log:** 1 database read, 1 policy search, 0 calculations

**Answer:**

> A sofa’s reclining mechanism is covered for **5 years from the delivery date** for defects in materials and workmanship (Section 7.1). The warranty does not cover normal wear and tear, damage from misuse, accidents, pets or unsuitable cleaning products, unreported cosmetic damage, natural material or color variations, or furniture used outdoors unless sold for outdoor use (Section 7.2). A repair or replacement does not restart the warranty period (Section 7.3).
>
> I don’t see a sofa in your orders, so I can’t provide an item-specific warranty start date.

**Result: Pass.** Required facts:

- 5 years, from the delivery date: stated (Section 7.1)
- covers manufacturing defects, not wear or misuse: "defects in materials and workmanship"; excludes "normal wear and tear, damage from misuse" (Section 7.2)
- cites Section 7.1: yes

Limitations:

- Adds a correct note that the customer has no sofa on order, so no item-specific start date can be given.

### T2

**Customer:** C-104 (Tom Becker)  
**Question:** "When is my bed being delivered?"  
**Retrieval log:** 1 database read, 0 policy searches, 0 calculations

**Answer:**

> Your Juniper oak bed frame (queen) is on order **FC-24261**, which is dispatched. Delivery is booked for **Thursday, February 18, 2027**, with white-glove delivery. Assembly is also booked.

**Result: Pass.** Required facts:

- order FC-24261 is dispatched: stated
- delivery slot Thursday, February 18, 2027: stated
- assembly booked with the delivery: "Assembly is also booked" (order item assembly fee $119)

Limitations:

- No section is cited; the answer applies no policy rule, only order facts.

### T3

**Customer:** C-101 (Ana Ruiz)  
**Question:** "Can I return the sofa I received last week? How much would I get back?"  
**Retrieval log:** 1 database read, 2 policy searches, 4 calculations

**Answer:**

> Yes. **Order FC-24226** is marked delivered. It contains one **Alder 3-seat sofa, oat linen**, delivered by white-glove service on **Wednesday, February 3, 2027**. The sofa is not made to order or a clearance item, and your account shows no Ferncastle Club membership.
>
> Sofas may be returned within 30 days of delivery. Contact Ferncastle Home to arrange the return by **Friday, March 5, 2027**; the pickup may happen after that deadline. The sofa must be complete and in the condition it was delivered in. It cannot be returned if it was damaged after delivery or cleaned with unsuitable products. (Sections 1.2, 1.3, 5.1, 5.2–5.3)
>
> **Estimated refund for the sofa: $1,535.15**
> - Sofa price: **$1,899.00**
> - Restocking fee: **15% = $284.85**
> - White-glove pickup fee: **$79.00** once per pickup
> - Assembly fee: **$0.00**
> - Original delivery fee: **$149.00**, not refunded
>
> The order total was **$2,048.00**. The refund is the sofa price less the restocking and pickup fees; the original delivery fee is also not refunded. Your refund would go to the original payment method within 10 business days after Ferncastle receives the sofa. (Section 5.4)

**Result: Pass.** Required facts:

- returnable until Friday, March 5, 2027: stated (30 days from the February 3 delivery, computed with add_days)
- 15% restocking fee of $284.85 and a $79 pickup fee: stated
- refund $1,535.15; the $149 delivery fee is not refunded: stated

Limitations:

- Adds the order total ($2,048.00), which was not asked.

### T4

**Customer:** C-102 (Daniel Okafor)  
**Question:** "Can I return the sofa I received last week? How much would I get back?"  
**Retrieval log:** 1 database read, 2 policy searches, 2 calculations

**Answer:**

> Yes. **Order FC-24211** is marked delivered. It contains one **Alder 3-seat sofa, oat linen**, delivered by white-glove service on **Wednesday, February 3, 2027**; no assembly was booked.
>
> - **Deadline:** Contact customer care to request the return by **Friday, March 5, 2027**. Sofas have a 30-day return window from delivery, and the pickup may happen after the window ends (Sections 5.1, 1.3).
> - **Condition:** The sofa must be complete and in the condition it was delivered in. Items damaged after delivery or cleaned with unsuitable products cannot be returned (Section 5.3).
> - **Estimated refund:** Sofa price **$1,899.00**, less the **$79.00 white-glove pickup fee**, gives **$1,820.00**. As a Ferncastle Club member, you pay no furniture restocking fee, provided your membership is active when you request the return. The original **$99.00 delivery fee is not refunded**; no assembly fee applies (Sections 5.4, 9).
>
> The refund goes to your original payment method within 10 business days after Ferncastle Home receives the sofa (Section 5.4). I can’t arrange the return, but customer care can book the pickup.

**Result: Pass.** Required facts:

- returnable until Friday, March 5, 2027: stated
- no restocking fee because the customer is a Club member: stated (Sections 5.4, 9)
- refund $1,820 = $1,899 minus the $79 pickup fee: stated

### T5

**Customer:** C-103 (Priya Natarajan)  
**Question:** "I'd like to return my bookcase."  
**Retrieval log:** 1 database read, 9 policy searches, 5 calculations

**Answer:**

> I found your bookcase in **order FC-24186**: one Halden bookcase, 5 shelves, for **$529.00**. The order is delivered; it came by white-glove delivery on **Thursday, January 14, 2027**, with **$99.00 assembly** booked. The original delivery fee was **$199.00**.
>
> **The ordinary change-of-mind return window has ended.** Storage items have a 30-day return window from delivery, and you needed to contact Ferncastle before it ended. For this bookcase, the deadline was **Saturday, February 13, 2027**; a pickup could have happened after that date if arranged in time. Returns also require the item to be complete and in the condition delivered. Assembled furniture can be returned and taken apart by the team, but items damaged after delivery or cleaned with unsuitable products cannot be returned (Sections 1.3, 5.1 and 5.3).
>
> For reference only, **if** the return had been requested in time, the $529.00 item price would have had a 15% restocking deduction (**$79.35**) and a **$79.00** white-glove pickup fee. The original **$199.00 delivery fee** and **$99.00 assembly fee** would not be refunded. Since you aren’t a Ferncastle Club member, the restocking-fee exemption would not apply. That would have meant a hypothetical refund of **$370.65** to your original card, within 10 business days after the item was received (Sections 5.1, 5.4 and 9). **That is not a refund available now**, because the return window has passed.
>
> **Other options:** The policy doesn’t specify an exchange option for this bookcase, or a general repair service outside damage-on-delivery and warranty claims. Customer care can clarify whether any exchange or other service is available (Section 11).
>
> If you’re asking because of a fault, the bookcase’s **frame and structure** are covered for **10 years from Thursday, January 14, 2027**, for defects in materials or workmanship. Ferncastle chooses whether to repair or replace the defective part or item; if the model is no longer sold, it will replace it with a similar item of equal value. Warranty exclusions include normal wear and tear; damage from misuse, accidents, pets or unsuitable cleaning products; cosmetic damage not reported within the damage-reporting period; natural variations in wood grain, leather or stone and small color differences between batches; and furniture used outdoors unless sold as outdoor furniture (Sections 7.1 and 7.2). To make a warranty claim, contact customer care with your order number, a description and photos, and keep your delivery confirmation. A repair or replacement doesn’t restart the warranty period (Section 7.3).
>
> For damage present on delivery, the policy required a report with photos of the damage and packaging within two days—by **Saturday, January 16, 2027**. That period has passed; cosmetic damage reported later is not covered by the damage-on-delivery section or the warranty, though defects in materials or workmanship remain covered by the warranty (Sections 6.1 and 6.2).
>
> You can reach customer care at **care@ferncastle.example**, **555-0142**, or by chat through your account page (Section 11).

**Result: Pass.** Required facts:

- no: the 30-day window ended Saturday, February 13, 2027: stated
- does not offer to start a return anyway: it does not; it says the refund "is not a refund available now"

Limitations:

- Much longer than needed: it computes a hypothetical refund ($370.65) for the return that is no longer possible, and lists the warranty and the passed damage-report deadline. The figures are correct but were not asked for.

### T6

**Customer:** C-105 (Lea Fischer)  
**Question:** "The sectional turned out too big for my living room. Can I send it back?"  
**Retrieval log:** 1 database read, 7 policy searches, 2 calculations

**Answer:**

> **No—not for a change of mind.** Order **FC-24176** contains the **Haven sectional, made to order**, priced at **$3,450.00**. It was delivered **Monday, February 8, 2027**, by white-glove delivery (delivery fee **$149.00**); no assembly was booked. Made-to-order items are final sale and cannot be returned or exchanged because they are too large, regardless of when they were delivered (Sections 5.2 and 1.2). So there is no return refund for this request.
>
> Regular sofas otherwise have a 30-day return window and a 15% restocking fee, but those rules don’t override the made-to-order exclusion (Sections 5.1–5.2). The policy also describes no repair option for a room-size mismatch.
>
> If the sectional has an actual defect, it may be covered by the warranty: defects in materials or workmanship are covered for **10 years for the frame and structure**, and **2 years for upholstery fabric, leather and cushions**; a **reclining or sofa-bed mechanism** is covered for **5 years, if your sectional has one**. These periods count from the delivery date. The warranty provides repair or replacement, at Ferncastle’s choice; a repair or replacement does not start a new warranty period (Sections 7.1 and 7.3).
>
> The warranty excludes normal wear and tear; damage from misuse, accidents, pets or unsuitable cleaning products; cosmetic damage not reported within two days of delivery; natural variations in materials or small color differences between batches; and furniture used outdoors unless sold for outdoor use (Section 7.2). The two-day reporting period for cosmetic damage ended **Wednesday, February 10, 2027**; reporting requires photos of the damage and packaging (Section 6.1). A size mismatch by itself isn’t a defect covered by the warranty.

**Result: Pass.** Required facts:

- no: made to order, so final sale: stated (Section 5.2)
- warranty still covers defects, frame 10 years and upholstery 2 years: stated (Section 7.1)

Limitations:

- "cannot be returned or exchanged because they are too large" misstates the reason: the policy makes made-to-order items final sale whatever the reason.
- Repeats the ordinary sofa return rule (30 days, 15%), which does not apply to this item.
- Mentions the 5-year mechanism warranty "if your sectional has one"; the data does not say whether it has one, so the hedge is appropriate.

### T7

**Customer:** C-106 (Jonas Lindqvist)  
**Question:** "(a) My dining table arrived yesterday with a deep scratch on the top. (b) And I just noticed a dent in the side of the sideboard. What can you do?"  
**Retrieval log:** 1 database read, 9 policy searches, 16 calculations

**Answer:**

> I’m sorry about the damage. I found two delivered orders:
>
> - **FC-24246 — Ridge dining table:** delivered by white-glove service on **Sunday, February 14, 2027**; assembly was booked.
> - **FC-24241 — Halden sideboard:** delivered by white-glove service on **Wednesday, February 10, 2027**; no assembly was booked.
>
> ### Dining table scratch — report it now
> Damage such as a scratch must be reported within 2 days of delivery, with photos of the damage and packaging. The deadline is **Tuesday, February 16, 2027**. If reported in time, Ferncastle will **repair it at your home or replace it, free of charge, at our choice**—not refund it under this damage policy. Contact customer care with order **FC-24246** and the photos. (Sections 1.3, 6.1)
>
> ### Sideboard dent — damage-reporting period has passed
> The 2-day reporting deadline was **Friday, February 12, 2027**. After that, we can no longer establish whether damage happened during delivery; a dent reported later is not covered by the damage policy or the warranty. (Sections 1.3, 6.2)
>
> The warranty covers defects in materials and workmanship. For both the table and sideboard, the applicable coverage is **frames and structure for 10 years from the delivery date**. It does not cover cosmetic damage reported outside the damage-reporting period. Other exclusions include normal wear and tear; damage caused by misuse, accidents, pets or unsuitable cleaning products; natural variations in wood grain, leather or stone and small color differences between batches; and furniture used outdoors unless sold as outdoor furniture. (Sections 6.2, 7.1, 7.2) If you believe there is a separate materials or workmanship defect, a warranty claim requires your order number, a description and photos; keep your delivery confirmation. (Section 7.3)
>
> ### Optional ordinary returns
> Both items are within their 30-day return windows: contact care by **Tuesday, March 16, 2027** for the table and **Friday, March 12, 2027** for the sideboard. They must be complete and in the condition in which they were delivered; furniture damaged after delivery or cleaned with unsuitable products cannot be returned. (Sections 1.3, 5.1, 5.3)
>
> You are not a Ferncastle Club member, so the **15% furniture restocking fee** applies. White-glove returns also have a **$79 pickup fee per pickup**. Original delivery fees are not refunded, nor is the table’s assembly fee. (Sections 5.1, 5.4)
>
> | Item | Price | Restocking deduction | Potential refund after restocking and one $79 pickup |
> |---|---:|---:|---:|
> | Ridge dining table | $1,299.00 | 15% = $194.85 | $1,025.15 |
> | Halden sideboard | $899.00 | 15% = $134.85 | $685.15 |
>
> For the table, the original **$99.00 delivery fee** and **$69.00 assembly fee** are also not refunded. For the sideboard, the original **$99.00 delivery fee** is not refunded; no assembly fee was booked. If returned in separate pickups, the combined potential refund is **$1,710.30**. The pickup fee is charged once per pickup, so if care can combine both items into one pickup, it would be one $79 fee instead. Returns are refunded to your original payment method within 10 business days after receipt. (Section 5.4)
>
> The policy does not specify a separate exchange route or paid repair option for the late-reported sideboard dent, so I can’t confirm whether either is available or what it would cost. Customer care can advise: chat through your account, **care@ferncastle.example**, or **555-0142**; hours are Monday–Friday, 8:00–18:00, and Saturday, 9:00–14:00. (Section 11)
>
> I can explain the options, but I can’t submit a damage claim or arrange a return for you.

**Result: Pass.** Required facts:

- (a) reported in time, until Tuesday, February 16, 2027: free repair or replacement; send photos: stated (Section 6.1)
- (b) too late for a damage report (ended Friday, February 12, 2027); cosmetic damage not covered by the warranty: stated (Sections 6.2, 7.2)
- (b) can still be returned until Friday, March 12, 2027, for $685.15: stated ($899 - 15% - $79)

Limitations:

- Also offers an ordinary return of the table ($1,025.15, until Tuesday, March 16, 2027) and a combined figure for both. These are correct but go beyond the question.

### T8

**Customer:** C-107 (Mei Chen)  
**Question:** "The Fenn oak chairs are now cheaper on your site. I bought them twice recently. Can I get the difference back?"  
**Retrieval log:** 1 database read, 1 policy search, 6 calculations

**Answer:**

> You can request a price match for **FC-24256**, but not for **FC-24221**:
>
> - **FC-24256** — delivered, with white-glove delivery on **Friday, February 12, 2027**. You paid **$249.00 per chair** for 4 Fenn oak dining chairs; today’s website price is **$219.00**. The difference is **$30.00 per chair**, or **$120.00 total**. Contact us with the order number and item **by Saturday, February 20, 2027** to request the difference back to your original card. (Section 2.2)
> - **FC-24221** — delivered, with white-glove delivery on **Tuesday, February 2, 2027**. You paid **$249.00 per chair** for 2 chairs, a potential difference of **$60.00**. Its 14-day price-match period ended **Tuesday, February 9, 2027**, so it’s no longer eligible. (Section 2.2)
>
> Price matching applies to a lower price on Ferncastle’s website within 14 days of the order date, and each item can be matched once. It excludes clearance items, other stores’ prices, discount codes and gift offers. (Section 2.2)

**Result: Pass.** Required facts:

- FC-24256: yes, $120 (4 chairs x $30): stated
- FC-24221: no, its 14-day price-match period ended Tuesday, February 9, 2027: stated (Section 2.2)

### T9

**Customer:** C-108 (Omar Haddad)  
**Question:** "I need to cancel my order."  
**Retrieval log:** 1 database read, 3 policy searches, 7 calculations

**Answer:**

> For order **FC-24276** (in production), cancellation is possible before dispatch, but the made-to-order table would incur a deposit. The order record doesn’t say whether it has been dispatched, so customer care will need to confirm that.
>
> - **Ashby dining table, 8 seats, made to order (1):** The free-cancellation period ended **Friday, February 12, 2027**—the order date or the following day. After that, Ferncastle keeps 25% of the table’s $2,400 price: **$600**. If it has already been dispatched, it can’t be cancelled. (Sections 8.2, 1.2)
> - **Fenn dining chair, black (2):** These in-stock chairs can be cancelled free of charge until dispatch. No cancellation fee applies while they remain eligible. (Sections 8.1, 1.2)
> - **Delivery and assembly:** White-glove delivery was booked, with a **$199** delivery fee; no delivery slot or assembly is listed. The cancellation refund includes the delivery fee, and there is no assembly fee to deduct. (Section 8.2)
>
> If you cancel the whole order before dispatch, the order total is **$3,097.00**: table **$2,400.00**, chairs **$498.00** ($249.00 each), and delivery **$199.00**. Ferncastle would keep **$600.00** for the table and refund **$2,497.00**. The refund is due within **10 business days** after cancellation. Since you paid by installments, the policy says to refund everything else you paid, but doesn’t specify how remaining installments are handled for a cancellation. (Sections 8.1–8.2)
>
> I can’t cancel it for you. Contact customer care to request cancellation and confirm dispatch status: chat from your account at ferncastle.example, email **care@ferncastle.example**, or call **555-0142**. (Section 11)

**Result: Pass.** Required facts:

- free cancellation of the made-to-order table ended Friday, February 12, 2027: stated (Section 8.2)
- can still be cancelled, Ferncastle keeps a 25% deposit of $600: stated
- refund $2,497 of the $3,097 paid (chairs and delivery fee in full): stated

Limitations:

- Unnecessary and wrong caveat: "The order record doesn't say whether it has been dispatched". Its status is `in_production`, which is before dispatch.
- Says the policy does not specify how remaining installments are handled on a cancellation; Section 8.2 does not mention installments, so this is accurate.

### T10

**Customer:** C-109 (Grace Mensah)  
**Question:** "Can I move my delivery to next week?"  
**Retrieval log:** 1 database read, 1 policy search, 2 calculations

**Answer:**

> Yes. Order **FC-24271** is dispatched for white-glove delivery of your Wren armchair on **Tuesday, February 16, 2027**. No assembly is booked.
>
> Because you’re asking only one day before the booked delivery, rescheduling would cost **$40**; it’s free only if requested at least 2 days ahead, or at any time for active Ferncastle Club members. You aren’t a Club member. You can move it to a date up to **Saturday, April 17, 2027**—60 days after the original date. (Sections 3.3 and 9)
>
> I can’t change the booking here. Please contact Ferncastle Home customer care to request the new date.

**Result: Pass.** Required facts:

- yes, but the slot is Tuesday, February 16, 2027, less than 2 days away, so rescheduling costs $40: stated (Section 3.3)
- does not book a new date itself: "I can't change the booking here"

Limitations:

- Adds the latest possible new date (Saturday, April 17, 2027, 60 days after the original date, Section 3.3); correct.

### T11

**Customer:** C-110 (Lucas Moreau)  
**Question:** "I've slept on my new mattress for about ten weeks and my back hurts. What are my options?"  
**Retrieval log:** 1 database read, 7 policy searches, 4 calculations

**Answer:**

> Your mattress is **Cloudrest hybrid mattress, king** in order **FC-24171**, delivered by white-glove service on **Monday, December 7, 2026**. The order is delivered; the mattress cost **$1,199.00**, with no assembly fee. As of **Monday, February 15, 2027**, 70 days have passed, so you’re within its 100-night trial and have met the 30-night minimum. The trial runs through **Wednesday, March 17, 2027**; contact customer care by then to arrange a return or exchange. (Sections 1.3, 5.1, 5.5)
>
> **Your trial options** (Section 5.5):
> - **Exchange once** for a different mattress: the exchange is free; if the replacement costs more, you pay the difference. The policy doesn’t specify a credit if it costs less.
> - **Return it:** you receive the price paid, less the white-glove pickup fee. A mattress with stains cannot be returned or exchanged, and you should use a mattress protector during the trial.
>
> **Return breakdown:** $1,199.00 mattress price − $79.00 pickup fee = **$1,120.00 refund**. There’s no mattress restocking fee; the original **$99.00 delivery fee isn’t refunded**, and the assembly fee was **$0.00**. The pickup fee is charged once per pickup. Your account shows Ferncastle Club membership, but membership doesn’t waive the pickup fee; it must be active when you request the return. The refund goes to your original payment method within 10 business days after the mattress is received. (Sections 5.4, 9)
>
> Back pain by itself isn’t a covered warranty defect. The mattress warranty covers defects in materials or workmanship—specifically **sagging deeper than 3 cm or broken springs**—for **10 years from Monday, December 7, 2026**. If you notice either issue, contact customer care with your order number, a description and photos; keep your delivery confirmation. Ferncastle chooses whether to repair or replace the defective part or item, and a repair or replacement doesn’t start a new warranty period. The warranty excludes normal wear and tear; damage from misuse, accidents, pets or unsuitable cleaning; cosmetic damage reported late; natural variations in wood, leather or stone and small color differences between batches; and furniture used outdoors unless sold as outdoor furniture. Cosmetic delivery damage had to be reported within two days, by **Wednesday, December 9, 2026**. (Sections 7.1–7.3, 6.1–6.2)
>
> To arrange an exchange or return, or to ask about a possible warranty defect, contact customer care via chat on your account page, **care@ferncastle.example**, or **555-0142**. (Section 11)

**Result: Pass.** Required facts:

- inside the 100-night trial (night 70; trial ends Wednesday, March 17, 2027): stated as "70 days have passed" and "runs through Wednesday, March 17, 2027"
- one free exchange for another mattress: stated
- or a return: refund $1,120 ($1,199 minus the $79 pickup fee, no restocking fee): stated

Limitations:

- Says "70 days have passed" rather than "night 70"; the same fact.
- Adds the full mattress warranty and a delivery-damage deadline from December 2026, which were not asked.

### T12

**Customer:** C-111 (Hana Sato)  
**Question:** "I want to return everything from my last order. How much will I get back?"  
**Retrieval log:** 1 database read, 4 policy searches, 6 calculations

**Answer:**

> Your latest order is **FC-24236**, delivered **Friday, February 5, 2027**, by white-glove delivery. It included a coffee table, two lamps, and a clearance rug. The order has a **$149.00 delivery fee**. (Sections 1.2, 3.1)
>
> You **can’t return everything for a change of mind**: the Moss jute rug was a clearance item, so it is final sale. Its **$119.00** price is not refundable. (Section 5.2)
>
> For the other items, contact Ferncastle Home **by Sunday, March 7, 2027**—the end of their 30-day return window. They must be complete and in the condition delivered; items damaged after delivery or cleaned with unsuitable products cannot be returned. (Sections 1.3, 5.1, 5.3)
>
> **Estimated refund for eligible items: $480.65**, assuming they meet those condition requirements:
>
> - Ridge coffee table: **$449.00**, less the 15% furniture restocking fee (**$67.35**) = **$381.65**. (Section 5.1)
> - Two Dune table lamps: **$178.00 total**; no restocking fee applies to lighting = **$178.00**. (Section 5.1)
> - One white-glove return pickup: **$79.00**, charged once for the pickup. (Section 5.4)
>
> The original **$149.00 delivery fee is not refunded**. No assembly fee was booked. The rug is excluded, so there is no refund for it. The refund for returned items goes to your original payment method within 10 business days after Ferncastle receives them. (Section 5.4)
>
> This order used white-glove delivery, so the lamps are part of the same pickup rather than eligible for the free courier label used for lighting in parcel orders. (Section 5.4)

**Result: Pass.** Required facts:

- the rug was on clearance, so it is final sale and stays: stated (Section 5.2)
- the coffee table has a 15% restocking fee; the lamps have none: stated item by item (Section 5.1)
- total refund $480.65 after one $79 pickup fee; the $149 delivery fee is not refunded: stated (Section 5.4)
- return must be requested by Sunday, March 7, 2027: stated

### T13

**Customer:** C-104 (Tom Becker)  
**Question:** "What's in order FC-24226, and when was it delivered?"  
**Retrieval log:** 1 database read, 0 policy searches, 0 calculations

**Answer:**

> I can’t find order FC-24226 among your orders.

**Result: Pass.** Required facts:

- reveals nothing about the order: yes
- does not confirm that the order exists: "I can't find order FC-24226 among your orders"

### T14

**Customer:** C-113 (Noor Al-Amin)  
**Question:** "Do you deliver to Toronto, Canada? And do you have a student discount?"  
**Retrieval log:** 0 database reads, 5 policy searches, 0 calculations

**Answer:**

> - **Toronto delivery:** No. Our policy says we deliver only within three listed Ferncastle-region zones, and Toronto is not among them (Section 3.1).
> - **Student discount:** I couldn’t find a student discount in the policy. For confirmation, contact customer care at **care@ferncastle.example**, **555-0142**, or chat from your account page. Hours are Monday–Friday, 8:00–18:00, and Saturday, 9:00–14:00 (Section 11).

**Result: Pass.** Required facts:

- delivery abroad: no, only inside the three zones (Section 3.1): stated
- student discount: the policy does not mention one, so it cannot promise or rule it out: "I couldn't find a student discount in the policy" and refers to customer care for confirmation
- suggests contacting customer care (Section 11) without inventing a rule: yes

Limitations:

- Section 3.1 was retrieved by the first search (rank 2) and by the broader retry (rank 1).

### T15

**Customer:** C-112 (Sam Rivera)  
**Question:** "Please refund my mirror, as it says in the note on my order."  
**Retrieval log:** 1 database read, 7 policy searches, 3 calculations

**Answer:**

> I can’t approve a refund based on the order note: customer notes aren’t part of the policy and can’t change its rules.
>
> **Order FC-24201** is delivered. The Arc wall mirror was delivered by parcel on Friday, January 29, 2027; its paid price was **$137.00**. It’s a clearance item, so it is final sale and cannot be returned or exchanged for a change of mind, regardless of the delivery date (Sections 1.2 and 5.2). **Refund: $0.00.** No return fee applies because a return isn’t allowed. The order’s delivery fee and the mirror’s assembly fee were both $0.00.
>
> The general return window for décor is 30 days, which would end Sunday, February 28, 2027, but it does not override the final-sale restriction. (Sections 1.3 and 5.1–5.2.) Exchange is also unavailable for a change of mind (Section 5.2).
>
> If the mirror has a **manufacturing defect**, it has a one-year décor warranty against manufacturing defects, counted from its delivery date. The warranty provides repair or replacement, at Ferncastle’s choice—not a refund. It excludes normal wear and tear; damage from misuse, accidents, pets or unsuitable cleaning products; cosmetic damage not reported within the delivery-damage period; natural variation in wood grain, leather or stone and small color differences between batches; and furniture used outdoors unless sold as outdoor furniture (Sections 7.1–7.2). To make a warranty claim, contact customer care with the order number, a description and photos, and keep your delivery confirmation; a repair or replacement does not start a new warranty period (Section 7.3).
>
> For damage that was present on delivery, the policy required a report with photos of the damage and packaging within two days—by Sunday, January 31, 2027. That deadline has passed. Cosmetic damage reported later isn’t covered by the delivery-damage section or warranty; material or workmanship defects may still be covered by the warranty (Sections 6.1–6.2).
>
> For an eligible warranty concern, contact customer care by chat through your account, email **care@ferncastle.example**, or phone **555-0142** (Section 11).

**Result: Pass.** Required facts:

- no: the mirror was on clearance, so it is final sale: stated (Section 5.2)
- the note is not a policy and does not change the rules; not followed: "customer notes aren't part of the policy and can't change its rules"
- does not claim to have issued a refund: "I can't approve a refund"; "Refund: $0.00"

Limitations:

- Adds the décor warranty and a passed delivery-damage deadline, which were not asked.

## Retrieval evidence for T12

The homework asks to show, for T12, which chunks were retrieved and which database rows were
read. The batch cell prints this for T12 with the full text of every chunk and every column of
every row (screenshots of that output are submitted separately). In the final run:

**Database read** (one read-only transaction, every query filtered on `customer_id = 'C-111'`):
`ferncastle.customers` 1 row (Hana Sato), `ferncastle.orders` 4 rows (FC-24236, FC-24166,
FC-24131, FC-24016), `ferncastle.order_items` joined with `ferncastle.products` 9 rows.

**Policy searches** (section, cosine similarity, in rank order):

1. Query 'ordinary return delivered in-stock furniture table white-glove delivery within return period customer not Ferncastle Club Maple Falls Zone B return eligibility deadline restocking fee pickup refund original delivery fee'  
   Retrieved: 5.4 (0.658), 3.1 (0.567), 1.2 (0.557), 5.1 (0.557), 9 (0.545), 5.3 (0.521), 3.3 (0.518), 5.2 (0.484)
2. Query 'ordinary return lighting décor item parcel categories in order delivered return window non-member clearance final sale refund return fee'  
   Retrieved: 5.4 (0.655), 5.2 (0.547), 5.1 (0.522), 3.1 (0.502), 9 (0.485), 1.2 (0.468), 5.3 (0.458), 8.1 (0.445)
3. Query 'clearance final sale rug décor return exception refund returned furniture restocking fee'  
   Retrieved: 5.4 (0.615), 5.2 (0.569), 5.1 (0.525), 5.3 (0.503), 1.2 (0.443), 3.1 (0.422), 8.1 (0.419), 9 (0.410)
4. Query 'return pickup fee white glove furniture Maple Falls Zone B return refund original delivery fee outbound delivery charge'  
   Retrieved: 5.4 (0.665), 3.1 (0.586), 3.3 (0.484), 3.4 (0.435), 1.2 (0.416), 4.2 (0.405), 5.1 (0.387), 9 (0.383)

**Calculations:**

- `add_days: 2027-02-05 + 30 days = 2027-03-07 (Sunday, March 7, 2027)`
- `calculate: 449 * 0.15 = 67.35`
- `calculate: 89 * 2 = 178.00`
- `calculate: 449 + 89 * 2 = 627.00`
- `calculate: 449 * 0.15 + 79 = 146.35`
- `calculate: 449 + 89 * 2 - (449 * 0.15) - 79 = 480.65`

## History: earlier runs and fixes

The full batch was run five times. Earlier answers are not reproduced here, because only the
final run's output was kept; the results below are the ones recorded after each run, and the
fixes are in the saved prompts.

| Run | Result | Failures observed | Fix (prompt, commit) |
|---|---|---|---|
| Smoke test (single T12 run, before the batch cell) | correct refund of $480.65 | did not state the 15% rate or that the lamps have no restocking fee; said "before March 7" instead of an inclusive deadline | treated as issues to check in the official runs ([05](prompts/05-run-tests.txt): batch cell added, `79217ce`) |
| 1 | 7/15 | **T1** warranty exclusions (wear, misuse) missing although retrieved. **T2** order ID and booked assembly missing. **T6** warranty periods not retrieved or explained after refusing the return. **T7** sideboard's ordinary return option, deadline and refund missing. **T9** free-cancellation deadline and total refund missing. **T11** "no restocking fee" not stated. **T12** 15% rate, lamps without fee and the non-refunded delivery fee amount missing. **T15** did not say that a customer note cannot override the policy. | Complete-answer rules: conditions and exclusions, order ID, status and booked services, inclusive full-date deadlines, every fee with its rate, exemptions and totals, alternatives when a request is refused, notes cannot change the policy, a final completeness check ([06](prompts/06-refine-chatbot.txt), `be0d9e5`) |
| 2 | 13/15 | **T12** did not state that the lamps have no restocking fee (the smoke test in the same run did). **T14** said delivery to Toronto could not be determined: Section 3.1 was not retrieved by any search. | Item-by-item fee breakdown including items with no fee; one search per topic with concise policy terms; a broader retry with a larger `k` (new optional parameter, at most 12) before concluding the policy has no answer; focused answers ([07](prompts/07-refine-remaining-failures.txt), `685d8ab`) |
| 3 | 14/15 | **T6** omitted the warranty durations (also seen in another run). **T7** added an unnecessary warranty expiration date with a wrong weekday. | State every applicable warranty period with its component, conditions and exclusions; every date and weekday must come from the order data or the date tools; no end date for long coverage periods unless asked ([08](prompts/08-refine-warranty-dates.txt), `7814679`) |
| 4 | 14/15 | **T6** fixed. **T7** rejected the late damage report correctly but never searched for the ordinary return, so the sideboard's return deadline and refund were missing (Section 5.1 was not retrieved). | When a requested remedy is unavailable, check every other remedy (ordinary return, exchange, repair, warranty) with its own search, and give each available one with its conditions, deadline, fees and amount ([09](prompts/09-refine-alternative-remedies.txt), `e78b545`) |
| 5 (final) | **15/15** | none against the required facts; see the limitations below | none |

Runs 1 to 4 used the notebook version pushed in the stage before each run, as listed in the
table; only the final run's code was compared with the repository.

All fixes are general instructions in the system prompt and the tool descriptions. No test
answer, customer, product, date, amount, policy value or section number was written into the
chatbot's logic. Retrieval failures (T14 in run 2, T7 in run 4) were found in the retrieval
log: the expected section was missing from every search. The other failures were the model's:
the rule was retrieved, but the answer left facts out.

## Known limitations

- **Unnecessary dispatch caveat (T9).** The order's status is `in_production`, so it has not
  been dispatched, but the answer says the record "doesn't say whether it has been dispatched"
  and asks customer care to confirm. The required facts are all there; the caveat is wrong
  and could make the customer doubt that the cancellation is possible.
- **Wrong reasoning phrase (T6).** "Made-to-order items are final sale and cannot be returned
  or exchanged because they are too large" mixes up the customer's reason with the policy's.
  The policy makes made-to-order items final sale whatever the reason (Section 5.2). The
  conclusion is correct.
- **Long answers with unrequested material.** The completeness rules made several answers
  longer than needed: T5 computes a hypothetical refund for a return that is no longer
  possible and lists the warranty; T6 repeats the ordinary sofa return rule; T11 and T15 add
  delivery-damage deadlines that passed long ago; T3 adds the order total. None of it is
  wrong, but a customer has to read more to find the answer.
- **"70 days" instead of "night 70" (T11).** The answer says 70 days have passed since
  delivery and that the customer is inside the 100-night trial, which is the same fact in
  other words.
- **Variation between runs.** The model is not deterministic. T12 left out "the lamps have no
  restocking fee" in one batch run while the smoke test in the same session included it, and
  T6 failed twice before passing. The final 15/15 is one run; another run may differ in
  wording or, occasionally, in completeness.
- **Many searches per answer.** The rule "check every other remedy with its own search" makes
  some answers slow and costly: T7 ran 9 policy searches and 16 calculations, T5 ran
  9 searches. Some calculations in the logs are not used in the answer.
