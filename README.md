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

*Removed:* 27

22 for non-compliance in math sections, 5 for corrupted data

**Total Participants Analyzed:** 68

Mean Age: 20.38

Female: 59

## Math Problem Data

### Anova results

#### Block Score

| Effect                            |  df | df (error) |     F |       p | Partial η² |
|:----------------------------------|----:|-----------:|------:|--------:|-----------:|
| focus_direction                   |   1 |         67 |  0.12 |    .726 |       0.00 |
| math_difficulty                   |   1 |         67 | 35.01 | \< .001 |       0.34 |
| focus_direction × math_difficulty |   1 |         67 |  0.36 |    .551 |       0.01 |

- **focus_direction:** *F*(1, 67) = 0.12, *p* = .726, η²<sub>p</sub> =
  .00
- **math_difficulty:** *F*(1, 67) = 35.01, *p* \< .001, η²<sub>p</sub> =
  .34
- **focus_direction × math_difficulty:** *F*(1, 67) = 0.36, *p* = .551,
  η²<sub>p</sub> = .01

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

- **focus_direction:** *F*(1, 67) = 0.97, *p* = .328, η²<sub>p</sub> =
  .01
- **math_difficulty:** *F*(1, 67) = 0.19, *p* = .668, η²<sub>p</sub> =
  .00
- **focus_direction × math_difficulty:** *F*(1, 67) = 0.63, *p* = .430,
  η²<sub>p</sub> = .01

#### Average number of sequences typed across conditions.

![](README_files/figure-commonmark/Sequences_graph-1.png)

*Note.* Error Bars denote SE

### Average number of sequences across time

Mauchly’s test indicated a violation of sphericity, *W* = 0.07, *p* \<
.001, so Greenhouse–Geisser corrected values are reported (ε = .44)

| Effect       |   df | df (error) |     F |       p | Partial η² |
|:-------------|-----:|-----------:|------:|--------:|-----------:|
| block_number | 2.18 |     145.99 | 125.2 | \< .001 |       0.65 |

- **block_number:** *F*(2.18, 145.99) = 125.20, *p* \< .001,
  η²<sub>p</sub> = .65

![](README_files/figure-commonmark/Time_point_graph-1.png)

*Note.* Error Bars denote SE

**Pairwise t-tests were conducted across the 6 time-points, with
p-values adjusted using the Holm–Bonferroni method to maintain a
familywise error rate of .05**

| group1   | group2  | statistic |  df | p.adj | p.adj.signif |
|:---------|:--------|----------:|----:|------:|:-------------|
| Baseline | Block 1 |    13.046 |  67 | 0.000 | \*\*\*\*     |
| Baseline | Block 2 |     9.818 |  67 | 0.000 | \*\*\*\*     |
| Baseline | Block 3 |     8.756 |  67 | 0.000 | \*\*\*\*     |
| Baseline | Block 4 |     7.798 |  67 | 0.000 | \*\*\*\*     |
| Baseline | Post    |    -7.526 |  67 | 0.000 | \*\*\*\*     |
| Block 1  | Block 2 |    -5.745 |  67 | 0.000 | \*\*\*\*     |
| Block 1  | Block 3 |    -5.077 |  67 | 0.000 | \*\*\*\*     |
| Block 1  | Block 4 |    -7.296 |  67 | 0.000 | \*\*\*\*     |
| Block 1  | Post    |   -15.517 |  67 | 0.000 | \*\*\*\*     |
| Block 2  | Block 3 |    -1.052 |  67 | 0.297 | ns           |
| Block 2  | Block 4 |    -3.961 |  67 | 0.001 | \*\*\*       |
| Block 2  | Post    |   -13.699 |  67 | 0.000 | \*\*\*\*     |
| Block 3  | Block 4 |    -2.178 |  67 | 0.066 | ns           |
| Block 3  | Post    |   -12.749 |  67 | 0.000 | \*\*\*\*     |
| Block 4  | Post    |   -12.303 |  67 | 0.000 | \*\*\*\*     |
