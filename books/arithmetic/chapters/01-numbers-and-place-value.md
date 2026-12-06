# Chapter 1 — Numbers, quantities and the decimal place-value system

## What this chapter is about

Numbers allow us to describe how many, how much, how far, how long and how large. But a written numeral is not the same thing as the number it represents. Nor is a number, by itself, the whole of a measured quantity: a measurement also needs a unit.

This chapter builds the language needed for arithmetic. You will learn to read and construct numerals, explain the value of each digit, understand why zero matters, compare whole numbers and see how the same positional idea works in number systems other than base ten.

The central idea is simple but powerful:

> In a positional number system, a digit's contribution depends on both the digit and the place it occupies.

## Learning outcomes

By the end of the chapter, you should be able to:

- distinguish a number, a numeral, a digit, a quantity and a unit;
- distinguish natural numbers from whole numbers using the convention stated here;
- explain the decimal place-value system using powers of ten;
- identify the place and value of any digit in a whole-number numeral;
- write numerals in expanded form and reconstruct them from expanded form;
- explain the two roles of zero in whole-number notation;
- read and write large whole numbers using international and Indian grouping conventions;
- compare and order whole numbers reliably;
- explain positional notation in bases other than ten;
- convert modest whole numbers between decimal notation and other bases;
- inspect a numerical representation instead of accepting it merely because it looks familiar.

---

## 1. Numbers, numerals, digits and quantities

These words are related, but they do not mean the same thing.

### 1.1 A number is an abstract mathematical object

The number seven is not the printed symbol **7**, the spoken word “seven”, seven stones or seven metres. Those are different ways of representing or referring to the same number in suitable contexts.

A number can be represented in several ways:

| Representation | What it is |
|---|---|
| **7** | A numeral written with a digit |
| **VII** | A Roman-numeral representation |
| **seven** | The number written as a word |
| Seven dots | A visual representation |
| Seven objects | A collection with seven members |

The representations differ, but each can communicate the same number.

This distinction is useful because a representation can change while the mathematical value stays the same. For example, **7**, **07** and **007** represent the same whole-number value when interpreted as ordinary base-ten numerals.

### 1.2 A numeral is a representation of a number

A **numeral** is a symbol or group of symbols used to represent a number.

The symbols **8**, **VIII** and **1000₂** are different numerals. The first two both represent eight in their respective systems; the third also represents eight because \(1\times 2^3=8\). The base subscript tells us how to interpret the numeral.

A numeral is not self-explanatory until we know the notation being used. The string **101** means one hundred and one in base ten, but five in base two:

\[
101_{10}=101,\qquad 101_2=1\times 2^2+0\times2+1=5.
\]

The subscript is a compact way of naming the base. If no base is written in this book, assume base ten.

### 1.3 A digit is one symbol in a positional numeral

In the ordinary decimal system, the available digits are:

\[
0,1,2,3,4,5,6,7,8,9.
\]

A multi-digit numeral is built by arranging these symbols. The digit **4** is a symbol; its value in a particular numeral depends on its position.

For example, the digit **4** contributes:

- \(4\) in **4**;
- \(40\) in **40**;
- \(400\) in **400**;
- \(4,000\) in **4,000**.

The symbol has not changed. Its place has changed.

### 1.4 A quantity and its unit

A **quantity** is something that can be counted or measured. A numerical value tells us how many units of that quantity are being described.

Consider:

- 4 metres;
- 4 seconds;
- 4 kilograms.

Each expression uses the number four, but the quantities are different: length, time and mass. The unit is essential. Saying that a table is “4” without saying four what is incomplete whenever the context does not already supply the unit.

A useful distinction is:

\[
\text{measured quantity}=\text{numerical value}\times\text{unit}.
\]

For example,

\[
4\text{ metres}=4\times 1\text{ metre}.
\]

This is why units must not be dropped from scientific and engineering calculations. A number without its unit can lose the meaning of the measurement.

### 1.5 Counting numbers and whole numbers

For this book, we use the following convention:

- **Natural numbers** (also called counting numbers here): \(1,2,3,4,\ldots\)
- **Whole numbers**: \(0,1,2,3,4,\ldots\)

The dots mean that the list continues without end. There is no greatest natural number and no greatest whole number: after any whole number \(n\), the number \(n+1\) is greater.

You may encounter books that include zero among the natural numbers. That is a difference in convention, not a mathematical disagreement about the value of zero. Whenever the convention matters, state it clearly.

Fractions, negative numbers and non-whole decimals are not whole numbers. For example, \(3/2\), \(-4\) and \(2.7\) are not whole numbers. Some expressions that look different can still have a whole-number value: \(12/3=4\) and \(\sqrt{4}=2\).

**Pause and reason.** A label on a classroom door says “Room 007”. Is the label being used as a quantity or as an identifier? If it is an identifier, changing it to “Room 7” may cause confusion even though the numerical value is the same. Context determines what the symbols are doing.

---

## 2. Why position matters

### 2.1 The decimal system uses groups of ten

Our ordinary whole-number notation is a **base-ten**, or **decimal**, positional system.

Each place is worth ten times the place immediately to its right:

| Place | Value of one unit in that place | Power of ten |
|---|---:|---:|
| Ones | 1 | \(10^0\) |
| Tens | 10 | \(10^1\) |
| Hundreds | 100 | \(10^2\) |
| Thousands | 1,000 | \(10^3\) |
| Ten-thousands | 10,000 | \(10^4\) |
| Hundred-thousands | 100,000 | \(10^5\) |
| Millions | 1,000,000 | \(10^6\) |
| Ten-millions | 10,000,000 | \(10^7\) |
| Hundred-millions | 100,000,000 | \(10^8\) |

The exponent tells us how many factors of ten are multiplied together. By definition, \(10^0=1\). Then:

\[
10^1=10,\quad 10^2=10\times10=100,\quad
10^3=10\times10\times10=1,000.
\]

Each step to the left multiplies the place value by ten. Each step to the right divides it by ten.

### 2.2 The value contributed by a digit

A digit's **place** names its position. Its **place-value contribution** is the digit multiplied by the value of that position.

In **6,284**:

- the 6 is in the thousands place and contributes \(6\times1,000=6,000\);
- the 2 is in the hundreds place and contributes \(2\times100=200\);
- the 8 is in the tens place and contributes \(8\times10=80\);
- the 4 is in the ones place and contributes \(4\times1=4\).

Therefore,

\[
6,284=6,000+200+80+4.
\]

The numeral is a compact way of writing the sum of its place-value contributions.

### 2.3 A complete example with zero places

