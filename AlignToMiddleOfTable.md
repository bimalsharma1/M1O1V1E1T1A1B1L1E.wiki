** Pre-Condition: **
Table is in the field of view
Longer edge is horizontal relative to the robots field of view

** Post Condiition: **
Blue pixels on either side of the field of view
Bottom most point > 80% of field of view

**Description **
The robot align horizontally with table with 5% error margin
The robot then looks left and right to adjust to the middle of the longer edge of the table such that c <= L/R <= 1 where c is the threshold.
The robot walks ahead until bottom most edge is > 90% of field of view.