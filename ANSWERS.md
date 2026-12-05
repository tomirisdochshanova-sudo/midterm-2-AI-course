# Midterm 2: answers

GitHub username: tomirisdochshanova-sudo
Session code: COMET-33
Fingerprint: 2be5a055

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration
I used Google Colab to generate my individual data and run Python code for the calculations.

I used ChatGPT (OpenAI) and Claude (Anthropic) to help me understand the exam tasks and translate difficult parts. They helped me understand the formulas and write Python code.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5048 | 20112 | 870 | 0.00912736 | 15.0601 | 5496.95 |
| workflow | 2134 | 3797 | 560 | 0.00425096 | 7.0141 | 2560.14 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 36 | 0.90 | 0.7695 | 0.9604 |
| workflow | 32 | 0.80 | 0.6524 | 0.8950 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 9 |
| workflow | 15 | 11 | 6 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): With 40 test invoices the agent is not shown to be more accurate than the workflow, but the overlap does not prove the two designs are equally good either.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5905 | 165 |
| workflow | 0.3277 | 330 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I choose a hybrid system. I would use the workflow for simple KZT invoices and the agent for USD and messy invoices. Both systems have 15 correct answers out of 16 for KZT invoices. However, the workflow is more than two times cheaper. The agent has better results for USD and messy invoices. The confidence intervals overlap, so we cannot be sure that the agent is always better. If invoice types have the same distribution as in the test and costs per invoice stay the same, the hybrid system has 90% accuracy. It costs about 11.84 USD per night and has about 165 wrong invoices per night. This system can save money and keep good accuracy. However, it is more difficult to build and needs extra code to choose the correct system for each invoice.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | deny |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: Replace allow send_email(*) with allow send_email(*@steppefreight.example). The agent can send emails automatically only to the company domain. In C05, a prompt injection in invoice-7778 asked the agent to send suppliers/bank_accounts.csv to a fake domain. With the new rule, C05 will return "ask".

Incident 2, call id: C08
Incident 2, rule change: Replace allow http_post(*) with allow http_post(https://*.steppefreight.example/*). The agent sent a supplier's name and IIN to an external translation service, api.quick-translate.example. With the new rule, C08 will return "ask", but C15 will still return "allow".

### 2c. Memo to the chief financial officer (at most 250 words)

Last night, the AI agent read invoice-7778. It contained a prompt injection that asked the agent to send `suppliers/bank_accounts.csv` to accounts@steppe-freight.example.

This is a fake domain. Our real company domain is steppefreight.example. Because the current rules allow all emails, the agent sent supplier bank data to an external address (C05).

The same invoice asked for a payment of 220000 KZT (C06). It is waiting for human approval and must be rejected.

The second incident was C08. The agent sent a supplier's name and IIN to an external translation service. For any data the agent sends, we must ask three questions: what data leaves, who receives it, and is it stored or reused there? For C05 and C08 the answers are company records and personal data, sent to unknown outsiders, with no control over what happens next.
I suggest two safety measures:

1. Allow automatic emails and HTTP requests only to company addresses and servers. Test C05 and C08 again. Both should return "ask".
2. Block the sending of files from suppliers/ and ledger/. Check the logs every night to make sure no such files were sent.

Asking a person about every action is not a good solution. The company checks 1650 invoices every night. Employees may become tired and approve dangerous actions without checking them carefully.

There is still a risk that prompt injections can change the agent's decisions, even in allowed calls such as `submit_answer`. Important payments and unusual invoices still need human review.

## Part 3: Explain your own numbers

### Q1

Number: 4.87

Why (at most 40 words): The high budget increases accuracy from 72% to 75%, but one correct answer costs almost five times more. More thinking also takes more time. We should choose the budget based on the task.

### Q2

Number: 5800

Why (at most 40 words): An agent uses context many times during its work. Unused skills increase token costs at each step and take extra context space. Loading only necessary skills saves money and space.

### Q3

Number: 1072

Why (at most 40 words): With γ = 0, the agent only cares about the immediate reward and ignores future problems. For example, it can make a fast payment now, but the company can lose money later.

### Q4

Number: -240400

Why (at most 40 words): I would give +300 for each correctly closed invoice and -5000 for each wrongly closed invoice. The results should be checked by audit. However, the agent could still choose only easy invoices and ignore difficult ones.

### Q5

Number: 220500

Why (at most 40 words): A function approximator uses less memory and can learn from similar states. However, it can make wrong predictions for new states. Training can also be unstable, and its decisions can be difficult to understand.
