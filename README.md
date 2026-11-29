# Typing Task: Experiment 1


# Overview

This was the Experiment 1 for the dissertation. 2x2 factorial design
within subjects. IV 1: Task Instruction (Focus on math vs typing task),
IV2: Cognitive load (Hard vs Easy math problems). Completed online.
Typing task was made easier to 3 key sequence (1-2-2) rather than a four
key sequence used in Pilot.

## Demographics

Collected: 95

*Removed:* 26

**Total Participants Analyzed:** 69

    Mean Age: 20.34286 

    Female: 61 

## Math Problem Data

### Anova results

#### Block Score


    Error: ID
              Df Sum Sq Mean Sq F value Pr(>F)
    Residuals 68  12.17   0.179               

    Error: ID:focus_direction
                    Df Sum Sq  Mean Sq F value Pr(>F)
    focus_direction  1 0.0022 0.002237   0.076  0.784
    Residuals       68 2.0067 0.029510               

    Error: ID:math_difficulty
                    Df Sum Sq Mean Sq F value   Pr(>F)    
    math_difficulty  1 0.9864  0.9864   36.99 6.11e-08 ***
    Residuals       68 1.8133  0.0267                     
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Error: ID:focus_direction:math_difficulty
                                    Df Sum Sq Mean Sq F value Pr(>F)
    focus_direction:math_difficulty  1 0.0135 0.01348   0.531  0.469
    Residuals                       68 1.7250 0.02537               

    # Effect Size for ANOVA (Type I)

    Group                              |                       Parameter
    --------------------------------------------------------------------
    ID:focus_direction                 |                 focus_direction
    ID:math_difficulty                 |                 math_difficulty
    ID:focus_direction:math_difficulty | focus_direction:math_difficulty

    Group                              | Eta2 (partial) |       95% CI
    ------------------------------------------------------------------
    ID:focus_direction                 |       1.11e-03 | [0.00, 1.00]
    ID:math_difficulty                 |           0.35 | [0.21, 1.00]
    ID:focus_direction:math_difficulty |       7.75e-03 | [0.00, 1.00]

    - One-sided CIs: upper bound fixed at [1.00].

#### Block Score Graph

![](README_files/figure-commonmark/Block_Score_Graph-1.png)

*Note.* Error Bars denote SE. Score is out of 14.

### Proportion correct from attempted


    Error: ID
              Df Sum Sq Mean Sq F value Pr(>F)
    Residuals 68  1.131 0.01664               

    Error: ID:focus_direction
                    Df Sum Sq  Mean Sq F value Pr(>F)
    focus_direction  1 0.0009 0.000942   0.117  0.734
    Residuals       68 0.5487 0.008069               

    Error: ID:math_difficulty
                    Df Sum Sq Mean Sq F value   Pr(>F)    
    math_difficulty  1 0.1446 0.14458   15.31 0.000214 ***
    Residuals       68 0.6422 0.00944                     
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Error: ID:focus_direction:math_difficulty
                                    Df Sum Sq  Mean Sq F value Pr(>F)
    focus_direction:math_difficulty  1 0.0017 0.001735   0.151  0.699
    Residuals                       68 0.7838 0.011526               

##### Attempted Graph

![](README_files/figure-commonmark/unnamed-chunk-7-1.png)

*Note.* Error Bars denote SE. Proportion correct from those attempted.

## Typing Task Data

### Anova for Typing Scores


    Error: ID
              Df Sum Sq Mean Sq F value Pr(>F)
    Residuals 68  42802   629.4               

    Error: ID:focus_direction
                    Df Sum Sq Mean Sq F value Pr(>F)
    focus_direction  1   28.7   28.70   1.041  0.311
    Residuals       68 1874.1   27.56               

    Error: ID:math_difficulty
                    Df Sum Sq Mean Sq F value Pr(>F)
    math_difficulty  1    4.4   4.438   0.142  0.708
    Residuals       68 2132.3  31.358               

    Error: ID:focus_direction:math_difficulty
                                    Df Sum Sq Mean Sq F value Pr(>F)
    focus_direction:math_difficulty  1     11   10.96   0.296  0.588
    Residuals                       68   2518   37.03               

    # Effect Size for ANOVA (Type I)

    Group                              |                       Parameter
    --------------------------------------------------------------------
    ID:focus_direction                 |                 focus_direction
    ID:math_difficulty                 |                 math_difficulty
    ID:focus_direction:math_difficulty | focus_direction:math_difficulty

    Group                              | Eta2 (partial) |       95% CI
    ------------------------------------------------------------------
    ID:focus_direction                 |           0.02 | [0.00, 1.00]
    ID:math_difficulty                 |       2.08e-03 | [0.00, 1.00]
    ID:focus_direction:math_difficulty |       4.33e-03 | [0.00, 1.00]

    - One-sided CIs: upper bound fixed at [1.00].

#### Average number of sequences typed across conditions.

![](README_files/figure-commonmark/Sequences_graph-1.png)

*Note.* Error Bars denote SE

### Average number of sequences across time


    Error: ID
                 Df Sum Sq Mean Sq F value Pr(>F)
    block_number  1    386   386.1   0.458  0.501
    Residuals    67  56456   842.6               

    Error: ID:block_number
                  Df Sum Sq Mean Sq F value Pr(>F)    
    block_number   5  41246    8249   125.5 <2e-16 ***
    Residuals    339  22290      66                   
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    # Effect Size for ANOVA (Type I)

    Group           |    Parameter | Eta2 (partial) |       95% CI
    --------------------------------------------------------------
    ID              | block_number |       6.79e-03 | [0.00, 1.00]
    ID:block_number | block_number |           0.65 | [0.60, 1.00]

    - One-sided CIs: upper bound fixed at [1.00].

![](README_files/figure-commonmark/Time_point_graph-1.png)

*Note.* Error Bars denote SE

#### Tukey-Adjusted Pairwise Comparisons of Sequence Counts Across Blocks

``` r
print(TukeyTableTime)
```

     contrast                        estimate       SE  df t.ratio p.value
     block_number0 - block_number1  19.666198 1.386598 339  14.183  <.0001
     block_number0 - block_number2  15.434314 1.386598 339  11.131  <.0001
     block_number0 - block_number3  14.608227 1.386598 339  10.535  <.0001
     block_number0 - block_number4  12.912575 1.386598 339   9.312  <.0001
     block_number0 - block_number5  -8.783078 1.386598 339  -6.334  <.0001
     block_number1 - block_number2  -4.231884 1.380521 339  -3.065  0.0282
     block_number1 - block_number3  -5.057971 1.380521 339  -3.664  0.0039
     block_number1 - block_number4  -6.753623 1.380521 339  -4.892  <.0001
     block_number1 - block_number5 -28.449275 1.380521 339 -20.608  <.0001
     block_number2 - block_number3  -0.826087 1.380521 339  -0.598  0.9911
     block_number2 - block_number4  -2.521739 1.380521 339  -1.827  0.4500
     block_number2 - block_number5 -24.217391 1.380521 339 -17.542  <.0001
     block_number3 - block_number4  -1.695652 1.380521 339  -1.228  0.8228
     block_number3 - block_number5 -23.391304 1.380521 339 -16.944  <.0001
     block_number4 - block_number5 -21.695652 1.380521 339 -15.716  <.0001

    P value adjustment: tukey method for comparing a family of 6 estimates 