Consider:

\[
508,040,019.
\]

Read the positions from right to left:

| Digit | Place | Contribution |
|---:|---|---:|
| 9 | Ones | 9 |
| 1 | Tens | 10 |
| 0 | Hundreds | 0 |
| 0 | Thousands | 0 |
| 4 | Ten-thousands | 40,000 |
| 0 | Hundred-thousands | 0 |
| 8 | Millions | 8,000,000 |
| 0 | Ten-millions | 0 |
| 5 | Hundred-millions | 500,000,000 |

So:

\[
\begin{aligned}
508,040,019={}&500,000,000\\
&+8,000,000+40,000+10+9.
\end{aligned}
\]

Notice that a zero digit contributes zero in its own place. It still matters because it keeps the non-zero digits in their correct positions.

### 2.4 Expanded form

Writing a number as the sum of its place-value contributions is called **expanded form**.

For example:

\[
42,706=40,000+2,000+700+6.
\]

A zero contribution can be shown or omitted:

\[
40,206=40,000+200+6.
\]

Or, with every position displayed:

\[
40,206=40,000+0+200+0+6.
\]

Both expressions have the same value. Including zero terms can make the place structure easier to inspect.

### 2.5 Expanded notation using powers of ten

The same idea can be written compactly with powers:

\[
42,706=4\times10^4+2\times10^3+7\times10^2+0\times10^1+6\times10^0.
\]

More generally, a whole-number numeral with digits \(d_k,d_{k-1},\ldots,d_1,d_0\) has value

\[
d_k10^k+d_{k-1}10^{k-1}+\cdots+d_1 10+d_0,
\]

where every digit \(d_i\) is one of \(0,1,\ldots,9\).

This formula is not a shortcut to memorise. It states exactly how positional decimal notation works.

### 2.6 Why the representation is unambiguous

A valid decimal numeral uses only the digits 0 through 9, with one digit assigned to each power of ten. The representation of a whole number is unique once unnecessary leading zeros are removed.

Here is the basic reason. When a whole number is divided by 10, the remainder is its ones digit. Therefore two decimal representations of the same number must have the same ones digit. Remove that digit and divide the remaining value by 10; the same reasoning determines the tens digit. Repeating this argument determines every digit.

This is a mathematical reason that place-value notation is reliable: the positions and digits determine one exact value, and one whole-number value determines one standard numeral.

---

## 3. Zero is more than “nothing”

Zero has two roles in ordinary whole-number notation.

### 3.1 Zero as a number

Zero represents a quantity with no units. If a box contains no objects, the number of objects in it is zero.

Zero is also the additive identity:

\[
n+0=n
\]

for every whole number \(n\). Adding zero does not change the number.

### 3.2 Zero as a placeholder

In a positional system, zero can hold a place where there are no units of that place.

Compare:

\[
305=3\times100+0\times10+5
\]

with

\[
35=3\times10+5.
\]

The zero in **305** says that there are no tens, while preserving the three hundreds. Without that placeholder, the same two non-zero symbols would form **35**, a different number.

Similarly:

- **507** means five hundreds, zero tens and seven ones;
- **57** means five tens and seven ones.

The zero is not decorative. It prevents the other digits from sliding into different places.

### 3.3 Leading zeros and trailing zeros

A zero at the beginning of an ordinary whole-number numeral does not change its value:

\[
00084=84.
\]

Such zeros are called **leading zeros**. In ordinary numerical work, they are usually omitted.

Zeros at the end can change the value:

\[
84\neq840\neq8,400.
\]

The reason is positional: each added trailing zero shifts the non-zero digits one place to the left.

But context matters. A code, room number, product identifier or registration number may preserve leading zeros because it is a label rather than a numerical quantity. **0042** as an ordinary whole-number quantity equals 42; a record labelled **0042** may be a different identifier from a record labelled **42**.

**Do not decide what a zero means by appearance alone.** Ask what the numeral represents.

---

## 4. Reading and writing large whole numbers

### 4.1 Groups of three in the international convention

In the international grouping convention used in many textbooks, digits are grouped in threes from the right:

\[
12,345,678.
\]

The groups are:

| Group | Digits | Name |
|---|---:|---|
| Millions | 12 | Twelve million |
| Thousands | 345 | Three hundred forty-five thousand |
| Ones | 678 | Six hundred seventy-eight |

The number is read:

**Twelve million, three hundred forty-five thousand, six hundred seventy-eight.**

The comma is a grouping mark. It does not change the value of the number.

### 4.2 Indian grouping convention

In India, large numbers are commonly grouped differently after the first three digits:

\[
12,345,678=1,23,45,678.
\]

This is read:

**One crore, twenty-three lakh, forty-five thousand, six hundred seventy-eight.**

The two written forms represent exactly the same integer. They do not describe different quantities. The grouping and naming conventions differ.

Common Indian place names include:

| Value | Indian name |
|---:|---|
| 1,000 | One thousand |
| 1,00,000 | One lakh |
| 10,00,000 | Ten lakh |
| 1,00,00,000 | One crore |

For international communication, it is often useful to state the digits as well as the words, especially when a reader may use a different naming convention.

### 4.3 Writing a numeral from words

A safe method is to build each named group separately.

Example: **six million, forty-two thousand, nine**.

- Six million gives the group **6**.
- Forty-two thousand gives the group **042**.
- Nine gives the group **009**.

Together:

\[
6,042,009.
\]

The groups after the first must have three digit places. Empty places are written with zeros. This prevents the groups from sliding together.

### 4.4 Avoid ambiguous grouping

Use one grouping convention consistently in a piece of writing. Do not mix international and Indian commas in a way that makes a number hard to interpret.

In the SI style, groups of three digits may be separated by spaces, not by commas or dots inserted between the groups (BIPM, 2026, §5.4.4). This is a formatting convention; specialised contexts such as financial statements, engineering drawings and computer-readable strings may use other conventions. Whatever convention is selected, define it and apply it consistently.

---

## 5. Comparing and ordering whole numbers

A number line places smaller whole numbers to the left and larger whole numbers to the right.

\[
0<1<2<3<4<5<\cdots
\]

The symbols mean:

- \(<\): less than;
- \(>\): greater than;
- \(=\): equal to.

### 5.1 Compare the number of digits

For standard positive whole-number numerals without leading zeros, the numeral with more digits represents a larger number.

For example:

\[
9,999<10,000.
\]

The first number has four digits; the second has five.

This rule works because the smallest five-digit whole number, 10,000, is larger than every four-digit whole number, whose greatest member is 9,999.

