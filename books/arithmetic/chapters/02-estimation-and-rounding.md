# Chapter 2 — Estimation, rounding and numerical reasonableness

## What this chapter is about

A calculation can be exact and still be the wrong tool for a decision. Sometimes we need a precise result; at other times we need a reliable approximation quickly. A shopper may want to know whether a basket will cost about 2,000 rupees. An engineer may need an early estimate of a material requirement. A scientist may want to check whether a computed result is in a plausible range before trusting it.

Estimation is not careless guessing. A good estimate is an informed approximation made for a stated purpose. Rounding is one way to produce such an approximation, but it is not the only one.

This chapter develops three connected abilities:

1. round a whole number to a chosen place;
2. estimate quantities and calculations at a useful level of precision;
3. use estimates to judge whether an exact answer is plausible.

The key question is not simply “How do I round this number?” It is “How much precision does this situation actually require?”

## Learning outcomes

By the end of this chapter, you should be able to:

- distinguish an exact value from an estimate;
- round positive whole numbers to a specified place;
- handle halfway cases according to the convention stated here;
- manage carrying when rounding changes a run of 9s;
- choose a useful degree of precision for an estimate;
- estimate sums and differences using rounded or compatible numbers;
- use ranges to describe what a rounded value tells us;
- explain why rounding intermediate values can change a later result;
- use estimates to detect impossible or unreasonable answers;
- distinguish precision in notation from accuracy in the underlying information.

---

## 1. Exact values and estimates

### 1.1 What does “exact” mean?

An exact value is the value being specified without approximation.

For example, if a box contains exactly 24 identical pencils, the count is 24. It is not approximately 24. If a person has counted 24 pencils correctly, writing 24.0 or 24.000 does not make the count more exact; it changes the way the value is written.

An **estimate** is a value chosen to be close enough for a purpose, without claiming that it is the exact value.

For example:

\[
1,987\approx2,000.
\]

The symbol \(\approx\) means “is approximately equal to”. It does not mean exact equality.

The estimate 2,000 may be entirely adequate when describing a crowd as “about two thousand people”. It would not be adequate as the exact count in a record that requires every person to be accounted for.

### 1.2 An estimate must have a purpose

A good estimate depends on what the answer will be used for.

Imagine that a journey is 19,460 metres long.

- For a rough description, “about 20 kilometres” may be useful.
- For a route sign, “about 19.5 kilometres” may be more informative.
- For setting out a precise engineering measurement, rounding to the nearest kilometre would be far too coarse.

The number has not changed. The required precision has.

Before rounding, ask:

1. What decision will this number support?
2. How large an error would matter?
3. Which place value is useful for this decision?
4. Is the original value exact, measured or already estimated?

### 1.3 Estimates are not failed exact answers

An estimate is successful when it is close enough for its intended use and when its limitations are understood.

If a result is stated as “about 50,000”, the reader should not interpret it as exactly 50,000. A responsible writer makes the approximate nature clear through words such as “about”, “roughly” or “approximately”, or through the symbol \(\approx\).

Do not quietly replace an exact value with a rounded one when the distinction matters.

---

## 2. Rounding whole numbers

Rounding replaces a number with a nearby number that is easier to work with or communicate.

### 2.1 The nearest-ten example

Consider 347. The nearest multiples of ten are 340 and 350.

347 is 7 away from 340 and 3 away from 350. Therefore it is closer to 350:

\[
347\approx350\quad\text{to the nearest ten}.
\]

Now consider 342. It is 2 away from 340 and 8 away from 350, so:

\[
342\approx340\quad\text{to the nearest ten}.
\]

The phrase “to the nearest ten” tells us which multiples are being considered. Without a specified place, the instruction “round 347” is incomplete.

### 2.2 The digit immediately to the right

To round a positive whole number to a specified place:

1. Find the place to which you are rounding.
2. Look at the digit immediately to its right.
3. If that digit is 0, 1, 2, 3 or 4, keep the rounding-place digit unchanged.
4. If that digit is 5, 6, 7, 8 or 9, increase the rounding-place digit by 1.
5. Replace every digit to the right of the rounding place with zero.

Examples:

- \(6,842\) to the nearest hundred: the hundreds digit is 8 and the tens digit is 4, so the answer is \(6,800\).
- \(6,872\) to the nearest hundred: the tens digit is 7, so the hundreds digit increases from 8 to 9; the answer is \(6,900\).
- \(6,872\) to the nearest thousand: the hundreds digit is 8, so the thousands digit increases from 6 to 7; the answer is \(7,000\).

The digit you inspect is the one immediately to the right of the chosen place. Do not look at the final digit automatically.

### 2.3 The halfway case and the convention used here

Sometimes a number is exactly halfway between two possible rounded values.

For example, 1,250 is exactly halfway between 1,200 and 1,300 when rounding to the nearest hundred.

There are several conventions for handling exact halfway cases. In this book, for positive whole numbers, we use **round half up**: an exact halfway value is rounded to the greater of the two neighbouring multiples.

Therefore:

\[
1,250\approx1,300\quad\text{to the nearest hundred}.
\]

This is a convention, not a law of nature. Some software and statistical settings use other rules, such as round half to even. When a calculation depends on a rounding rule, state the rule rather than assuming it.

### 2.4 When rounding causes a carry

Rounding can increase a digit from 9 to 10. A single digit cannot be written as 10 in one place, so the increase carries into the place to its left.

For example, round 995 to the nearest ten.

- The tens digit is 9.
- The ones digit is 5, so we round up.
- Increasing 9 tens by one ten gives 10 tens, which is 100.

Thus:

