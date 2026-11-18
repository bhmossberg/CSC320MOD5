# CSC320MOD5 – Monthly Temperature Lookup (Arrays)

A Java console program that stores a year of monthly temperatures in parallel arrays and lets the user look up one month or a summary of the whole year.

## Overview

This is **CSU Global CSC320 (Programming I), Module 5**. It is an Eclipse Java project with one source file, `src/GetMonthlyTemperatures.java`, in the default package.

## How the code works – `GetMonthlyTemperatures.java`

**Data**
- `String[] months` holds `"January"` … `"December"`.
- `double[] temps = new double[12]` is a **parallel array**: `temps[i]` is the temperature for `months[i]`.
- For illustration, the temperatures are generated with `java.util.Random` as values between 20 °F and 85 °F, rounded to one decimal place with `Math.round(x * 10.0) / 10.0`. They are random on every run.

**Main loop**
After a banner, a `while (true)` loop asks for a month name, `year`, or `quit`.
- **`quit`** (any case) prints `Goodbye` and exits.
- **`year`** loops over all 12 months. It prints each month and temperature (`%-10s: %.1f°F`), adds to a running sum, and tracks the **highest** and **lowest** values along with their indexes. It then prints the yearly average (sum ÷ 12) and names the warmest and coldest months.
- **A month name** is found with a linear search using `equalsIgnoreCase`, and the program prints that month's temperature. The loop `break`s as soon as it finds a match.
- **Anything else** counts as an invalid attempt and prints `Invalid input. n of 3 unsuccessful attempts.` A valid entry resets the counter. After 3 consecutive invalid entries the program prints `Goodbye` and ends.

## Build and run

JDK 8 or newer.

```bash
javac -d bin src/GetMonthlyTemperatures.java
java -cp bin GetMonthlyTemperatures
```

Sample session (verified; the temperatures are random and will differ):
```
|===========================================|
|==========Get Monthly Temperature==========|
|===========================================|
Enter month name to be viewed or 'year' to see all data.
Type 'quit' to exit.
march
March: 69.7°F
...
year
Full Year Temperature Data:
January   : 22.6°F
...
December  : 47.9°F

Yearly Average: 50.3°F
Highest monthly average: 76.6°F (April)
Lowest monthly average: 20.2°F (June)
```

## Concepts demonstrated
- Declaring, initializing and iterating arrays, including parallel arrays
- Finding the sum, average, maximum and minimum while tracking the matching index
- Linear search with case-insensitive string comparison
- Sentinel-controlled `while (true)` loop with `break`
- Counting invalid attempts and resetting the count after valid input
- Generating random sample data with `java.util.Random`