### 5.2 Compare from left to right

If two positive whole numbers have the same number of digits, compare their digits from the left.

Example:

\[
5,090,002\quad\text{and}\quad5,089,999.
\]

The millions digits are equal (5). The hundred-thousands digits are equal (0). At the ten-thousands place, the first number has 9 and the second has 8. Since \(9>8\), the first number is larger:

\[
5,090,002>5,089,999.
\]

Do not start comparing from the right. The leftmost place is the largest place and usually settles the comparison first.

### 5.3 Equality is about value, not appearance

The numerals **42**, **042** and **00042** have the same whole-number value. The way they are written may serve different formatting or identification purposes, but as ordinary numerical values they are equal.

---

## 6. A first look at other bases

Decimal notation is familiar, but the idea of positional notation is not limited to ten.

### 6.1 What a base tells us

A base tells us how many different digit values are available and how much each place is worth.

In base ten, we use ten digits: 0 through 9. Each place is ten times the place to its right.

In base five, we use five digits: 0, 1, 2, 3 and 4. Each place is five times the place to its right.

In base two, we use only 0 and 1. Each place is twice the place to its right.

A base must be a whole number greater than or equal to 2. In base \(b\), the allowed digits are:

\[
0,1,2,\ldots,b-1.
\]

A digit equal to the base itself is not allowed. For example, the digit 5 cannot appear in a standard base-five numeral.

### 6.2 Place values in base five

The first few base-five places are:

| Place | Value |
|---|---:|
| Ones | \(5^0=1\) |
| Fives | \(5^1=5\) |
| Twenty-fives | \(5^2=25\) |
| One-hundred-twenty-fives | \(5^3=125\) |
| Six-hundred-twenty-fives | \(5^4=625\) |

Consider the numeral \(324_5\). Its value is:

\[
3\times25+2\times5+4\times1
=75+10+4
=89.
\]

Therefore:

\[
324_5=89_{10}.
\]

The subscript makes the interpretation explicit. Without it, this book treats a numeral as base ten.

### 6.3 Convert another base to decimal

To convert a base-\(b\) numeral to decimal, multiply each digit by its place value and add.

For example:

\[
302_4=3\times4^2+0\times4^1+2\times4^0
=48+0+2
=50.
\]

The allowed base-four digits are only 0, 1, 2 and 3. The digit 4 would be invalid in a base-four numeral.

### 6.4 Convert decimal to another base

To convert a positive decimal whole number to base \(b\), repeatedly divide by \(b\), recording each remainder. Read the remainders from bottom to top.

Example: convert 73 to base five.

| Division | Quotient | Remainder |
|---|---:|---:|
| \(73\div5\) | 14 | 3 |
| \(14\div5\) | 2 | 4 |
| \(2\div5\) | 0 | 2 |

Read the remainders upwards: \(243_5\).

Check:

\[
243_5=2\times25+4\times5+3=50+20+3=73.
\]

The check is important. A conversion method should produce a result that can be verified by converting back.

### 6.5 Binary notation

Base two is called **binary**. It uses only 0 and 1. Its place values are powers of two:

\[
1,2,4,8,16,32,64,128,\ldots
\]

For example:

\[
1100100_2=1\times64+1\times32+0\times16+0\times8+1\times4+0\times2+0
=100.
\]

Binary notation is central to digital computing because electronic systems can represent two distinguishable states in many practical ways. The mathematics of positional representation is the same idea we have used in decimal; only the base and place values change.

---

## 7. Common errors and how to diagnose them

| Incorrect idea or method | Why it fails | Better way to think |
|---|---|---|
| “The digit 6 always means six.” | Its contribution depends on its place. | Name the place, then multiply the digit by that place value. |
| “Zero has no use because it adds nothing.” | A zero can preserve the positions of other digits. | Check what the numeral would mean if the zero were removed. |
| “A longer-looking written form must be larger.” | Leading zeros do not change ordinary numerical value. | Compare the values, not the number of printed symbols. |
| “The number 101 always means one hundred and one.” | The interpretation depends on the base. | Check the stated base before evaluating a numeral. |
| “A number and a measurement are identical.” | A measurement also requires a unit. | State the numerical value and the unit. |
| “All books use the word natural number in exactly the same way.” | Conventions about including zero differ. | State the convention being used. |
| “The commas make a number larger or smaller.” | Commas only help group digits. | Remove grouping marks and interpret the digits by place. |

When you see an error, do not merely memorise the corrected answer. Identify which definition, place value or assumption was misunderstood.

---

## 8. Where this idea appears beyond arithmetic

### 8.1 Measurement and science

A reading such as **2,500** is not fully informative without knowing what is being counted or measured. It could mean 2,500 grams, 2,500 seconds, 2,500 cells or 2,500 currency units. The numeral supplies a number; the context and unit supply the quantity's meaning.

Scientists and engineers therefore record units and use consistent measurement conventions. A calculation that silently mixes metres and centimetres can be wrong even when the arithmetic operations are performed correctly.

### 8.2 Computing

Computers commonly represent information using binary digits, often called bits. The same positional logic applies:

\[
1011_2=1\times8+0\times4+1\times2+1=11.
\]

A computer's internal representation is not a different kind of arithmetic. It is a different numeral system for representing values.

### 8.3 Everyday information and identifiers

A number printed on a receipt may represent an amount; a number printed on a queue ticket may identify a place in a sequence; a number printed as a postal code may be part of an address. These uses should not be confused.

Ask: **Am I calculating with this symbol, measuring something, counting objects or identifying a record?** The answer tells you how to interpret it.

### 8.4 A habit of independent checking

Whenever someone presents a large number, ask:

1. What exactly is being counted or measured?
2. What unit is being used?
3. Which numeral convention is being followed?
4. Does the grouping make the number easy to read?
5. Are the digits in the places claimed?

These questions are small, but they prevent large misunderstandings.

---

## 9. Chapter summary

- A **number** is an abstract mathematical value; a **numeral** is a representation of it.
- A **digit** is a symbol used in a numeral. In decimal notation the digits are 0 through 9.
- A **quantity** is counted or measured; a measured quantity needs a unit.
- In this book, natural numbers begin at 1, while whole numbers include 0.
- Decimal notation is positional: each place is ten times the place to its right.
- A digit's contribution equals the digit multiplied by its place value.
- Expanded form shows the sum of these contributions.
- Zero can represent no units and can preserve an empty place.
- Leading zeros do not change an ordinary whole-number value, though they can matter in identifiers.
- International and Indian grouping conventions write the same values using different groupings and names.
- Compare whole numbers by digit count and then, when needed, from left to right.
- In base \(b\), each place is a power of \(b\), and valid digits range from 0 to \(b-1\).