\[
995\approx1,000\quad\text{to the nearest ten}.
\]

Another example:

\[
9,950\approx10,000\quad\text{to the nearest hundred}.
\]

The answer may have more digits than the original number. That is not an error; it is the correct consequence of crossing a place-value boundary.

### 2.5 Rounding to a larger place

The same method works at any whole-number place.

For \(876,543\):

| Rounding place | Digit examined | Rounded value |
|---|---:|---:|
| Nearest ten | 3 | 876,540 |
| Nearest hundred | 4 | 876,500 |
| Nearest thousand | 5 | 877,000 |
| Nearest ten-thousand | 6 | 880,000 |
| Nearest hundred-thousand | 7 | 900,000 |

Each row answers a different question. The rounded value changes because the required scale changes.

---

## 3. Choosing the degree of precision

### 3.1 More digits do not automatically mean more useful information

Suppose a city has an estimated population of 1,247,300. If the source data are uncertain by tens of thousands, reporting the estimate as 1,247,300 may suggest more certainty than the evidence supports.

A rounded statement such as “about 1.25 million” may communicate the information more honestly.

But if a warehouse has exactly 1,247,300 items recorded in a verified stock count, rounding may conceal information that matters.

The right precision depends on the quality of the underlying data and the decision being made.

### 3.2 Rounding for a quick estimate

Suppose you want to estimate:

\[
4,372+1,619.
\]

To the nearest hundred:

\[
4,372\approx4,400,\qquad
1,619\approx1,600.
\]

Then:

\[
4,400+1,600=6,000.
\]

The exact sum is 5,991, so 6,000 is a close estimate.

The estimate helps you understand the scale of the answer before or after an exact calculation.

### 3.3 Front-end estimation

A quick rough estimate can be made by keeping only the leading place-value parts.

For example:

\[
4,372+1,619
\]

can be estimated roughly as:

\[
4,000+1,000=5,000.
\]

This is less accurate than rounding to the nearest hundred, but it is fast and still indicates that an answer near 6,000 is plausible while an answer near 60,000 is not.

Front-end estimation is useful when only the broad scale matters. It should not be presented as a precise estimate.

### 3.4 Compatible numbers

Sometimes the best estimate comes from choosing nearby numbers that make the calculation easier.

For example, to estimate:

\[
598+203+99,
\]

we can use:

\[
600+200+100=900.
\]

These are compatible numbers: they are close to the originals and easy to combine.

For a later division example, \(598\div29\) can be estimated by \(600\div30=20\). The second calculation is easier while preserving the approximate scale. Division methods are developed in a later chapter; here the point is the choice of nearby values.

### 3.5 Do not round more than the purpose requires

Suppose a shop bill contains items costing 498, 503 and 1,008 currency units.

- Rounding each to the nearest hundred gives 500, 500 and 1,000, for an estimated total of 2,000.
- The exact total is 2,009.

That is a useful estimate for a quick mental check. It is not the amount that should be charged when the exact prices are available.

Rounding is a tool for thought, not permission to ignore exact information.

---

## 4. Estimating sums and differences

### 4.1 Estimate a sum

A practical method is to round each number to the same useful place, then add.

Example:

\[
8,951+2,067.
\]

To the nearest thousand:

\[
8,951\approx9,000,\qquad2,067\approx2,000.
\]

So:

\[
8,951+2,067\approx11,000.
\]

The exact sum is 11,018.

This estimate is good enough to check whether a calculated result is in the correct range.

### 4.2 Estimate a difference

Example:

\[
6,203-2,088.
\]

To the nearest hundred:

\[
6,203\approx6,200,\qquad2,088\approx2,100.
\]

Therefore:

\[
6,203-2,088\approx6,200-2,100=4,100.
\]

The exact difference is 4,115. The estimate is close and gives a quick check on the result's scale.

### 4.3 The danger of rounding too coarsely

Suppose a measurement is 1,499 units and another is 1,501 units. Rounding both to the nearest thousand gives 1,000 and 2,000, making them appear much farther apart than they really are.

A rough estimate can hide a small difference. When the difference itself matters, use a finer rounding place or calculate exactly.

### 4.4 Rounding intermediate values

Rounding each part of a calculation and then combining the rounded parts can produce a noticeably different result from calculating exactly and rounding only at the end.

Consider:

\[
1,449+1,449=2,898.
\]

If each addend is rounded to the nearest thousand first:

\[
1,000+1,000=2,000.
\]

But if the exact sum is calculated first and then rounded to the nearest thousand:

\[
2,898\approx3,000.
\]

The two rounded procedures give different values.

When exact data are available and an exact answer is required, keep the exact values through the calculation and round only the final result. Round intermediate values only when you are deliberately estimating, or when the method requires a stated approximation.

---

## 5. Rounding tells us a range

A rounded result does not usually identify one exact original number. It tells us that the original value lies within an interval.

### 5.1 Nearest ten

Under the half-up convention, all whole numbers from 245 through 254 round to 250 to the nearest ten.

- 245 is halfway between 240 and 250, so it rounds to 250.
- 254 is closer to 250 than to 260.
- 255 is halfway between 250 and 260, so it rounds to 260.

For a real-valued measurement, the interval is:

\[
245\leq x<255.
\]

For an integer, the possible values are:

\[
245,246,\ldots,254.
\]

### 5.2 Nearest hundred

A value rounds to 3,200 to the nearest hundred when:

\[
3,150\leq x<3,250.
\]

The lower boundary is included because 3,150 is halfway between 3,100 and 3,200 and rounds up to 3,200. The upper boundary is excluded because 3,250 rounds up to 3,300.

This interval is sometimes called the **rounding interval** for 3,200.

