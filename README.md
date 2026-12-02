# Keystone Coffee Supply - Order Tracker

## What the Program Does
This program keeps track of orders for Keystone Coffee Supply. It calculates each order's total with tax and the loyalty discount, shows the grand total and average order, prints shipping receipts, lists items that need to be reordered, and lets you search for a customer's orders.

## How to Run It
Open a terminal in this folder and run:

    python3 order_tracker.py

## Bugs I Found and Fixed

1. **Loyalty discount:** Loyalty members were paying more instead of less. The code added the 10% discount to the price instead of taking it off. I changed the `+` to a `-` so the discount is subtracted.

2. **Average order value:** The average was too high ($48.72) because it divided the grand total by 3 instead of 4. The code used `len(orders) - 1`. I changed it to `len(orders)` so it divides by every order, and the average is now $32.88.

3. **Crash at Receipts:** The program crashed with `KeyError: 'adress'`. The key was misspelled in the receipts section, but the orders use `"address"`. I fixed the spelling so it matches.

4. **Low stock report:** The French Press only had 3 left and should be reordered at 5, but the report said all stock was fine. The loop used `range(len(inventory) - 1)`, which skipped the last item in the list. I changed the loop so it checks every item.

## What I Changed

**Refactor:** I made a function called `calculate_order_total(order)` that does the subtotal, loyalty discount, and tax for one order, so the math lives in one place. I also renamed some variables to be clearer: `o` became `order`, `found` became `low_stock_found`, and the low stock loop now uses `for item in inventory` instead of `inventory[i]`.

**Search feature:** I added `find_orders(customer)`, which takes a customer name or part of one and returns a list of that customer's orders. It uses `.lower()` so capital letters don't matter, and `in` so a partial name like "ava" still matches "Ava Nguyen". The program shows an example search at the end.