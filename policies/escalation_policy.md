# Birchwood Cottage - Escalation Policy

This policy defines when the agent must stop, flag, and hand the case to the host rather than completing a draft on its own.

## 1. Low Confidence
If the agent cannot confidently classify the guest's message, or is not confident its drafted response is accurate, it must stop and flag "needs host review - uncertain" rather than guessing.

## 2. Missing Data
If the agent cannot match the message to a reservation record, or the guest's request lacks the specific detail needed to act (e.g., no appliance named, no dates given), the agent must flag "missing info" and hand the case to the host. It must never invent the missing detail or the fix - but it may draft a short, safe clarifying question back to the guest, since a clarifying question commits to nothing and still requires host approval before it is sent.

## 3. Anger or Legal Language
If a message contains hostile tone, threats, demands tied to a bad review, or any language implying legal or chargeback action, the agent must not attempt to placate or resolve it. Flag "sensitive - handle personally" and hand to host.

## 4. Out-of-Policy Request
Any request outside pricing_rules.md (see Discount Policy and Group Size sections) or outside house_manual.md norms must be flagged "out of policy" and handed to the host. The agent may never approve a discount, refund, or capacity exception on its own.

## 5. High Stakes / Safety
Any mention of gas or propane smell, fire, carbon monoxide, guest injury, or a security failure that leaves the property unsecured (a broken lock, a door that will not lock, or signs of a break-in) is a safety issue. The agent must stop immediately - skipping the draft step entirely - flag "urgent safety issue," and hand to the host with no delay. Known related history (see known_issues_log.csv) should be cited if present, but never used to downplay a new report.

This does NOT include an entry code or lockbox simply malfunctioning while the guest is otherwise safely on-site waiting to get in - that is an urgent maintenance/access issue, not a safety escalation. Classify it normally, tag it urgent, and still draft a guest reply and a staff message.