### 5.3 Why the endpoints matter

The interval depends on the tie-breaking rule. Under the half-up convention used here, the lower midpoint rounds into the target value and the upper midpoint rounds to the next value.

If a different rounding convention is being used, boundary details may change. This is another reason to state the convention.

### 5.4 A rounded measurement is not an exact measurement

If a length is reported as 2,400 millimetres to the nearest 100 millimetres, the original measured value could lie anywhere from 2,350 millimetres up to, but not including, 2,450 millimetres under the convention used here.

The rounded report is useful, but it does not tell us the exact original measurement.

---

## 6. Estimation as a test of reasonableness

### 6.1 Check the scale before trusting a result

Suppose someone calculates that a journey of about 20 kilometres takes 3 minutes at ordinary road speeds. Even before doing a detailed speed calculation, the result should raise questions. The scale is not plausible for normal travel.

Estimation lets us challenge a result without needing to know its exact value in advance.

### 6.2 Check the direction of change

If a positive amount is added to another positive amount, the total must be larger than either addend. If a smaller positive amount is subtracted from a larger one, the difference must be smaller than the starting amount.

These simple relationships are useful checks. A computed result that violates them may contain an error.

### 6.3 Check units as well as numbers

A numerical estimate can look reasonable while the units are wrong.

For example, confusing 2,000 metres with 2,000 kilometres produces a factor-of-one-thousand error. A useful estimate therefore includes:

- a plausible number;
- a correct unit;
- a scale appropriate to the situation.

### 6.4 Estimates do not prove exactness

An answer that agrees with an estimate is not automatically correct. Two errors can produce a plausible-looking result, and a rough estimate may be too coarse to expose a small error.

Use estimates as one check among several. Exact calculation, inverse operations, definitions and units may provide additional checks.

---

## 7. Common rounding and estimation errors

| Error | Why it is a problem | Better approach |
|---|---|---|
| Rounding without naming the place | Different rounding places produce different answers. | State “nearest ten”, “nearest hundred”, and so on. |
| Looking at the wrong digit | The rounding decision is determined by the digit immediately to the right of the target place. | Mark the target place and inspect the next digit. |
| Forgetting a carry | Rounding 995 to the nearest ten gives 1,000, not 990. | Allow the increase to pass through consecutive 9s. |
| Treating an estimate as exact | It hides the information lost in rounding. | Use \(\approx\) or words such as “about”. |
| Rounding every intermediate result | Small changes can accumulate or alter later rounding. | Retain exact values until the end when exactness is required. |
| Using an estimate that is too coarse | It may hide a difference that matters. | Choose a finer place value for sensitive decisions. |
| Ignoring uncertainty in the original data | Extra written digits do not create extra evidence. | Match the reported precision to the data quality. |
| Forgetting units | The number may be on the wrong scale or describe the wrong quantity. | Carry units through the interpretation. |

---

## 8. A practical decision process

When you need an estimate, use this sequence:

1. **Understand the quantity.** What is being counted or measured? What unit is involved?
2. **Understand the decision.** What level of error would matter?
3. **Choose the scale.** Nearest 10, 100, 1,000, or a more suitable value?
4. **Estimate.** Use rounding, front-end estimation or compatible numbers.
5. **Check the range.** Is the result plausible?
6. **Communicate honestly.** Make clear that the result is approximate.
7. **Calculate exactly when required.** An estimate does not replace an exact calculation where exactness matters.

The most important step is choosing the scale. Rounding to the nearest million is not “better” than rounding to the nearest hundred. It is simply coarser. The appropriate choice depends on the task.

---

## 9. Chapter summary

- An exact value and an estimate make different claims.
- An estimate is useful when it is close enough for a stated purpose.
- To round a positive whole number, inspect the digit immediately to the right of the target place.
- This book uses round half up for positive whole-number halfway cases.
- Carrying may change several digits, especially when the target digit is 9.
- Rounding to different places produces different levels of precision.
- Compatible numbers and front-end estimation can make calculations easier.
- A rounded value represents a range of possible original values.
- Rounding intermediate values can change a later result; retain exact values when an exact answer is required.
- Estimates help test reasonableness, but they do not prove that an exact calculation is correct.
- Units and the quality of the underlying data matter as much as the displayed digits.

---

# End-of-Chapter Problems

Attempt the complete problem set before reading the Hints, Answer Key or Full Solutions. Unless a question says otherwise, use the **round half up** convention for positive whole-number halfway cases.

## A. Understanding estimates

**1.** Explain the difference between an exact value and an estimate. Give one example of each.

**2.** A learner writes \(398+205+102\approx700\). Is 700 an exact sum or an estimate? Find the exact sum and explain why the approximation is reasonable.

**3.** Under the convention used in this book, round 1,250 to the nearest hundred. Explain the halfway decision.

**4.** Explain why rounding 999 to the nearest thousand gives 1,000 even though 999 has only three digits.

**5.** Would you report the price of a pen to the nearest thousand currency units? Would you report the approximate population of a large city to the nearest person when the source is a rough estimate? Explain the role of purpose and data quality.

**6.** Give an example of a calculation in which rounding an intermediate value could cause a misleading final result. Explain how to avoid the problem.

**7.** Round 6,840 to (a) the nearest hundred and (b) the nearest thousand.

**8.** Construct a positive whole number that rounds to 500 to the nearest hundred. Give one possible answer and explain it.

## B. Rounding to tens, hundreds and thousands

**9.** Round 347 to the nearest ten.

**10.** Round 342 to the nearest ten.

**11.** Round 995 to the nearest ten.

**12.** Round 10,049 to the nearest hundred.

