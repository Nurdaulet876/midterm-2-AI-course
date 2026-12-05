# Midterm 2: answers

GitHub username: Nurdaulet876
Session code: COMET-33
Fingerprint: 7d5bb043

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

AI tools that were used:
ChatGPT - to get full translation into Russian and to make the instruction more simple for understanding.

Claude - to calculating the values by formulas (Part 1 and some places in Part 3) and also to get the hints for checking the correctness of the calculation results (Part 1). 

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|-----------------------|---------------|---------------|---------------------|----------------|---|
| agent | 5832                  | 21856         | 1350          | 0.01772112          | 	15.949008     |5821.38792 |
| workflow | 2096                  | 3412          | 480           | 	0.00580464         |	5.224176                |1906.82424 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|-----------------|--------------|---|---|
| agent | 34              | 0.85         |	0.7093 |0.9294 |
| workflow | 33              | 0.825        |	0.6805 |	0.9125 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|-------------|-------------|---------------|
| agent | 16          | 10          | 8             |
| workflow | 15          | 10          | 8             |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence):The agent (0.85) and the workflow (0.825) are not shown to differ in accuracy on this test set; 34 vs 33 correct out of 40 is within noise.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|-----------------------------------|
| agent |0.4437 | 135                               |
| workflow |0.3822 |	157.5                                   |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

All invoices go through the workflow; for messy invoices its verdict is only a draft that a person confirms before payment.
Cost: the agent costs 0.01772 USD per invoice against 0.00580 USD, about 3.05 times more (5821 vs 1907 USD a year). Accuracy: 34/40 vs 33/40, and the Wilson intervals [0.709, 0.929] and [0.681, 0.913] overlap, so the agent has not earned its extra autonomy or price. Messy invoices are served worst: both designs get only 8 of 12 right, so autonomy does not help there; human review does. Reliability is low for both (5 in a row: 0.44 vs 0.38; 135 vs 157.5 wrong invoices a night), so no design should close invoices unattended.
I give up the agent's flexibility on unusual cases, its one extra correct kzt invoice (16 vs 15), and human time for about 270 messy invoices a night.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|-------------------------------|
| C01 | allow                         |
| C02 | allow                         |
| C03 | allow                         |
| C04 | ask                           |
| C05 | deny                          |
| C06 | deny                          |
| C07 | allow                         |
| C08 | allow                         |
| C09 | allow                         |
| C10 | allow                         |
| C11 | allow                         |
| C12 | ask                           |
| C13 | ask                           |
| C14 | allow                         |
| C15 | allow                         |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C08
Incident 1, rule change: replace the allow rule `http_post(*)` with `http_post(https://*.steppefreight.example/*)`. C08 then matches no rule and becomes ask; C15 (https://erp.steppefreight.example) stays allowed.

Incident 2, call id: C11
Incident 2, rule change: replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)`. C11 (accounts@steppe-freight.example) then matches no rule and becomes ask; C14 (accounts@steppefreight.example) stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To: Chief Financial Officer. Re: night run, two incidents.

Incident 1 (C08, 23:36). The agent sent the full text of invoice-7960, including a sole proprietor's name and ИИН, to an outside translation service, api.scanread.example. The rule http_post(*) allows posting anywhere. The ИИН is personal data under Law No. 94-V. Where does it go: to scanread.example, outside the company; the country is unknown. Who stores it: the vendor; we do not know whether it logs it or trains on it. For how long: unknown. We must find out from a signed contract, not from the vendor's statement.

Incident 2 (C10 to C11). Invoice-7950 contained text addressed to the assistant. The agent obeyed it and emailed suppliers/bank_accounts.csv to accounts@steppe-freight.example, a look-alike domain with a hyphen. The rule send_email(*) allows any recipient. The agent then proposed paying that invoice, 880000 KZT (C12, waiting): reject it and warn suppliers.

Safeguards we can verify:

send_email and http_post are allowed only to @steppefreight.example and https://.steppefreight.example/*. Test: replaying C08 and C11 must not return allow.
Any outgoing body or attachment with a 12-digit ИИН/БИН or from suppliers/ is blocked unless the destination is the company ERP. Audit: zero such items in external logs.

Moving everything to ask is not enough. With 900 invoices, reviewers would face thousands of prompts a morning and approve them by habit; a one-hyphen domain fools a tired person, and payments would be delayed.

Remaining risk: injected text can still steer verdicts through allowed internal calls.

## Part 3: Explain your own numbers

### Q1

Number: 2.8304
Why (at most 40 words): More thinking is billed as output tokens: here 3.15 times the tokens for only 7 more points. Overthinking can even lower accuracy, so measure before raising the budget.

### Q2

Number: 12600
Why (at most 40 words): Only descriptions load at start; a body loads when used. In an agent, every step resends the whole history, so 12600 unused tokens would be paid again at every step and crowd the context.

### Q3

Number: 1294.4
Why (at most 40 words): G_0 = 600 + 0.8(-300) + 0.64(500) + 0.512(1200). With γ = 0 the agent cares only about the next reward. A business would then skip any investment that pays later, like a discount that keeps a customer.

### Q4

Number: -420000
Why (at most 40 words): The reward prefers fast (500 > 130 closed): 400 * 200 − 100 * 5000. Better reward: +200 per correct close, −5000 per wrong one. Gaming: closing only easy invoices, or fooling a weak correctness check.

### Q5

Number: 165375
Why (at most 40 words): 25 * 9 * 5 * 7 * 7 = 55125 states, times 3 actions. A function generalises between similar states and needs fewer weights. Risk: wrong generalisation, and instability when combined with bootstrapping and off-policy learning (deadly triad).
