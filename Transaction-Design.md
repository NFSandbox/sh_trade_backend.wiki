This article will introduce the concept of Transaction in this system.

# Start A Transaction

User should only start a transaction if he is **almost sure that he will buy the item**.

**For an item**, a transaction could only be started if:

- This item is not with state _hidden_ or _sold_, more specific, it **should be in state _vaild_**.
- This item **don't have any other _processing_ transaction**.

**For a buyer**, it could start a transaction if:

- This user is _valid_.
- This user should have at least one contact info added.
- One user should **not be allowed to start too many transactions** at a same time.

-----

One item could only have one _processing_ transaction at the same time. This is promised by the second point in the Item Limitation.

> - This item **don't have any other _processing_ transaction**.

#  Transaction State

## Cancel Transaction

After a transaction been started, **both seller and buyer could cancel the transaction** at any time **if it's not finished**.

## Transaction Comment

**Seller and buyer could both leave comment on this transaction** once the **transaction leave _processing_ state** _(For example, being cancelled or fulfilled)_.

## Final States

Once a transaction has been marked finished, the relavant item should be marked _sold_.

- For a transaction, **_cancelled_ and _finished_ should be the final state**.
- For an item, **_sold_ should be final state**.

If an entity that **already with a _final state_**, then **it's state should not be changed anymore**.

## Business Logic

![Transaction Business Logic](https://github.com/user-attachments/assets/8650209c-a67e-4f78-a902-d5ecc0e94c3e)


