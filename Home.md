# Welcome to the ungoedel wiki!
This wiki is not a complete explanation of Gödel numbering and Gödel numbers. There are numerous online and literature sources explaining these topics far better than I ever could.

Instead this wiki seeks to provide an insight into the specific Gödel numbering function that ungoedel is designed to reverse. In order to achieve this, first the Gödel numbering function will be explained step by step. Then a short insight into the source code and how it reverses the output of this function will be given.

# The Gödel numbering function
_Disclaimer: this function was not developed by me. It was taken directly from Prof. [Heiko Körner](https://www.h-ka.de/en/about-hka/organization-people/staff-search/person/heiko-koerner)'s lecture notes on theoretical computer science._

This Gödel numbering function encodes a Turing machine into a (binary) number. Since this function serves mostly as an educational example it only accepts Turing machines with the tape alphabet {0, 1, □} as an input. The Turing machines themselves are described as Turing tables. In the following we will use this TM as an example:

```
   |     0      |     1      |
---|------------|------------|
Z0 | (Z0, 1, R) | (Z1, 0, N) |
Z1 | (Z1, 0, L) | (Z2, 0, N) |
Z2 | (   --   ) | (   --   ) |
```
## Step 1
The Turing machine gets extended, so that all transitions for all symbols of the alphabet are listed. Undefined transitions are listed as ´(   --   )´.
In our example all transitions for the _Blank □_ symbol are missing:
```
   |     0      |     1      |     □      |
---|------------|------------|------------|
Z0 | (Z0, 1, R) | (Z1, 0, N) | (   --   ) |
Z1 | (Z1, 0, L) | (Z2, 0, N) | (   --   ) |
Z2 | (   --   ) | (   --   ) | (   --   ) |
```

## Step 2
We define, that the first column lists the transitions for _0_, the second column lists the transitions for _1_ and the third column lists the transitions for _□_. Like this we can cut the labeling of the columns to simplify the table. 
In the same manner the labeling rows can be cut, so that the n-th row stands for the (n - 1)th state.

This simplifies our example Turing machine to this:
```
(Z0, 1, R) | (Z1, 0, N) | (   --   )
(Z1, 0, L) | (Z2, 0, N) | (   --   )
(   --   ) | (   --   ) | (   --   )
```

## Step 3
Now the real transformation begins. Each transition is coded in a triple that looks like this: (Zi, a ,x) where i ∈ ℕ ∪ {0}, a ∈ Γ := tape alphabet, x ∈ {L, R, N}. Next we replace the state Zi with a range of i+1 ones, we replace the symbol a with 0 if a = _0_, with 00 if a = _1_ or with 000 if a = _□_. Last we replace x with 10 if x = L, with 110 if x = R or with 1110 if x = N. If a transition is undefined we replace it as such: (1, 0000, 10).

This transforms our example into this:
```
(1, 00, 110) | (11, 0, 1110) | (1, 0000, 10)
(11, 0, 10)  | (111, 0, 110) | (1, 0000, 10)
(1, 0000, 10)| (1, 0000, 10) | (1, 0000, 10)
```

## Step 4
This is our final step, we now cut every character that is not a 0 or a 1 and write the remaining digits all into one line, receiving our Gödel number.


```
100111011011010000101101011101101000010100001010000101000010
```

This function is even more simplified than the original, nevertheless it does the required job of encoding each Turing machine into a unique number.

# Reversing the function

Coming soon™