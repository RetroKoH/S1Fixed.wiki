When you’re working with assembly files or binary data in a hex editor, it really helps to understand how number systems work. Don’t worry though, it’s not as scary as it sounds! We already use one number system every day: decimal (**base 10**). Computers don’t use decimal, but knowing how it works makes it easier to understand the systems that computers do use.

Every number system is built on a **base**. The **base** tells you how many unique digits the system has.
* **Decimal** has 10 digits (0–9).  
* **Binary** has 2 digits (0 and 1).  
* **Hexadecimal** has 16 digits (0–9 and A–F).

In every number system, the value of a number comes from multiplying each digit by the base raised to its position (starting from 0 on the right).  
Here is the equation: ```Value * Base^Place```  

Examples of this will be shown in each section below.

***

# Decimal (Base 10)
The decimal system is the number system we all use every day. It’s how we write both whole numbers (like 11) and fractions (like 8.5).  

Decimal is called **base 10** because each digit uses one of 10 unique values:  
```0, 1, 2, 3, 4, 5, 6, 7, 8, 9.```  

Here’s how counting works in decimal:  
* We start at 0 and go up one number at a time.  
* Once we reach 9, we’ve run out of single numbers.  
* Adding 1 more makes the 9 “roll over” to 0, and we carry 1 to the next place on the left.  
* Now that we have a two-digit number `10`, we continue onward.
* That’s why after 9 comes 10, after 19 comes 20, after 99 comes 100, and so on.

Each digit’s value depends on its position (or place) in the number. The rightmost digit is in the “ones” place, the next is the “tens” place, then “hundreds,” and so on. Mathematically, each place is a power of 10.  

Let’s break down the number **4,631** using our equation:  
```
(4 * 10^3) + (6 * 10^2) + (3 * 10^1) + (1 * 10^0)
(4 * 1000) + (6 * 100) + (3 * 10) + (1 * 1)
4000 + 600 + 30 + 1 = 4631
```
So the number 4,631 is really just a sum of each digit multiplied by its place value. Pretty straightforward, right? Good, because binary and hexadecimal follow the same exact rules, only with different bases.


***

# Binary (Base 2)
This is the number system used by all computers, old and new, simple and complex. In this system, the digits are referred to as "bits". With a number base of 2, there are only 2 possible values that a bit could be: 0 or 1; on or off. Many of the instructions used in M68K assembly, namely those that perform bitwise operations such as AND, OR, and bit-shifting, require an understanding of the binary system. Let's pull a number from the Sonic 1 disassembly and figure out its decimal equivalent using our formula. We'll handle a small one: %0111 1111. We can omit the far-left 0 for this exercise.
```
(1 * 2^6) + (1 * 2^5) + (1 * 2^4) + (1 * 2^3) + (1 * 2^2) + (1 * 2^1) + (1 * 2^0)
(1 * 64) + (1 * 32) + (1 * 16) + (1 * 8) + (1 * 4) + (1 * 2) + (1 * 1)
64 + 32 + 16 + 8 + 4 + 2 + 1 = 127
```
As you can see with just this example, even small binary numbers can become long and difficult to read. But if computers can't read decimal, and we cannot easily read binary, surely there must be a middle ground, right? Yes, there is!

***

# Hexadecimal (Base 16)
Hexadecimal is a number system with a number base of 16, meaning that each digit has one of 16 possible values: 0-9, followed by the letters A, B, C, D, E, and F, each representing the numbers 10 through 15. The big advantage of using hexadecimal is that larger numbers can be represented with smaller values.

***

Image Credit: [TechTarget](https://www.techtarget.com/whatis/definition/hexadecimal)
![Number Systems](https://cdn.ttgtmedia.com/rms/onlineimages/binary_vs_decimal_vs_hexadecimal_numbering-f.png)