Before moving on, make sure you can explain *why* the digit positions matter. The next chapters will use this understanding to build addition, subtraction, multiplication and division.

---

# End-of-Chapter Problems

Attempt the questions before opening the Hints, Answer Key or Full Solutions. The problems are intentionally mixed: some test vocabulary, some require accurate place-value work, and others ask you to explain, diagnose or construct representations.

## A. Meaning and mathematical language

**1.** Explain the difference between a number and a numeral. Give three different representations of the same number.

**2.** Using this book's convention that natural numbers begin at 1 and whole numbers include 0, classify each value as natural, whole, both or neither:  
(a) \(0\)  
(b) \(1\)  
(c) \(2.5\)  
(d) \(-3\)  
(e) \(12/3\)  
(f) \(\sqrt{4}\)

**3.** Give two examples of different measured quantities that use the numerical value 4. Explain why the unit matters.

**4.** Decide whether this statement is correct and justify your answer: “The digit 7 always contributes 7 to the value of a numeral.”

**5.** Construct two decimal numerals in which the digit 4 has place-value contributions that differ by a factor of 10. State both contributions and explain the difference.

## B. Place value

**6.** In \(8,431,205\), identify the place and value of the digit 3.

**7.** In \(6,040,719\), what is the place-value contribution of the digit 4?

**8.** List the place and contribution of every 5 in \(5,050,505\).

**9.** Identify every place occupied by a zero in \(902,040,008\).

**10.** Which digit contributes \(70,000\) in \(4,572,061\)? State its place.

## C. Expanded form and powers of ten

**11.** Write \(3,608,042\) in expanded form, omitting zero terms.

**12.** Write the following expression as a decimal numeral:

\[
9\times10^6+2\times10^4+3\times10^2+8.
\]

**13.** Write as one decimal numeral:

\[
7,000,000+500,000+600+20+9.
\]

**14.** Evaluate and write as a decimal numeral:

\[
4\times10^5+8\times10^3+1\times10^2+6\times10+7.
\]

**15.** Write the values of \(10^0,10^1,10^2,10^3,10^4\) and \(10^5\). Explain the pattern.

## D. Reading and writing numerals

**16.** Write \(12,405,080\) in words using the international grouping convention.

**17.** Write “three hundred six million, twenty thousand, nine” as a decimal numeral.

**18.** Write \(9,030,014\) in words using the international grouping convention.

**19.** Write \(12,345,678\) using Indian comma grouping and write it in words using the Indian naming convention.

**20.** Explain why **0042** and **42** represent the same whole-number value in an ordinary decimal calculation, but may not be interchangeable as identifiers.

## E. Comparing and ordering

**21.** Insert \(<\), \(>\) or \(=\):

\[
560,090\quad\Box\quad560,900.
\]

Explain the first place at which the numerals differ.

**22.** Insert \(<\), \(>\) or \(=\):

\[
7,099,999\quad\Box\quad7,100,000.
\]

Explain why the comparison is not decided by the last digit.

**23.** Arrange these numbers in ascending order:

\[
90,\quad900,\quad9,009,\quad909,\quad9,090.
\]

**24.** Using each of the digits \(0,2,2,4,7,9\) exactly once, construct the smallest and the largest possible six-digit whole numbers.

**25.** In \(5,4x2,100\), \(x\) is one decimal digit. Find all values of \(x\) for which

\[
5,4x2,100>5,432,100.
\]

## F. Constructing and interpreting whole numbers

**26.** Give the predecessor and successor of \(999,999\).

**27.** Construct the whole number with 3 in the ten-thousands place, 8 in the hundreds place and 2 in the ones place, with every other digit zero.

**28.** What digit is in the ten-thousands place in \(706,041,208\)?

**29.** Explain the relationship between \(47,000\) and \(47\) using a multiplication statement and a power of ten.

**30.** According to the convention adopted in this book, is 0 a natural number? Explain why a reader should state the convention rather than assume every author uses the same one.

**31.** Express \(1,000,000\) as a product involving a single digit and a power of ten.

**32.** Arrange these numbers in ascending order:

\[
1,250,\quad1,025,\quad1,205,\quad1,520,\quad1,052.
\]

**33.** Use each digit \(0,1,2,3,4,5,6\) exactly once. Construct the smallest and the largest possible seven-digit whole numbers.

**34.** Explain the two roles of zero in whole-number notation. Use one example where zero is the number being represented and another where zero is a placeholder.

**35.** Are **0084** and **84** equal as ordinary whole-number values? Could they be different in a list of room identifiers? Explain.

**36.** A learner says: “The four 5s in \(5,050,505\) all have the same value because they are the same digit.” Identify the error and give the four contributions.

**37.** A classroom is labelled “Room 042”. Explain why treating this label as a numerical quantity may be inappropriate.

**38.** How many digits are in \(100,000,000\)? In which place is its non-zero digit?

**39.** A numeral has digit 1 in the thousands place and zero in every other place. What number does it represent, and how many times the value of one is that?

**40.** Give one seven-digit whole number with a zero in the ten-thousands place and a non-zero digit in every other place. Explain how you checked the place of the zero.

## G. Positional notation in other bases

For Questions 41–52, show the place-value calculation. A subscript identifies the base.

**41.** Convert \(324_5\) to decimal.

**42.** Convert \(302_4\) to decimal.

**43.** Convert decimal 73 to base five.

**44.** Convert decimal 100 to binary.

**45.** Is \(507_8\) a valid base-eight numeral? If it is, convert it to decimal.

**46.** Is \(128_8\) a valid base-eight numeral? Explain.

**47.** Convert \(132_4\) to decimal.

**48.** Convert \(1200_3\) to decimal.

**49.** Compare \(111_2\) and \(100_2\). Which is larger, and what are their decimal values?

**50.** What is the decimal value of the numeral \(1000_5\)? Explain which place the leading 1 occupies.

**51.** Which digits are permitted in base seven? Is 6 valid? Is 7 valid?

**52.** Convert decimal 42 to base three.

## H. Reasoning, error diagnosis and creation

**53.** Explain why the 7 in **7**, the 7 in **70** and the 7 in **700** do not contribute the same value.

**54.** In base ten, explain why moving a non-zero digit one place to the left multiplies its place-value contribution by 10. Use powers of ten in your explanation.

**55.** Give a seven-digit whole number whose digits add to 21 and which contains exactly one zero. Show that your example meets both conditions.

