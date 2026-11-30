# Typing Task: Experiment 1


# Overview

Experiment 1 tested whether a simple typing task could work as a
secondary-task measure of cognitive load. The logic comes from the
dual-task paradigm. When a primary task uses more of a person’s limited
cognitive resources, fewer resources are left for a concurrent secondary
task, and secondary-task performance should drop. A good secondary task
should therefore track changes in primary-task load. It should also be
easy to administer and should not interfere much with the primary task.

The experiment used a 2 × 2 within-subjects factorial design, so every
participant completed all four conditions. The first independent
variable was Task Instruction: participants were told to prioritize
either the math task or the typing task. The second was Cognitive Load:
the math problems were either easy or hard. In every condition,
participants did both tasks at the same time. The experiment was run
online.

In the easy condition, the math problems were basic arithmetic
(addition, subtraction, multiplication and division). In the hard
condition, they were one-step algebra problems. Each math block showed
14 problems of one type, arranged in a 2 × 7 grid and labelled with
letters. Participants worked through the problems in alphabetical order
and said each answer out loud, stating the letter first and then the
answer (e.g., “A, 12”).

Participants typed a three-key sequence (1-2-2) over and over. This was
simpler than the four-key sequence used in the pilot study. The change
was made so that the typing task’s own difficulty would not get in the
way of detecting load from the math task. The aim was a secondary task
undemanding enough that changes in typing performance would mainly
reflect the load imposed by the math problems.

If the typing task is sensitive to cognitive load, typing performance
should be worse when the math problems are hard than when they are easy.
The instruction manipulation tests whether this effect depends on which
task participants prioritize. The load effect on typing may be larger
when the math task is prioritize, because participants would then send
resources away from typing as math demands rise.

## Demographics

Collected: 95

*Removed:*: 27

**Total Participants Analyzed:** 68

    Mean Age: 20.38235 

    Female: 59 

## Math Problem Data

### Anova results

#### Block Score

| Effect                            |  df | df (error) |     F |       p | Partial η² |
|:----------------------------------|----:|-----------:|------:|--------:|-----------:|
| focus_direction                   |   1 |         67 |  0.12 |    .726 |       0.00 |
| math_difficulty                   |   1 |         67 | 35.01 | \< .001 |       0.34 |
| focus_direction × math_difficulty |   1 |         67 |  0.36 |    .551 |       0.01 |

    # Effect Size for ANOVA (Type I)

    Group                              |                       Parameter
    --------------------------------------------------------------------
    ID:focus_direction                 |                 focus_direction
    ID:math_difficulty                 |                 math_difficulty
    ID:focus_direction:math_difficulty | focus_direction:math_difficulty

    Group                              | Eta2 (partial) |       95% CI
    ------------------------------------------------------------------
    ID:focus_direction                 |       1.84e-03 | [0.00, 1.00]
    ID:math_difficulty                 |           0.34 | [0.20, 1.00]
    ID:focus_direction:math_difficulty |       5.32e-03 | [0.00, 1.00]

    - One-sided CIs: upper bound fixed at [1.00].

#### Block Score Graph

![](README_files/figure-commonmark/Block_Score_Graph-1.png)

*Note.* Error Bars denote SE. Score is out of 14.

## Typing Task Data

### Anova for Typing Scores

| Effect                            |  df | df (error) |    F |    p | Partial η² |
|:----------------------------------|----:|-----------:|-----:|-----:|-----------:|
| focus_direction                   |   1 |         67 | 0.97 | .328 |       0.01 |
| math_difficulty                   |   1 |         67 | 0.19 | .668 |       0.00 |
| focus_direction × math_difficulty |   1 |         67 | 0.63 | .430 |       0.01 |

    # Effect Size for ANOVA (Type I)

    Group                              |                       Parameter
    --------------------------------------------------------------------
    ID:focus_direction                 |                 focus_direction
    ID:math_difficulty                 |                 math_difficulty
    ID:focus_direction:math_difficulty | focus_direction:math_difficulty

    Group                              | Eta2 (partial) |       95% CI
    ------------------------------------------------------------------
    ID:focus_direction                 |           0.01 | [0.00, 1.00]
    ID:math_difficulty                 |       2.76e-03 | [0.00, 1.00]
    ID:focus_direction:math_difficulty |       9.33e-03 | [0.00, 1.00]

    - One-sided CIs: upper bound fixed at [1.00].

#### Average number of sequences typed across conditions.

![](README_files/figure-commonmark/Sequences_graph-1.png)

*Note.* Error Bars denote SE

### Average number of sequences across time

| Effect       |  df | df (error) |     F |       p | Partial η² |
|:-------------|----:|-----------:|------:|--------:|-----------:|
| block_number |   5 |        335 | 125.2 | \< .001 |       0.65 |

    # Effect Size for ANOVA (Type I)

    Group           |    Parameter | Eta2 (partial) |       95% CI
    --------------------------------------------------------------
    ID:block_number | block_number |           0.65 | [0.60, 1.00]

    - One-sided CIs: upper bound fixed at [1.00].

![](README_files/figure-commonmark/Time_point_graph-1.png)

*Note.* Error Bars denote SE

#### Tukey-Adjusted Pairwise Comparisons of Sequence Counts Across Blocks

``` r
print(TukeyTableTime)
```

     contrast                        estimate       SE  df t.ratio p.value
     block_number0 - block_number1  19.647059 1.391602 335  14.118  <.0001
     block_number0 - block_number2  15.558824 1.391602 335  11.181  <.0001
     block_number0 - block_number3  14.705882 1.391602 335  10.568  <.0001
     block_number0 - block_number4  12.852941 1.391602 335   9.236  <.0001
     block_number0 - block_number5  -8.926471 1.391602 335  -6.415  <.0001
     block_number1 - block_number2  -4.088235 1.391602 335  -2.938  0.0409
     block_number1 - block_number3  -4.941176 1.391602 335  -3.551  0.0058
     block_number1 - block_number4  -6.794118 1.391602 335  -4.882  <.0001
     block_number1 - block_number5 -28.573529 1.391602 335 -20.533  <.0001
     block_number2 - block_number3  -0.852941 1.391602 335  -0.613  0.9901
     block_number2 - block_number4  -2.705882 1.391602 335  -1.944  0.3770
     block_number2 - block_number5 -24.485294 1.391602 335 -17.595  <.0001
     block_number3 - block_number4  -1.852941 1.391602 335  -1.332  0.7673
     block_number3 - block_number5 -23.632353 1.391602 335 -16.982  <.0001
     block_number4 - block_number5 -21.779412 1.391602 335 -15.651  <.0001

    P value adjustment: tukey method for comparing a family of 6 estimates 
