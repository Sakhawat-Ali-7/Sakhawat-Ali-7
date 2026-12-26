# Hi, I’m Sakhawat Ali

I’m a computer science student building practical tools in **C++**. I’m also learning front-end development with HTML, CSS, and JavaScript.

## [Smart Inventory and Billing](https://github.com/Sakhawat-Ali-7/Projects)

I built a console app for a small shop to track stock, generate itemized bills, and check daily sales. Here’s what happens when a cashier sells four cartons of milk.

[![A sale of 4 cartons at Rs. 200 each leaves 6 of the original 10 in stock. The bill totals Rs. 800.](assets/sample-sale.svg)](https://github.com/Sakhawat-Ali-7/Projects#screenshots)

**[Screenshots](https://github.com/Sakhawat-Ali-7/Projects#screenshots)** · [C++ source](https://github.com/Sakhawat-Ali-7/Projects/blob/main/code.cpp) · [Run it locally](https://github.com/Sakhawat-Ali-7/Projects#build-and-run) · [Test cases](https://github.com/Sakhawat-Ali-7/Projects#test-cases)

### What if the cashier adds the same item twice?

With 4 of the 10 cartons already in the cart, the cashier can add at most 6 more. I keep the cart separate from the saved stock and [check the remaining quantity](https://github.com/Sakhawat-Ali-7/Projects/blob/94989d9a69b52044c8b146bbc08effafa94ffce3/code.cpp#L446-L458) each time.

```cpp
int available = products[i].quantity - cart[i];
```

If the cashier cancels, all 10 cartons stay in stock. Only [confirming the sale](https://github.com/Sakhawat-Ali-7/Projects/blob/94989d9a69b52044c8b146bbc08effafa94ffce3/code.cpp#L517-L559) changes the saved quantities.