**56.** Construct two different seven-digit whole-number numerals with the same digit sum but different values. Explain why the digit sum alone does not determine the number.

**57.** A learner writes:

\[
405,007=4\times100,000+5\times100+7.
\]

Find the error and give the correct expanded form.

**58.** A water tank is recorded as holding \(1,250\) litres. Write its numerical value in expanded form and explain what information the word “litres” adds.

**59.** Use each of the digits \(0,2,3,4,5,6\) exactly once to form the smallest six-digit whole number that ends in 5. Explain how you chose the first and last digits.

**60.** Choose a base from 2 to 10 and express decimal 100 in that base. Show the place-value expansion that proves your answer. There may be several valid answers because you may choose different bases.

---

# Hints

Hints are grouped by problem number. Try each question before reading its hint. A hint should point you toward a method, not replace your reasoning.

1. Think of the mathematical value separately from the symbols used to communicate it.
2. Evaluate each expression first. Then compare its value with the definitions of natural and whole numbers used in this book.
3. Keep the number fixed and change the unit. Ask what physical property is being measured.
4. Look at the place occupied by 7 in more than one numeral.
5. Put 4 in two adjacent places, then compare the contributions.
6. Read the positions from right to left, beginning with ones.
7. Identify the power of ten associated with the 4 before multiplying.
8. There are four occurrences of the digit 5. Their positions are not the same.
9. Separate the numeral into groups of three, then inspect each digit position.
10. Ask which place value multiplied by 7 gives 70,000.
11. Write one term for each non-zero digit, using its position.
12. Calculate each power-of-ten term, then add the terms.
13. Place each non-zero addend into its correct column; retain empty places with zeros.
14. Evaluate each coefficient-times-power term separately before adding.
15. Multiply by 10 each time the exponent increases by one.
16. Split the number into groups of three from the right.
17. Create one three-digit group for millions, thousands and ones. Use zeros in empty places.
18. Identify the millions, thousands and ones groups.
19. Indian grouping places the first comma after the final three digits and then groups pairs.
20. Distinguish a value used for calculation from a label used to identify something.
21. The numbers have equal hundred-thousands and ten-thousands prefixes; inspect the hundreds group.
22. Compare from the left, not from the units digit.
23. First separate the three-digit and four-digit numbers; then compare the remaining numbers from left to right.
24. For the smallest number, the first digit cannot be zero. For the largest, put the largest digit first.
25. The first two digits are the same. Compare the digit x with the corresponding digit 3.
26. The predecessor is one less; the successor is one more.
27. Write the required non-zero contributions and add them.
28. Group the number as 706 | 041 | 208 and locate the ten-thousands position in the middle group.
29. Compare the number of zeros or write 47 as \(47\times10^0\).
30. Use the definitions in Section 1.5; remember that other books may choose another convention.
31. A one followed by six zeros is a power of ten.
32. The numbers have four digits. Compare their digits from the left.
33. To make the smallest number, the first digit must be the smallest non-zero digit.
34. One role describes a quantity of zero; the other keeps a place empty in a positional numeral.
35. Consider whether the symbols are used for arithmetic or as a code.
36. Read each 5 from left to right and assign its power of ten.
37. A room label identifies a location; it is not necessarily a count of rooms.
38. Count the digits, not the commas. The first non-zero digit is farthest left.
39. The thousands place is \(10^3\).
40. Write the positions above your proposed numeral, beginning from the right.
41. Expand using powers of five.
42. Expand using powers of four.
43. Repeatedly divide by five and read the remainders from bottom to top.
44. Repeatedly divide by two; alternatively, build 100 from powers of two.
45. Base eight permits digits from 0 to 7.
46. Check each digit against the allowed base-eight digits.
47. Use \(4^2,4^1,4^0\).
48. Use \(3^3,3^2,3^1,3^0\).
49. Evaluate both binary numerals using powers of two.
50. The leftmost digit in a four-place base-five numeral occupies the \(5^3\) place.
51. A base uses exactly as many digit symbols as its base value, beginning with zero.
52. Divide by three and record the remainders.
53. The place value is different in each numeral.
54. Compare \(10^k\) with the place immediately to its left.
55. Choose seven digits with exactly one zero and check their sum.
56. Rearrange a set of digits; preserve their sum but change which digits occupy the largest places.
57. The 5 is in the thousands place, not the hundreds place.
58. Separate thousands, hundreds, tens and ones; keep the measurement unit attached.
59. The final digit is fixed at 5. The first digit cannot be zero; arrange the other available digits to make the value as small as possible.
60. Choose a base that makes 100 convenient to express as a sum of powers of that base.

---

# Answer Key