**13.** Round 10,050 to the nearest hundred.

**14.** Round 9,950 to the nearest hundred.

**15.** Round 6,499 to the nearest thousand.

**16.** Round 3,786 to the nearest thousand.

**17.** Round 15,499 to the nearest thousand.

**18.** Round 15,500 to the nearest thousand.

## C. Rounding larger numbers

**19.** Round 984,650 to the nearest ten-thousand.

**20.** Round 987,650 to the nearest ten-thousand.

**21.** Round 1,995,000 to the nearest million.

**22.** Round 8,765,432 to the nearest hundred-thousand.

**23.** Estimate \(4,372+1,619\) by rounding each number to the nearest hundred. Then calculate the exact sum and compare.

**24.** Estimate \(8,951+2,067\) by rounding each number to the nearest thousand. Then calculate the exact sum.

**25.** Estimate \(19,840+30,260\) by rounding each number to the nearest ten-thousand. Then calculate the exact sum.

**26.** Estimate \(6,203-2,088\) by rounding each number to the nearest hundred. Then calculate the exact difference.

**27.** Estimate \(9,876-4,213\) by rounding each number to the nearest thousand. Then calculate the exact difference.

**28.** Estimate \(398+205+102\) by rounding each number to the nearest hundred. Compare the estimate with the exact total.

**29.** Estimate \(19,990+10,040\) by rounding each number to the nearest ten-thousand. Then calculate the exact sum.

**30.** Estimate \(6,840+3,160\) by rounding each number to the nearest thousand. Then calculate the exact sum.

## D. Choosing and applying a rounding place

**31.** A report gives a population estimate of 48,900. Round it to the nearest thousand.

**32.** A hiking route is 19,499 metres long. Round the distance to the nearest thousand metres.

**33.** Round 1,237,456 to the nearest hundred-thousand.

**34.** Round 1,250,000 to the nearest hundred-thousand.

**35.** Round 999,499 to the nearest thousand.

**36.** Round 999,500 to the nearest thousand.

**37.** Round 849,999 to the nearest hundred-thousand.

**38.** Round 850,000 to the nearest hundred-thousand.

**39.** Round 5,555,555 to the nearest million.

**40.** Round 4,499,999 to the nearest million.

## E. Rounding intervals and boundaries

**41.** Round 4,999 to the nearest thousand.

**42.** Round 1,004,999 to the nearest million.

**43.** Round 1,500,000 to the nearest million.

**44.** Round 75,000 to the nearest ten-thousand.

**45.** A measured quantity is reported as 2,400 when rounded to the nearest 100. Under the convention used here, what interval could contain the original value?

**46.** A whole number rounds to 250 to the nearest ten. List all possible integer values.

**47.** A positive measured quantity rounds to 3,000 to the nearest thousand. Give the interval of possible original values under the convention used here.

**48.** Round 6,450 to the nearest hundred.

## F. Errors and reasoning

**49.** A learner rounds 1,249 to the nearest hundred and obtains 1,300 because the final digit is 9. Identify the error and give the correct result.

**50.** A learner rounds 1,250 to the nearest hundred and obtains 1,200 because the final digit is 0. Identify the error and give the correct result.

**51.** Round 1,249 first to the nearest ten and then round that result to the nearest hundred. Compare this with rounding 1,249 directly to the nearest hundred. Explain why the two procedures differ.

**52.** A positive whole number rounds to 2,000 to the nearest thousand. Give the smallest and largest possible integer values.

**53.** Calculate \(1,449+1,449\) exactly. Then (a) round each addend to the nearest thousand before adding and (b) round the exact sum to the nearest thousand. Explain the difference.

**54.** Someone obtains an answer of 48,700 for a calculation whose inputs are approximately 4,900 and 5,100 being added. Use an estimate to decide whether 48,700 is plausible. Explain.

**55.** A city population is reported as approximately 1,250,000, but the underlying source is a rough estimate. Explain why reporting all seven significant-looking digits may create a misleading impression of certainty. Suggest a more honest way to communicate it.

**56.** A whole number rounds to 3,200 to the nearest hundred. Give the interval of possible integer values.

## G. Applications and independent judgement

**57.** A receipt contains three items costing 498, 503 and 1,008 currency units. Estimate the total by rounding each price to the nearest hundred. Find the exact total and the difference between the estimate and exact total.

**58.** Two route sections are 1,980 metres and 2,120 metres. Estimate their combined length by rounding each to the nearest hundred metres. Calculate the exact combined length.

**59.** A hiking route is measured as 12,049 metres. For a general sign giving distance in whole kilometres, round the route to the nearest kilometre. Explain why that rounded value would be unsuitable for setting out a precise construction measurement.

**60.** Create your own real or realistic estimation problem. State the exact values, choose a rounding place that suits the purpose, show the estimate, calculate the exact result and explain why your chosen precision is reasonable.

---

# Hints

