## Overview
As of 9.2.26 the baseline survey-filter pipeline has been created and successfully tested for preliminary cases. Thus far I have tested three respondent scenarios:

1. The respondent fills out the form fully accurately.
2. The respondent copy and pastes the attention check question into Gemini and back into the survey. 
3. The respondent fills out the video check incorrectly. 

## Simple output table
The following table is contained in the file `/outputs/checks.xlsx`. This table contains only respondent prolific id's and their status for the five main survey checks. To see all data that would be collected from respondents, see `/data/all.RData` and `/data/main.RData`.

<html>
<body>
<!--StartFragment--><!-- obsidian -->
Prolific id | Pass video | Pass attention | Pass typing | Pass speed | Pass ip | Notes
-- | -- | -- | -- | -- | -- | --
1 | 1 | 1 | 1 | 1 | 1 | Fully accurate
2 | 1 | 0 | 0 | 1 | 0 | Copy and pasted answer to color check from Gemini
3 | 0 | 1 | 0 | 0 | 0 | Filled out the video check incorrectly

<!--EndFragment-->
</body>
</html>

## Sample terminal output from [`/code/main.R`](/code/main.R)

The following text represents the automatic output in the terminal after running [`/code/main.R`](/code/main.R) and corresponds to the three scenarios above. 

```
DATA QUALITY REPORT
=================================================================
Generated : 02 Sep 2026  15:11:42
Platform  : prolific
Date range: 02 Sep 2026 – 02 Sep 2026
Input     : data/all.RData

-----------------------------------------------------------------
1.  SAMPLE OVERVIEW
-----------------------------------------------------------------

  Total observations (raw)                            3

  Exclusion criteria (may overlap across rows):
    Incomplete survey  (Finished != True)            0  ( 0.0%)
    Survey preview     (Status  != IP Addr)          1  (33.3%)
    Duplicate platform ID (later entry)              0  ( 0.0%)

    Total excluded  (exclusion == 1)                 1  (33.3%)
    Analysis sample (exclusion == 0)                 2  (66.7%)

-----------------------------------------------------------------
2.  SURVEY ATTRITION  (N = 0 incomplete real responses)
-----------------------------------------------------------------

  Progress at drop-off:

    Range                          N    % of incomplete
    ------------------------------------------------
    0%  (never left landing page)     0  ( 0.0%)
    1  – 24%                          0  ( 0.0%)
    25 – 49%                          0  ( 0.0%)
    50 – 74%                          0  ( 0.0%)
    75 – 99%                          0  ( 0.0%)
    ------------------------------------------------
    Total                             0

-----------------------------------------------------------------
3.  MAIN DATA QUALITY FLAGS  (N = 2)
-----------------------------------------------------------------

  Check                            Failed              Passed
  ----------------------------------------------------------
  Attention check                   1  (50.0%)         1  ( 50.0%)
  Video check                       1  (50.0%)         1  ( 50.0%)
  Typed text                        2  (100.0%)         0  (  0.0%)
  Typed with typical speed          2  (100.0%)         0  (  0.0%)
  Unique IP address                 2  (100.0%)         0  (  0.0%)
  ----------------------------------------------------------

  Keystrokes > 0                    0  ( 0.0%)         2  (100.0%)
  No paste event                    2  (100.0%)         0  (  0.0%)
  No input jump >= 50 chars         0  ( 0.0%)         2  (100.0%)
  Typing speed > 75 ms              1  (50.0%)         1  ( 50.0%)

  Note: Typed text = keystrokes > 0 AND no paste AND no input jump.
        Typed with typical speed additionally requires speed > 75 ms.

-----------------------------------------------------------------
4.  SUMMARY
-----------------------------------------------------------------

  All main checks passed (all_passed == 1)         0  ( 0.0%)
  At least one check failed                        2  (100.0%)

=================================================================
================================================================================

checks.xlsx: 3 respondents
  pass_video      passed 2 / 3
  pass_attention  passed 2 / 3
  pass_typing     passed 1 / 3
  pass_speed      passed 2 / 3
  pass_ip         passed 1 / 3
  all five        1 / 3
  ```






