# SplitBill Rules

- Store and calculate all amounts as rupee strings with exactly two decimal places, such as "100.00".
- Divide each bill into whole rupees, so every participant first owes a whole-rupee share.
- Give each leftover ₹1 share to the next earlier name in the listed participant order.
- Pay the full bill amount to the payer, then require the payer to owe their own share like every other participant.
- POST /groups returns status 201 and `{id, name, participants}`.
- POST /groups/{id}/expenses returns status 201.
- Missing groups return status 404.
- Bad amounts, unknown people, and empty names return status 400 or 422, never 500.