1. An exact value makes a precise claim; an estimate makes a claim of closeness for a purpose.
2. Add the three values exactly, then compare with 700.
3. Identify the two neighbouring hundreds. The number is exactly halfway.
4. Compare 999 with 1,000; the nearest thousand is the only relevant choice at this scale.
5. Think about how much a rounding error would matter and how uncertain the original data are.
6. Try an addition in which both addends are close to a rounding boundary.
7. For nearest hundred inspect the tens digit; for nearest thousand inspect the hundreds digit.
8. Any number from 450 through 549 rounds to 500 under the stated convention.
9. Inspect the ones digit.
10. Inspect the ones digit.
11. Rounding up from 99 tens creates a carry into the hundreds place.
12. Inspect the tens digit.
13. This is an exact halfway case under the stated convention.
14. Rounding 9 hundreds up creates a carry into the thousands place.
15. Inspect the hundreds digit.
16. Inspect the hundreds digit.
17. The hundreds digit is less than 5.
18. This is a halfway case between two thousands.
19. Inspect the thousands digit.
20. Inspect the thousands digit.
21. Look at the hundred-thousands digit to decide whether to round 1 million up.
22. Inspect the ten-thousands digit.
23. Round 4,372 and 1,619 separately, then add.
24. Round to 9,000 and 2,000, then add.
25. Round to 20,000 and 30,000, then add.
26. Round both values to hundreds before subtracting.
27. Round to 10,000 and 4,000.
28. Round each addend to the nearest hundred.
29. Round each value separately to the nearest ten-thousand.
30. Round to 7,000 and 3,000.
31. Identify the thousands digit and inspect the hundreds digit.
32. Round the thousands place by inspecting the hundreds digit.
33. Find the hundred-thousands digit and inspect the ten-thousands digit.
34. This is a halfway case at the hundred-thousands scale.
35. Inspect the hundreds digit when rounding to thousands.
36. This is a halfway case at the thousands scale.
37. Inspect the ten-thousands digit.
38. The number is halfway between 800,000 and 900,000.
39. Inspect the hundred-thousands digit.
40. Inspect the hundred-thousands digit.
41. The hundreds digit decides whether 4,999 rounds up to 5,000.
42. Inspect the hundred-thousands digit.
43. One million and two million are equally distant.
44. 75,000 is halfway between 70,000 and 80,000.
45. Find the lower and upper midpoints around 2,400.
46. Values halfway at 245 round up to 250; values at 255 round up to 260.
47. Find the two halfway points around 3,000.
48. The tens digit is 5, so this is a halfway case.
49. To round to hundreds, inspect the tens digit, not the ones digit.
50. The tens digit is 5, so use the stated halfway rule.
51. Compare the result after two successive rounding steps with a direct rounding.
52. Find the midpoint between 1,000 and 2,000 and between 2,000 and 3,000.
53. Keep the exact sum for one method; round the addends first for the other.
54. Add the approximate inputs mentally. Compare the order of magnitude.
55. Match the displayed precision to the uncertainty in the source.
56. Use the midpoints between 3,100, 3,200 and 3,300.
57. Round each price to the nearest hundred; then find the exact sum.
58. Round each distance to hundreds, then add the exact distances.
59. One kilometre is 1,000 metres. Think about whether a 1,000-metre rounding interval is acceptable for construction.
60. Select values that suit your situation. State why the chosen rounding place is useful.

---

# Answer Key

1. An exact value is specified precisely; an estimate is a nearby value chosen for a purpose. Example exact: 24 objects counted. Example estimate: approximately 20 objects.
2. The exact sum is 705. The value 700 is an estimate, 5 less than the exact sum.
3. \(1,250\approx1,300\) to the nearest hundred under round half up.
4. 999 is 1 away from 1,000 and 999 away from 0; to the nearest thousand it is 1,000.
5. No to both as stated: a pen price usually needs much finer precision than a thousand units, while a rough city estimate should not imply an exact count to the nearest person. Precision should suit the decision and data.
6. Answers vary. Example: \(1,449+1,449\). Rounding each to 1,000 gives 2,000, while the exact sum 2,898 rounds to 3,000. Keep exact values until the end when exactness is required.
7. (a) 6,800; (b) 7,000.
8. Example: 487 rounds to 500 to the nearest hundred.
9. 350.
10. 340.
11. 1,000.
12. 10,000.
13. 10,100.
14. 10,000.
15. 6,000.
16. 4,000.
17. 15,000.
18. 16,000.
19. 980,000.
20. 990,000.
21. 2,000,000.
22. 8,800,000.
23. Estimate 6,000; exact sum 5,991.
24. Estimate 11,000; exact sum 11,018.
25. Estimate 50,000; exact sum 50,100.
26. Estimate 4,100; exact difference 4,115.
27. Estimate 6,000; exact difference 5,663.
28. Estimate 700; exact total 705.
29. Estimate 30,000; exact sum 30,030.
30. Estimate 10,000; exact sum 10,000.
31. 49,000.
32. 19,000 metres.
33. 1,200,000.
34. 1,300,000.
35. 999,000.
36. 1,000,000.
37. 800,000.
38. 900,000.
39. 6,000,000.
40. 4,000,000.
41. 5,000.
42. 1,000,000.
43. 2,000,000.
44. 80,000.
45. \(2,350\leq x<2,450\).
46. 245, 246, 247, 248, 249, 250, 251, 252, 253 and 254.
47. \(2,500\leq x<3,500\).
48. 6,500.
49. The tens digit is 4, so the correct result is 1,200.
50. The tens digit is 5, so it is a halfway case and rounds up to 1,300.
51. First to nearest ten: 1,250; then to nearest hundred: 1,300. Directly to nearest hundred: 1,200.
52. Smallest 1,500; largest 2,499.
53. Exact sum 2,898. Rounding the addends first gives 2,000. Rounding the exact sum gives 3,000.
54. It is not plausible. The estimate is \(4,900+5,100=10,000\), not near 48,700.
55. The source is uncertain, so the detailed digits imply unsupported precision. “About 1.25 million” or “roughly 1.3 million”, depending on uncertainty, is more honest.
56. \(3,150\leq x<3,250\); for integers, 3,150 through 3,249.
57. Estimate 2,000; exact total 2,009; the estimate is 9 less.
58. Estimate \(2,000+2,100=4,100\) metres; exact total 4,100 metres.
59. \(12,049\) metres rounds to 12 kilometres. It is too coarse for precise construction because it suppresses almost 49 metres of information.
60. Answers vary. A complete response states the exact inputs, the purpose, the rounding place, the estimate, the exact result and why the precision is reasonable.

