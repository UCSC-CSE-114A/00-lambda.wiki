## Submission Instructions
To submit your code, first commit and push your repository to GitHub. To see the output of the auto-grader tests, click 'Pull Requests' and select Feedback. You can see the output of the tests under the Checks tab.

**When you have completed the assignment, submit your repo to Gradescope by choosing GitHub as the submission method and selecting your repository and the branch containing your completed assignment. Unless you created your own branches, the branch is called 'main'**. You can access Gradescope through the Canvas assignment page.

## Overview : Lambda Calculus

The objective of this assignment is for you to understand
the **lambda-calculus**, and the notion of computation-by-substitution
i.e. substituting equals for equals.

You will write programs directly in the lambda calculus,
and test them using an interpreter called [Elsa](https://github.com/ucsd-progsys/elsa).
The [Elsa overview](https://github.com/ucsd-progsys/elsa#overview) is a useful reference
for the kinds of things you can do with Elsa, which mostly break down into "define named lambda terms" (using `let`)
and "verify lambda reductions" (using sequences of terms separated by arrows like `=b>`).

The assignment is in the files:

1. `tests/01_bool.lc`
2. `tests/02_plus.lc`
3. `tests/03_minus.lc`

You can edit these files and then run them,

* by running `stack exec elsa path/to/file.lc` on a unix machine (with stack installed), OR
* by locally installing `elsa` following [these instructions](https://github.com/ucsd-progsys/elsa#install)
* by copying them into the [`elsa` online playground](https://elsa.goto.ucsd.edu/index.html) and editing them there.

If you want to use Elsa locally, you may need to run `stack build` first
to force Elsa to be installed on your system.

If you want to use Elsa online, be sure to **copy back the result**
into the corresponding local file before submitting.

## Assignment Testing and Evaluation

Your functions/programs **must** compile and run with `stack`.

All the points will be awarded automatically, by
**evaluating your functions against a given test suite**.

When you run

```shell
$ make 
```

or 

```shell
$ stack test
```

Your last lines should have

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above your code will receive a zero**

The other lines will give you a readout for each test.
You are encouraged to try to understand the testing code,
but you will not be graded on this.

**REMARK**: For problems 1 and 2, when using `=d>`, you don't need to unfold
every definition. It is often easier to keep some definitions folded until
their code is needed.

## Problem 1: `01_bool.lc`  

**NOTE: DO NOT** use the `=*>` or `=~>` operators
anywhere in your solution for this problem, or you
will get 0 points for the assignment.

**NOTE: YOU MAY** replace `=d>` with `=b>` in the
last line.


### Part (a) (5 points)

Complete the sequence of `=a>`, `=b>` and `=d>`
steps needed to reduce `NOT FALSE` to `TRUE`.


### Part (b) (5 points)

Complete the sequence of `=a>`, `=b>` and `=d>`
steps needed to reduce `AND FALSE TRUE` to `FALSE`.


### Part (c) (5 points)

Complete the sequence of `=a>`, `=b>` and `=d>`
steps needed to reduce `OR TRUE FALSE` to `TRUE`.


## Problem 2: `02_plus.lc`  

**NOTE: DO NOT** use the `=*>` or `=~>` operators
anywhere in your solution for this problem, or you
will get 0 points for the assignment.

**NOTE: YOU MAY** replace `=d>` with `=b>` in the
last line.


### Part (a) (10 points)

Complete the sequence of `=a>`, `=b>` and `=d>`
steps needed to reduce `SUC ONE` to `TWO`.

### Part (b) (10 points)

Complete the sequence of `=a>`, `=b>` and `=d>`
steps needed to reduce `ADD ONE ZERO` to `ONE`.

### Part (c) (10 points)

Complete the sequence of `=a>`, `=b>` and `=d>`
steps needed to reduce `ADD ONE TWO` to `THREE`.

## Problem 3: `03_minus.lc`

**NOTE:** You only need to write lambda-calculus
definitions for `SKIP1`, `DECR`, `SUB`, `ISZ` and `EQL`.
If you modify **any other** other part of the file
you will get 0 points for the assignment.

**PRO TIP:** To test your definitions incrementally, replace `undefined` in the
definitions of `SKIP1`, `DECR`, `SUB`, `ISZ` and `EQL` with any syntactically valid lambda calc term. This 
should allow ELSA to parse the file so you can get results for the cases you are working on.

### Part (a) (30 points)


`SKIP1` takes a function `f` and a pair `p` where the left-hand item in `p` indicates whether an application of `f` has been "skipped" yet. `SKIP1` returns a pair `p'` where the right-hand side of `p'` equals `f` applied to the right-hand side of `p`, but only if the left-hand item of `p` is TRUE, indicating an application of `f` has already been skipped.

Replace the definition of `SKIP1` with a suitable
lambda-term (i.e. replace `undefined` with a suitable
term) so that the below reductions are valid.
 
```haskell
eval skip1_false :
  SKIP1 INCR (PAIR FALSE ZERO)
  =~> (\b -> b TRUE ZERO)         --  PAIR TRUE ZERO :: No skip yet, so skip application here.

eval skip1_true_zero :
  SKIP1 INCR (PAIR TRUE ZERO)
  =~> (\b -> b TRUE ONE)          -- PAIR TRUE ONE :: Skip happened already, so apply INCR to ZERO

eval skip1_true_one :
  SKIP1 INCR (PAIR TRUE ONE)
  =~> (\b -> b TRUE TWO)          -- PAIR TRUE TWO :: Skip happened already, so apply INCR to ONE
```

### Part (b) (15 points)

Replace the definition of `DECR` (decrement-by-one)
with a suitable lambda-term (i.e. replace `undefined`
with a suitable term) so that the following reductions
are valid:

<details>
  <summary>Hint</summary>

  There are (at least) two standard ways of writing <code>DECR</code>.
  One uses <code>SKIP1</code>, and one does not. If you get stuck figuring out one of them,
  try to figure out the other, instead.

  You only need to find one of them for this assignment.
</details>

```haskell
eval decr_zero :
  DECR ZERO
  =~> ZERO

eval decr_one :
  DECR ONE
  =~> ZERO

eval decr_two :
  DECR TWO
  =~> ONE
```

### Part (c) (20 points)

Replace the definition of `SUB` (subtract) with a
suitable lambda-term (i.e. replace `undefined`
with a suitable term) so that the following
reductions are valid:

```haskell
eval sub_two_zero :
  SUB TWO ZERO
  =~> TWO

eval sub_two_one :
  SUB TWO ONE
  =~> ONE

eval sub_two_two :
  SUB TWO TWO
  =~> ZERO

eval sub_two_three :
  SUB ONE TWO
  =~> ZERO
```

### Part (d) (10 points)

Replace the definition of `ISZ` (is-equal-to-zero)
with a suitable lambda-term (i.e. replace `undefined`
with a suitable term) so that the following
reductions are valid:

```haskell
eval isz_zero :
  ISZ ZERO
  =~> TRUE

eval isz_one :
  ISZ ONE
  =~> FALSE
```

### Part (e) (20 points)

Replace the definition of `EQL` (is-equal)
with a suitable lambda-term (i.e. replace
`undefined` with a suitable term) so that
the following reductions are valid:

<details>
  <summary>Hint 1</summary>
  If you try to implement this recursively,
  you'll run into a wall -- <code>EQL</code> cannot refer to itself.
  Try to find another way to compare two numbers.
</details>

<details>
  <summary>Hint 2</summary>
  Can you use <code>SUB</code> in a clever way?
</details>

```haskell
eval eq_zero_zero :
  EQL ZERO ZERO
  =~> TRUE

eval eq_zero_one :
  EQL ZERO ONE
  =~> FALSE

eval eq_one_two :
  EQL ONE TWO
  =~> FALSE

eval eq_two_two :
  EQL TWO TWO
  =~> TRUE

eval eq_two_one :
  EQL TWO ONE
  =~> FALSE
```