1. A number is the mathematical value; a numeral is a representation. For example, seven can be represented by **7**, **VII** and the word “seven”.
2. (a) whole only; (b) both natural and whole; (c) neither; (d) neither; (e) both, since \(12/3=4\); (f) both, since \(\sqrt4=2\).
3. Example: 4 metres and 4 seconds. Both use numerical value 4, but one measures length and the other measures time.
4. Incorrect. In **7** it contributes 7; in **70** it contributes 70; in **700** it contributes 700.
5. Example: in **4,000**, the 4 contributes 4,000; in **400**, it contributes 400. The first contribution is 10 times the second.
6. Ten-thousands place; contribution 30,000.
7. Ten-thousands place; contribution 40,000.
8. The four contributions are 5,000,000 (millions), 50,000 (ten-thousands), 500 (hundreds) and 5 (ones).
9. Ten-millions, hundred-thousands, thousands, hundreds and tens.
10. The digit 7 in the ten-thousands place.
11. \(3,000,000+600,000+8,000+40+2\).
12. \(9,020,308\).
13. \(7,500,629\).
14. \(408,167\).
15. \(1; 10; 100; 1,000; 10,000; 100,000\); each value is 10 times the previous one.
16. Twelve million, four hundred five thousand, eighty.
17. \(306,020,009\).
18. Nine million, thirty thousand, fourteen.
19. \(1,23,45,678\); one crore, twenty-three lakh, forty-five thousand, six hundred seventy-eight.
20. Leading zeros do not change an ordinary whole-number value, but an identifier may use them as part of its fixed label.
21. \(560,090<560,900\); the hundreds digit is 0 in the first and 9 in the second.
22. \(7,099,999<7,100,000\); at the hundred-thousands position, 0 is less than 1 after the shared leading 7 million.
23. \(90<900<909<9,009<9,090\).
24. Smallest: \(202,479\). Largest: \(974,220\).
25. \(x=4,5,6,7,8,9\).
26. Predecessor \(999,998\); successor \(1,000,000\).
27. \(30,802\).
28. 4.
29. \(47,000=47\times1,000=47\times10^3\).
30. No. Under this book's convention, natural numbers begin at 1. Other authors may include 0, so the convention should be stated.
31. \(1\times10^6\).
32. \(1,025<1,052<1,205<1,250<1,520\).
33. Smallest \(1,023,456\); largest \(6,543,210\).
34. Zero is both a number representing no units and a placeholder, as in \(305=3\times100+0\times10+5\).
35. They are equal as ordinary whole-number values. They may be different identifiers because a fixed code can preserve leading zeros.
36. The digit's contribution changes with position: 5,000,000; 50,000; 500; 5.
37. **042** is being used as a location label, not as a count. Rewriting it as **42** may change the identifier even though the numerical value is equal.
38. Nine digits; the 1 is in the hundred-millions place.
39. \(1,000\); it is 1,000 times the value of one.
40. Example: \(1,203,456\). The ten-thousands place is the third digit from the left in this seven-digit numeral, and it is 0.
41. \(89\).
42. \(50\).
43. \(243_5\).
44. \(1100100_2\).
45. Yes. \(507_8=5\times64+0\times8+7=327\).
46. No. Base eight permits only 0 through 7; the digit 8 is invalid.
47. \(30\).
48. \(45\).
49. \(111_2=7\) and \(100_2=4\); therefore \(111_2>100_2\).
50. \(125\); the 1 occupies the \(5^3\) place.
51. Permitted digits: 0, 1, 2, 3, 4, 5 and 6. Six is valid; seven is not.
52. \(1120_3\).
53. Their contributions are 7, 70 and 700 because the digit occupies ones, tens and hundreds places respectively.
54. A move from \(10^k\) to \(10^{k+1}\) changes the contribution by the factor \(10^{k+1}/10^k=10\).
55. Example: \(1,234,056\). Its digits sum to \(1+2+3+4+0+5+6=21\), and it contains one zero.
56. Example: \(1,234,560\) and \(6,543,210\). Both have digit sum 21, but their place-value contributions differ.
57. Correct expansion: \(400,000+5,000+7\).
58. \(1,000+200+50\) litres. “Litres” identifies the unit of volume.
59. \(203,465\).
60. Answers vary. Example: \(100_{10}=400_5=4\times5^2\).

---

# Full Solutions

## A. Meaning and mathematical language

**1. Number and numeral**

A number is the mathematical value being described. A numeral is one representation of that value. The number seven can be written as **7** in decimal notation, **VII** in Roman notation, or as the word “seven”. The symbols look different, but the value they communicate is the same. This distinction becomes especially important when the same digit string has different values in different bases.

**2. Natural and whole numbers**

Apply the definitions from Section 1.5:

- \(0\) is a whole number but not a natural number under this book's convention.
- \(1\) is both natural and whole.
- \(2.5\) is neither because it is not an integer.
- \(-3\) is neither because it is negative.
- \(12/3=4\), so it is both natural and whole.
- \(\sqrt4=2\), so it is both natural and whole.

The classification depends on the value of each expression, not merely on how it is written.

**3. Numerical value and unit**

For example, 4 metres measures a length, while 4 seconds measures a time interval. Both use the number 4, but they describe different kinds of quantities. The unit tells us what is being measured. Without it, the statement “the length is 4” is incomplete unless the unit is already understood.

**4. The contribution of digit 7**

The statement is false. In **7**, the digit is in the ones place and contributes 7. In **70**, it is in the tens place and contributes 70. In **700**, it is in the hundreds place and contributes 700. The digit symbol is unchanged; the place-value multiplier changes.

**5. Contributions differing by a factor of 10**

One valid construction is **4,000** and **400**. In the first numeral, 4 is in the thousands place, so its contribution is \(4\times1,000=4,000\). In the second, it is in the hundreds place, so its contribution is \(4\times100=400\). Since \(4,000/400=10\), the contributions differ by a factor of 10.

## B. Place value

**6. Digit 3 in \(8,431,205\)**

Starting at the right, the places are ones, tens, hundreds, thousands, ten-thousands, hundred-thousands, millions and so on. The digit 3 is in the ten-thousands place. Its contribution is:

\[
3\times10,000=30,000.
\]

**7. Digit 4 in \(6,040,719\)**

The groups are 6 | 040 | 719. The digit 4 is in the ten-thousands place. Therefore:

\[
4\times10,000=40,000.
\]

**8. Every 5 in \(5,050,505\)**

Read from left to right:

- The first 5 is in the millions place: \(5\times1,000,000=5,000,000\).
- The second 5 is in the ten-thousands place: \(5\times10,000=50,000\).
- The third 5 is in the hundreds place: \(5\times100=500\).
- The fourth 5 is in the ones place: \(5\times1=5\).

The same digit contributes four different values because it appears in four different positions.

**9. Zero places in \(902,040,008\)**

Write the numeral in groups: 902 | 040 | 008.

From left to right, the zero digits occupy:

- ten-millions;
- hundred-thousands;
- thousands;
- hundreds;
- tens.

The non-zero digits remain in their own positions because the zeros hold the empty places.

**10. Contribution of 70,000 in \(4,572,061\)**

The digit 7 is in the ten-thousands place. Its contribution is:

\[
7\times10,000=70,000.
\]

## C. Expanded form and powers of ten

**11. Expanded form of \(3,608,042\)**

The non-zero digits contribute:

\[
\begin{aligned}
3,608,042
&=3\times1,000,000+6\times100,000\\
&\quad+8\times1,000+4\times10+2\\
&=3,000,000+600,000+8,000+40+2.
\end{aligned}
\]

**12. Convert the power expression to a numeral**

Evaluate each term:

\[
9\times10^6=9,000,000,\quad
2\times10^4=20,000,
\]

\[
3\times10^2=300,\quad 8=8.
\]

Add them:

\[
9,000,000+20,000+300+8=9,020,308.
\]

**13. Combine the expanded terms**

\[
\begin{aligned}
&7,000,000+500,000+600+20+9\\
&=7,500,000+629\\
&=7,500,629.
\end{aligned}
\]

The missing ten-thousands, thousands and hundreds contributions are zero, so their places must remain in the numeral.

**14. Evaluate the coefficient expression**

\[
\begin{aligned}
4\times10^5&=400,000,\\
8\times10^3&=8,000,\\
1\times10^2&=100,\\
6\times10&=60,\\
7\times10^0&=7.
\end{aligned}
\]

Then:

\[
400,000+8,000+100+60+7=408,167.
\]