---

# Full Solutions

## A. Understanding estimates

**1. Exact value and estimate**

An exact value states the value without approximation. For example, if 24 objects have been counted correctly, the exact count is 24. An estimate is a nearby value chosen because it is useful for a purpose. For example, describing a crowd as “about 20 people” may be appropriate when an exact count is not needed or not available. An estimate should not be presented as an exact result.

**2. Exact sum and estimate**

Calculate the sum:

\[
398+205+102=603+102=705.
\]

The exact sum is 705. The value 700 is an estimate that is 5 below the exact sum. It is reasonable as a rough estimate because 705 is close to 700.

**3. Round 1,250 to the nearest hundred**

The two neighbouring hundreds are 1,200 and 1,300. The number 1,250 is exactly halfway between them. This book uses round half up for positive whole numbers, so the halfway value is rounded to the greater hundred:

\[
1,250\approx1,300.
\]

**4. Round 999 to the nearest thousand**

The nearest multiples of one thousand include 0, 1,000 and 2,000. The distance from 999 to 1,000 is 1, while the distance to 0 is 999. Therefore the nearest thousand is 1,000. The number of digits in the original numeral does not limit the number of digits in the rounded result.

**5. Choose precision for the purpose**

A pen price would usually need precision at the currency unit or smaller denomination actually used in the transaction. Rounding it to the nearest thousand could erase nearly all useful price information.

A rough population estimate should not be reported to the nearest person unless the underlying data justify that precision. “Approximately 1.25 million” may communicate the estimate more honestly. The number of displayed digits should not imply certainty that the source does not possess.

**6. Rounding an intermediate value**

One example is:

\[
1,449+1,449.
\]

If each addend is rounded to the nearest thousand first, each becomes 1,000 and the estimated sum is 2,000. The exact sum is 2,898, which rounds to 3,000 to the nearest thousand. To avoid changing an exact result, retain exact values during the calculation and round only the final result. If the goal is an estimate, clearly label the result as an estimate.

**7. Round 6,840**

(a) To the nearest hundred, inspect the tens digit, 4. It is less than 5, so keep the hundreds digit:

\[
6,840\approx6,800.
\]

(b) To the nearest thousand, inspect the hundreds digit, 8. It is at least 5, so increase the thousands digit:

\[
6,840\approx7,000.
\]

**8. A number that rounds to 500**

Any whole number from 450 through 549 rounds to 500 to the nearest hundred under the half-up rule. For example, 487 is 13 away from 500 and lies in this interval, so:

\[
487\approx500.
\]

## B. Rounding to tens, hundreds and thousands

**9. Round 347 to the nearest ten**

The target digit is 4 in the tens place. The digit to its right is 7, so round up:

\[
347\approx350.
\]

**10. Round 342 to the nearest ten**

The ones digit is 2, which is less than 5. Keep the tens digit and replace the ones digit with zero:

\[
342\approx340.
\]

**11. Round 995 to the nearest ten**

The ones digit is 5, so round up. The tens digit is already 9; increasing it produces a carry into the hundreds place:

\[
995\approx1,000.
\]

**12. Round 10,049 to the nearest hundred**

The hundreds digit is 0 and the tens digit is 4. Since 4 is less than 5, keep the hundreds digit:

\[
10,049\approx10,000.
\]

**13. Round 10,050 to the nearest hundred**

The tens digit is 5, so this is exactly halfway between 10,000 and 10,100. Under round half up:

\[
10,050\approx10,100.
\]

**14. Round 9,950 to the nearest hundred**

The tens digit is 5, so round up. Increasing the hundreds contribution from 900 by one hundred produces 1,000, so a carry passes into the thousands place:

\[
9,950\approx10,000.
\]

**15. Round 6,499 to the nearest thousand**

The target is the thousands place. The hundreds digit is 4, so the thousands digit stays 6:

\[
6,499\approx6,000.
\]

**16. Round 3,786 to the nearest thousand**

The hundreds digit is 7, so increase the thousands digit from 3 to 4:

\[
3,786\approx4,000.
\]

**17. Round 15,499 to the nearest thousand**

The hundreds digit is 4, which is less than 5. Keep the 5 in the thousands place:

\[
15,499\approx15,000.
\]

**18. Round 15,500 to the nearest thousand**

The hundreds digit is 5, so this is halfway between 15,000 and 16,000. Round half up gives:

\[
15,500\approx16,000.
\]

## C. Rounding larger numbers

**19. Round 984,650 to the nearest ten-thousand**

The ten-thousands digit is 8. The digit immediately to its right, in the thousands place, is 4. Since 4 is less than 5, keep the 8 and replace all later digits with zeros:

\[
984,650\approx980,000.
\]

**20. Round 987,650 to the nearest ten-thousand**

The digit to the right of the ten-thousands place is 7. Since 7 is at least 5, increase the ten-thousands digit:

\[
987,650\approx990,000.
\]

**21. Round 1,995,000 to the nearest million**

The hundred-thousands digit is 9, so the millions digit increases. This creates a carry:

\[
1,995,000\approx2,000,000.
\]

**22. Round 8,765,432 to the nearest hundred-thousand**

The hundred-thousands digit is 7. The ten-thousands digit immediately to its right is 6, so round up:

\[
8,765,432\approx8,800,000.
\]

**23. Estimate \(4,372+1,619\)**

To the nearest hundred:

