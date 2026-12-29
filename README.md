# Canteen Counter

A console ordering system in Java 11. A cashier takes one order, applies a discount, accepts cash, and prints a receipt.

I'm building this as practice for the course *Getting Started with Programming in Java 11* on Pluralsight.

## Planned features

- View the menu and search items by keyword
- Add and remove items, up to 20 of each
- 10% off for subtotals of PHP 200.00 or more
- `SAVE20` voucher (PHP 20.00 off, valid until 2026-12-31). Discounts don't stack; the larger one applies.
- Cash payment with change, and a formatted receipt

## Flow

```
Start -> Welcome -> Menu loop (show, search, add, remove, view)
                        |
                     Checkout -> Date and voucher -> Best discount
                        |
                     Cash (ask again if lacking) -> Receipt -> End
```

Exit ends the program without a receipt. Checkout with an empty order returns to the menu.

## Run

Requires JDK 11 or later. From the project root, with sources in `src/com/canteencounter/`:

```bash
javac --release 11 -d out src/com/canteencounter/Main.java
java -cp out com.canteencounter.Main "Cashier Name"
```

The cashier name is optional.

## Progress

- [X] M1. Plan
- [X] M2. First app
- [ ] M3. Variables and math
- [ ] M4. Conditions
- [ ] M5. Loops and arrays
- [ ] M6. Methods
- [ ] M7. Strings
- [ ] M8. Formatting
- [ ] M9. More data types

## Limitations

One order per run. Nothing is saved after the program closes.
