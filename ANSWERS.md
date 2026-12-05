# Midterm 2: answers

GitHub username: Nurdaulet876
Session code: COMET-33
Fingerprint: 7d5bb043

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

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
|---|---|
| C01 | |
| C02 | |
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