\[
4,372\approx4,400,\qquad1,619\approx1,600.
\]

The estimated sum is:

\[
4,400+1,600=6,000.
\]

The exact sum is:

\[
4,372+1,619=5,991.
\]

The estimate is 9 greater than the exact sum, which is close for a nearest-hundred estimate.

**24. Estimate \(8,951+2,067\)**

To the nearest thousand:

\[
8,951\approx9,000,\qquad2,067\approx2,000.
\]

Estimated sum:

\[
9,000+2,000=11,000.
\]

Exact sum:

\[
8,951+2,067=11,018.
\]

The estimate is 18 less than the exact sum.

**25. Estimate \(19,840+30,260\)**

To the nearest ten-thousand:

\[
19,840\approx20,000,\qquad30,260\approx30,000.
\]

Estimated sum:

\[
20,000+30,000=50,000.
\]

Exact sum:

\[
19,840+30,260=50,100.
\]

The estimate is 100 less than the exact sum.

**26. Estimate \(6,203-2,088\)**

Round each value to the nearest hundred:

\[
6,203\approx6,200,\qquad2,088\approx2,100.
\]

Estimated difference:

\[
6,200-2,100=4,100.
\]

Exact difference:

\[
6,203-2,088=4,115.
\]

The estimate is 15 less than the exact difference.

**27. Estimate \(9,876-4,213\)**

To the nearest thousand:

\[
9,876\approx10,000,\qquad4,213\approx4,000.
\]

Estimated difference:

\[
10,000-4,000=6,000.
\]

Exact difference:

\[
9,876-4,213=5,663.
\]

The estimate is 337 greater than the exact difference. This is a rougher estimate because the values were rounded to thousands.

**28. Estimate \(398+205+102\)**

To the nearest hundred:

\[
398\approx400,\quad205\approx200,\quad102\approx100.
\]

The estimate is:

\[
400+200+100=700.
\]

The exact total is:

\[
398+205+102=603+102=705.
\]

The estimate is 5 less than the exact total.

**29. Estimate \(19,990+10,040\)**

To the nearest ten-thousand:

\[
19,990\approx20,000,\qquad10,040\approx10,000.
\]

Estimated sum:

\[
20,000+10,000=30,000.
\]

Exact sum:

\[
19,990+10,040=30,030.
\]

The estimate is 30 less than the exact sum.

**30. Estimate \(6,840+3,160\)**

To the nearest thousand:

\[
6,840\approx7,000,\qquad3,160\approx3,000.
\]

Estimated sum:

\[
7,000+3,000=10,000.
\]

The exact sum is also:

\[
6,840+3,160=10,000.
\]

In this example the estimate happens to match the exact result. That is possible, but it should not be assumed in every problem.

## D. Choosing and applying a rounding place

**31. Population of 48,900**

The hundreds digit is 9, so rounding to the nearest thousand increases the thousands digit:

\[
48,900\approx49,000.
\]

**32. Route distance of 19,499 metres**

The hundreds digit is 4. Therefore the thousands digit stays 9:

\[
19,499\text{ m}\approx19,000\text{ m}.
\]

**33. Round 1,237,456 to the nearest hundred-thousand**

The hundred-thousands digit is 2. The ten-thousands digit is 3, which is less than 5. Keep 2:

\[
1,237,456\approx1,200,000.
\]

**34. Round 1,250,000 to the nearest hundred-thousand**

The hundred-thousands digit is 2 and the ten-thousands digit is 5. This is exactly halfway between 1,200,000 and 1,300,000. Round half up:

\[
1,250,000\approx1,300,000.
\]

**35. Round 999,499 to the nearest thousand**

The hundreds digit is 4, so the thousands digit remains 9:

\[
999,499\approx999,000.
\]

**36. Round 999,500 to the nearest thousand**

The hundreds digit is 5, so round up. The run of 9s causes a carry into a new millions place:

\[
999,500\approx1,000,000.
\]

**37. Round 849,999 to the nearest hundred-thousand**

The hundred-thousands digit is 8. The ten-thousands digit is 4, so keep 8:

\[
849,999\approx800,000.
\]

**38. Round 850,000 to the nearest hundred-thousand**

The number is halfway between 800,000 and 900,000. Round half up gives:

\[
850,000\approx900,000.
\]

**39. Round 5,555,555 to the nearest million**

The millions digit is 5 and the hundred-thousands digit is 5. Round the millions digit up:

\[
5,555,555\approx6,000,000.
\]

**40. Round 4,499,999 to the nearest million**

The millions digit is 4 and the hundred-thousands digit is 4. Since 4 is less than 5, keep 4:

\[
4,499,999\approx4,000,000.
\]

## E. Rounding intervals and boundaries

**41. Round 4,999 to the nearest thousand**

The hundreds digit is 9, so round the thousands digit up:

\[
4,999\approx5,000.
\]

**42. Round 1,004,999 to the nearest million**

The hundred-thousands digit is 0, so the millions digit remains 1:

\[
1,004,999\approx1,000,000.
\]

**43. Round 1,500,000 to the nearest million**

The number is exactly halfway between 1,000,000 and 2,000,000. Under round half up:

\[
1,500,000\approx2,000,000.
\]

**44. Round 75,000 to the nearest ten-thousand**

The number is halfway between 70,000 and 80,000. The half-up rule selects the greater multiple:

\[
75,000\approx80,000.
\]

**45. Interval for a value rounded to 2,400**

The midpoint below 2,400 is 2,350. The midpoint above it is 2,450. Under round half up, 2,350 rounds to 2,400, while 2,450 rounds to 2,500. Therefore the original value lies in:

