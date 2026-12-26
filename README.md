# Hi, I'm Sakhawat Ali

I'm a computer science student learning software engineering through small, practical projects. I write C++ and I'm exploring front-end development with HTML, CSS, and JavaScript.

## [Smart Inventory and Billing Management System](https://github.com/Sakhawat-Ali-7/Projects)

For my first C++ project, I built a console app for a small shop. It tracks stock, calculates discounts and tax, prints itemized bills, and saves sales records for daily reports.

[View screenshots](https://github.com/Sakhawat-Ali-7/Projects#screenshots) · [Read the code](https://github.com/Sakhawat-Ali-7/Projects/blob/main/code.cpp) · [Run it locally](https://github.com/Sakhawat-Ali-7/Projects#build-and-run)

### How I handle repeat items in a cart

If a shop has 10 units and a cashier adds 4 to the cart, the cashier can add only 6 more. I keep the cart separate from the saved inventory and calculate what's still available each time the cashier selects an item.

```cpp
int available = products[i].quantity - cart[i];
```

That [stock check](https://github.com/Sakhawat-Ali-7/Projects/blob/94989d9a69b52044c8b146bbc08effafa94ffce3/code.cpp#L446-L458) prevents the same units from being counted twice. The program [updates inventory after confirmation](https://github.com/Sakhawat-Ali-7/Projects/blob/94989d9a69b52044c8b146bbc08effafa94ffce3/code.cpp#L517-L559), so cancelling a bill leaves stock unchanged.

## What I'm learning

- **C++** — organizing code with functions and structures, validating input, and working with files.
- **Git and GitHub** — using branches and pull requests to review changes.
- **Front-end development** — building forms and handling user input in the browser.