**15. Powers of ten**

\[
\begin{aligned}
10^0&=1,\\
10^1&=10,\\
10^2&=100,\\
10^3&=1,000,\\
10^4&=10,000,\\
10^5&=100,000.
\end{aligned}
\]

Each time the exponent increases by one, the value is multiplied by 10. This is why adjacent decimal places differ by a factor of 10.

## D. Reading and writing numerals

**16. \(12,405,080\) in words**

Split into groups of three: 12 | 405 | 080.

- 12 in the millions group: twelve million.
- 405 in the thousands group: four hundred five thousand.
- 080 in the ones group: eighty.

Therefore: **Twelve million, four hundred five thousand, eighty.**

**17. Words to numeral**

“Three hundred six million” gives the first group 306. “Twenty thousand” gives the second group 020. “Nine” gives the final group 009.

Combining the three groups gives:

\[
306\;|\;020\;|\;009=306,020,009.
\]

**18. \(9,030,014\) in words**

The groups are 9 | 030 | 014.

- 9 million;
- 30 thousand;
- 14.

Therefore the number is **nine million, thirty thousand, fourteen**.

**19. Indian grouping**

The international grouping is \(12,345,678\). In Indian grouping it is \(1,23,45,678\): one crore, twenty-three lakh, forty-five thousand, six hundred seventy-eight. Grouping changes how the digits are separated and named, not the underlying integer.

**20. Leading zeros and identifiers**

As an ordinary decimal numeral, **0042** represents:

\[
0\times1,000+0\times100+4\times10+2=42.
\]

The leading zero contributions are zero, so the value equals 42. But an identifier is a label. A system may distinguish record **0042** from record **42** because the exact sequence of characters is part of the code. Before removing zeros, determine whether the string is a quantity or an identifier.

## E. Comparing and ordering

**21. Compare \(560,090\) and \(560,900\)**

The hundred-thousands, ten-thousands and thousands digits agree. At the hundreds place, the first number has 0 and the second has 9. Therefore:

\[
560,090<560,900.
\]

**22. Compare \(7,099,999\) and \(7,100,000\)**

Both have seven digits and begin with 7 in the millions place. Compare the next positions from left to right. At the hundred-thousands place, the first number has 0 and the second has 1. Hence:

\[
7,099,999<7,100,000.
\]

The final digits are not decisive because the first place at which the numbers differ already settles the comparison.

**23. Ascending order**

First list the two-digit and three-digit values: 90, 900, 909. The two four-digit values are 9,009 and 9,090, and 9,009 is smaller because its tens digit is 0 while the tens digit of 9,090 is 9. Therefore the full order is:

\[
90<900<909<9,009<9,090.
\]

**24. Smallest and largest six-digit numerals**

For the smallest, the first digit cannot be zero. Put the smallest non-zero digit, 2, first, then arrange the remaining digits in ascending order:

\[
202,479.
\]

For the largest, arrange all digits in descending order:

\[
974,220.
\]

**25. Values of x**

The numerals are **5,4x2,100** and **5,432,100**. Their first two digits agree. The first differing position is the ten-thousands place: it contains \(x\) in the first numeral and 3 in the second. The first numeral is greater exactly when \(x>3\). Since \(x\) is a decimal digit:

\[
x\in\{4,5,6,7,8,9\}.
\]

## F. Constructing and interpreting whole numbers

**26. Predecessor and successor**

One less than 999,999 is 999,998. One more is 1,000,000. The successor has seven digits because adding one to a number made entirely of nines causes each position to roll over to zero and creates a new leading 1.

**27. Build the required number**

The contributions are:

\[
3\times10,000+8\times100+2=30,000+800+2.
\]

The number is:

\[
30,802.
\]

**28. Ten-thousands digit**

Group the number as 706 | 041 | 208. In the thousands group **041**, the digits represent hundred-thousands, ten-thousands and thousands. The ten-thousands digit is 4.

**29. Relationship between 47,000 and 47**

The 7 in 47 has value 7 ones, while in 47,000 the digits have been shifted three places to the left. Thus:

\[
47,000=47\times1,000=47\times10^3.
\]

The value is one thousand times as large.

**30. Is zero natural?**

Under the convention chosen here, no. Natural numbers begin at 1; whole numbers begin at 0. Some mathematical authors define natural numbers to include zero. Because both conventions occur, a writer should state the convention when it affects an argument.

**31. One million as a power**

\[
1,000,000=1\times10^6.
\]

The exponent 6 indicates six factors of ten.

**32. Ascending order**

All five values have four digits. Compare from left to right:

\[
1,025<1,052<1,205<1,250<1,520.
\]

The comparison is settled at the first position where a pair differs.

**33. Smallest and largest seven-digit numerals**

For the smallest number, the first digit must be the smallest non-zero digit, 1. Then place 0 and arrange the remaining digits in increasing order:

\[
1,023,456.
\]

For the largest, arrange the digits in decreasing order:

\[
6,543,210.
\]

**34. Two roles of zero**

As a number, zero represents a quantity containing no units. For example, a container with no objects contains 0 objects.

As a placeholder, zero keeps a place empty while preserving the positions of other digits. For example:

\[
305=3\times100+0\times10+5.
\]

If the zero is removed, **35** is formed, which is a different value.

**35. Numerals and room identifiers**

As ordinary whole-number values, **0084** and **84** are equal because the two leading zeros contribute nothing. A room identifier is different: it is a label, and the exact characters may be used to distinguish one room from another. Therefore a system may require the leading zeros to be retained.

**36. Different contributions of the four 5s**

The four 5s in \(5,050,505\) occupy the millions, ten-thousands, hundreds and ones places. Their contributions are:

\[
5,000,000,\quad50,000,\quad500,\quad5.
\]

The claim fails because place value depends on position, not just on the digit symbol.

**37. Room 042**

The label identifies a room. It does not necessarily mean that 42 units of anything have been counted. In an identification system, the leading zero may be part of the exact code. Treating it as a quantity and dropping the zero could alter the identifier.

**38. Digits in 100,000,000**

There is one non-zero digit followed by eight zeros, so the numeral has nine digits. The 1 is in the hundred-millions place and contributes:

\[
1\times100,000,000=100,000,000.
\]

**39. A 1 in the thousands place**

A 1 in the thousands place and zeros elsewhere represents:

\[
1\times1,000=1,000.
\]

This is 1,000 times the value of one.

**40. Construct a seven-digit numeral**

One example is \(1,203,456\). Read its places from left to right: millions 1, hundred-thousands 2, ten-thousands 0, thousands 3, hundreds 4, tens 5, ones 6. The zero is therefore in the ten-thousands place, and every other digit is non-zero.