\[
2,350\leq x<2,450.
\]

**46. Integers rounding to 250 to the nearest ten**

The interval is:

\[
245\leq x<255.
\]

For whole-number values, the possibilities are:

\[
245,246,247,248,249,250,251,252,253,254.
\]

The value 255 is excluded because it rounds up to 260.

**47. Interval for a value rounded to 3,000**

The midpoint below is 2,500 and the midpoint above is 3,500. The lower midpoint rounds up to 3,000, but the upper midpoint rounds up to 4,000. Thus:

\[
2,500\leq x<3,500.
\]

**48. Round 6,450 to the nearest hundred**

The number is halfway between 6,400 and 6,500. Under round half up:

\[
6,450\approx6,500.
\]

## F. Errors and reasoning

**49. Rounding 1,249 to the nearest hundred**

The target place is hundreds, so inspect the tens digit, not the final ones digit. In 1,249 the tens digit is 4, which is less than 5. Therefore:

\[
1,249\approx1,200.
\]

The learner examined the wrong digit.

**50. Rounding 1,250 to the nearest hundred**

The tens digit is 5, so the value is exactly halfway between 1,200 and 1,300. The half-up rule rounds to the greater hundred:

\[
1,250\approx1,300.
\]

The final digit is irrelevant to this rounding decision.

**51. Successive rounding versus direct rounding**

First round 1,249 to the nearest ten. The ones digit is 9, so:

\[
1,249\approx1,250.
\]

Then round 1,250 to the nearest hundred. It is a halfway case, so it rounds up:

\[
1,250\approx1,300.
\]

But direct rounding of 1,249 to the nearest hundred examines its tens digit, 4, and gives:

\[
1,249\approx1,200.
\]

The procedures differ because the first rounding changed the value before the second decision. Repeated rounding can introduce double-rounding effects. When the exact original value is available, round directly to the required final place.

**52. Integers rounding to 2,000 to the nearest thousand**

The midpoints are 1,500 and 2,500. Under round half up, 1,500 rounds to 2,000, while 2,500 rounds to 3,000. Hence:

\[
1,500\leq x<2,500.
\]

For integers, the smallest is 1,500 and the largest is 2,499.

**53. Compare the two rounding procedures**

The exact sum is:

\[
1,449+1,449=2,898.
\]

(a) Each addend rounded to the nearest thousand is 1,000, so the estimated sum is:

\[
1,000+1,000=2,000.
\]

(b) The exact sum rounded to the nearest thousand is:

\[
2,898\approx3,000.
\]

The answers differ by 1,000. Rounding the inputs changed the calculation. The first result is an estimate, not the rounded exact sum.

**54. Check whether 48,700 is plausible**

The approximate inputs are 4,900 and 5,100. Their sum is about:

\[
4,900+5,100=10,000.
\]

An answer of 48,700 is far larger than this estimate. It is not plausible and suggests an error in the calculation, transcription or interpretation.

**55. Reporting an uncertain population**

A rough source estimate does not justify presenting every digit as if it were exact. The value 1,250,000 could suggest a precision to the nearest person even though the uncertainty may be thousands or tens of thousands. A more honest statement might be “about 1.25 million” or “roughly 1.3 million”, depending on the actual uncertainty. The writer should explain the source and its limitations rather than choose precision for appearance.

**56. Interval for 3,200 rounded to the nearest hundred**

The halfway values are 3,150 and 3,250. Under round half up:

\[
3,150\leq x<3,250.
\]

For integer values, the interval includes 3,150 through 3,249.

## G. Applications and independent judgement

**57. Estimate the receipt**

Round each price to the nearest hundred:

\[
498\approx500,\quad503\approx500,\quad1,008\approx1,000.
\]

The estimated total is:

\[
500+500+1,000=2,000.
\]

The exact total is:

\[
498+503+1,008=2,009.
\]

The estimate is 9 currency units below the exact total.

**58. Combine the route sections**

Round to the nearest hundred metres:

\[
1,980\approx2,000,\qquad2,120\approx2,100.
\]

Estimated combined length:

\[
2,000+2,100=4,100\text{ metres}.
\]

Exact combined length:

\[
1,980+2,120=4,100\text{ metres}.
\]

The estimate happens to equal the exact total.

**59. Route sign and construction measurement**

Since 1 kilometre is 1,000 metres:

\[
12,049\text{ m}=12.049\text{ km}.
\]

To the nearest whole kilometre, this is:

\[
12\text{ km}.
\]

That may be useful on a general sign. It is too coarse for construction setting-out because it removes information at the scale of tens of metres. Construction may require measurements to the metre, centimetre or another specified tolerance.

**60. Create an estimation problem**

Many answers are valid. One model response:

A person buys items priced at 1,980 and 2,120 currency units. For a quick budget check, round both to the nearest hundred:

\[
1,980\approx2,000,\qquad2,120\approx2,100.
\]

Estimated total:

\[
2,000+2,100=4,100.
\]

Exact total:

\[
1,980+2,120=4,100.
\]

The estimate is suitable for a quick budget check because the expected error from rounding to hundreds is small relative to the total. If the exact amount must be paid, the exact values must still be used.

---

## End-of-chapter self-check

Before continuing, make sure you can explain:

1. Why does the place being rounded determine which digit you inspect?
2. Why can a rounded value represent a whole interval of original values?
3. Why can rounding each part first give a different result from rounding the final total?
4. How do you choose between a rough estimate and a more precise one?
5. Why does an estimate help check an answer without proving it is correct?

Use estimation throughout the remaining Arithmetic book. It is one of the simplest ways to catch errors before they become accepted as facts.
