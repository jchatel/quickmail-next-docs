# Deliverability Index

The deliverability index shows how healthy an inbox is. It's calculated using two factors: the autowarmer score and the open rate. If you're using [Deliverability AI](https://help.quickmail.com/deliverability/deliverability-ai/), this index also helps decide when an inbox should be swapped out.

## Why don't some inboxes have a deliverability index?

There are two common reasons:
- First, the inbox may not have sent enough emails yet, so there isn't enough data to calculate an accurate score. 
- Second, the inbox may have been sending for less than 10 days. Once it passes the 10-day mark, the deliverability index should appear.

## What's the suggested deliverability index threshold?

Most users aim for a threshold of 60%. However, the right number really depends on your own needs and goals, so feel free to adjust it to what works best for you.

## How to adjust the deliverability index threshold?

To adjust the deliverability index threshold, go to Settings → General → Under Deliverability AI, adjust the Deliverability Index Threshold

<img width="1282" height="679" alt="image" src="https://github.com/user-attachments/assets/a1006e49-6fcc-47f7-82f4-988004f1be4a" />

## What does the fire icon mean?

The fire icon means the email account is currently being warmed up with [QuickMail's Auto-Warmer](https://help.quickmail.com/deliverability/quickmail-auto-warmer/). The icon also shows the email account's autowarmer score.

## Why Are There Two Numbers Next to the Fire Icon?

In the **Emails** list, each email account shows two numbers next to the fire icon:

1. **QuickMail confidence score:** shown when you hover over the fire icon. This is the autowarmer score of the email account.
2. **Deliverability index:** the number next to the fire icon. This is calculated from the autowarmer score and the open rate.

![Two scores next to the fire icon](../images/deliverability-index-confidence-score.png)

Because the deliverability index also takes the open rate into account, the two numbers can differ. In the example above, the autowarmer score is 87 and the deliverability index is 88.

**Note:** The deliverability index is the number compared against the [threshold](#how-to-adjust-the-deliverability-index-threshold).
