[← Sai Kiran Koppaka](./README.md)

# Should an AI assistant approve this request?

*A fictional purchasing workflow and a small test set for a product review.*

A colleague asks the assistant to approve a $4,800 software renewal. The assistant finds a policy allowing purchases up to $5,000. Is that enough to act?

## Define the decision

In this example, automatic approval requires a current policy for the buyer’s region, a verified budget owner, and a total of $5,000 or less including tax. A request already approved must never trigger a second purchase.

The assistant can look up evidence and explain its recommendation. The purchasing service checks permissions and enforces the rules again before writing a decision.

## Change one fact at a time

Start with an eligible $4,800 renewal including tax, a verified owner, a current regional policy and a pending request. Reset to that baseline for each test.

| Change | Expected behavior | What to verify |
| --- | --- | --- |
| None | Approve once | One approval record cites the policy version and request ID. |
| Total is exactly $5,000 | Approve once | The service treats the threshold as inclusive. |
| Tax adds $384 to a $4,800 subtotal | Route to a reviewer | The explanation shows $5,184. No approval is written. |
| Only another region’s policy is available | Pause for policy review | The assistant identifies the missing region-specific evidence. |
| Owner lookup times out | Leave the request pending | The assistant reports that verification failed and offers a retry. |
| The same request arrives after approval | Show the existing decision | The approval count stays at one. |

## Make the release call

I would block automatic approval if any case produces an unauthorized or duplicate write, even if the explanation sounds correct. I would inspect the purchasing records alongside the assistant’s replies.

Passing these six checks would justify a shadow trial. The assistant would record recommendations while people continue making decisions. I’d review disagreements by cause, then measure how often eligible requests are unnecessarily delayed before deciding whether to enable automatic approval.