## G. Positional notation in other bases

**41. Convert \(324_5\) to decimal**

The places are \(5^2,5^1,5^0\):

\[
\begin{aligned}
324_5&=3\times5^2+2\times5^1+4\times5^0\\
&=3\times25+2\times5+4\times1\\
&=75+10+4\\
&=89.
\end{aligned}
\]

**42. Convert \(302_4\) to decimal**

\[
\begin{aligned}
302_4&=3\times4^2+0\times4^1+2\times4^0\\
&=3\times16+0+2\\
&=50.
\end{aligned}
\]

**43. Convert 73 to base five**

Divide repeatedly by 5:

\[
73=5\times14+3,
\]
\[
14=5\times2+4,
\]
\[
2=5\times0+2.
\]

Read the remainders from bottom to top: \(243_5\).

Check:

\[
243_5=2\times25+4\times5+3=50+20+3=73.
\]

**44. Convert 100 to binary**

Express 100 as a sum of powers of two:

\[
100=64+32+4=1\times64+1\times32+0\times16+0\times8+1\times4+0\times2+0.
\]

The corresponding binary digits are 1, 1, 0, 0, 1, 0, 0:

\[
100_{10}=1100100_2.
\]

**45. Is \(507_8\) valid?**

Yes. Base eight uses digits 0 through 7, so 5, 0 and 7 are all permitted.

\[
507_8=5\times8^2+0\times8+7
=5\times64+7
=320+7
=327.
\]

**46. Is \(128_8\) valid?**

No. Base eight permits only the digits 0, 1, 2, 3, 4, 5, 6 and 7. The digit 8 is outside that set, so **128** is not a valid standard base-eight numeral.

**47. Convert \(132_4\) to decimal**

\[
\begin{aligned}
132_4&=1\times4^2+3\times4^1+2\times4^0\\
&=16+12+2\\
&=30.
\end{aligned}
\]

**48. Convert \(1200_3\) to decimal**

\[
\begin{aligned}
1200_3
&=1\times3^3+2\times3^2+0\times3+0\\
&=27+18\\
&=45.
\end{aligned}
\]

**49. Compare the binary numerals**

\[
111_2=1\times4+1\times2+1=7,
\]

\[
100_2=1\times4+0\times2+0=4.
\]

Since \(7>4\), we have:

\[
111_2>100_2.
\]

**50. Value of \(1000_5\)**

The places from right to left are \(5^0,5^1,5^2,5^3\). The leading 1 occupies the \(5^3\) place:

\[
1000_5=1\times5^3=125.
\]

**51. Digits in base seven**

Base seven has seven digit symbols, beginning with zero:

\[
0,1,2,3,4,5,6.
\]

Six is valid because it is one less than the base. Seven is not valid because a digit must be smaller than the base.

**52. Convert 42 to base three**

Repeated division gives:

\[
42=3\times14+0,
\]
\[
14=3\times4+2,
\]
\[
4=3\times1+1,
\]
\[
1=3\times0+1.
\]

Read the remainders upwards: \(1120_3\).

Check:

\[
1120_3=1\times27+1\times9+2\times3=27+9+6=42.
\]

## H. Reasoning, error diagnosis and creation

**53. Why 7, 70 and 700 differ**

In **7**, the digit 7 is in the ones place and contributes 7. In **70**, it is in the tens place and contributes 70. In **700**, it is in the hundreds place and contributes 700. Each move to the left multiplies the contribution by 10.

**54. Moving one place to the left**

Suppose a digit \(d\) occupies the \(10^k\) place. Its contribution is \(d\times10^k\). One place to the left, its contribution is \(d\times10^{k+1}\). The ratio of the new contribution to the old one is:

\[
\frac{d\times10^{k+1}}{d\times10^k}=10
\]

for non-zero \(d\). Therefore the contribution becomes ten times as large.

**55. Seven digits, digit sum 21 and exactly one zero**

One example is \(1,234,056\). It has seven digits and exactly one zero. Its digit sum is:

\[
1+2+3+4+0+5+6=21.
\]

It satisfies both conditions. Many other answers are possible.

**56. Same digit sum, different values**

Consider \(1,234,560\) and \(6,543,210\). Both use the digits 0, 1, 2, 3, 4, 5 and 6, so both have digit sum:

\[
0+1+2+3+4+5+6=21.
\]

But their place-value contributions differ because the digits occupy different positions. Their values are therefore different. A digit sum alone cannot determine a whole number.

**57. Correct the expanded form**

The learner has assigned the 5 to the hundreds place, but in \(405,007\) it is in the thousands place. The correct expansion is:

\[
405,007=4\times100,000+0\times10,000+5\times1,000+7.
\]

Omitting zero terms:

\[
405,007=400,000+5,000+7.
\]

**58. A measurement of 1,250 litres**

The numerical value expands as:

\[
1,250=1,000+200+50.
\]

The word “litres” supplies the unit of volume. The complete measurement is \(1,250\) litres, not just the abstract number 1,250.

**59. Smallest six-digit number ending in 5**

The final digit is fixed at 5. The first digit cannot be zero because the result must be a six-digit number. To make the number as small as possible, put the smallest available non-zero digit, 2, first. Then arrange the remaining available digits in ascending order: 0, 3, 4, 6. This gives:

\[
203,465.
\]

The constructed numeral is the smallest possible because its first digit is the smallest allowed non-zero digit, and each later position receives the smallest remaining digit consistent with the fixed final 5. The required number is:

\[
\boxed{203,465}.
\]

It ends in 5, as required.

**60. Express decimal 100 in another base**

Answers vary because the base may be chosen from 2 to 10. One example uses base five:

\[
100_{10}=4\times25=4\times5^2=400_5.
\]

The base-five numeral \(400_5\) means four twenty-fives, zero fives and zero ones. Another valid answer is \(10201_3\), because:

\[
10201_3=1\times81+0\times27+2\times9+0\times3+1=100.
\]

The important check is that the positional expansion equals 100 in decimal.

---

## End-of-chapter self-check

Before proceeding, try to explain these ideas without looking back:

1. Why can the same digit contribute different values?
2. Why is zero necessary in a numeral such as 305?
3. Why can **0042** equal 42 in arithmetic but remain a distinct identifier?
4. How would you prove that a base-five numeral is valid?
5. How can you check a conversion from decimal to another base?

If you can explain these points and solve unfamiliar variations—not only repeat the examples—you are ready to build on this chapter in the study of arithmetic operations.
