Monday January 12th:
- Decided to make a separate class for AnalyzeAnswers, and then a separate class for each manipulation.
- Implemented the subtraction algorithm as described by Self (Model-Based Cognitive Diagnosis, User Modeling and User-Adapted Interaction 3: 89-106, 1993, Kluwer Academic Publishers, Printed in the Netherlands)
- Still deciding on how I will implement the finding bugs/diagnosis algorithm.

Tuesday January 13th:
- Today I've done a lot of thinking: how can I properly implement the diagnosis algorithm. Hopefully I found a decent solution, after multiple hours of thinking. I will work backwards in the original subtraction algorithm. I will add the gate which gives wrong output to the 'possible bug list'. After that I will assume it works correctly and assume it received faulty input to start with. I determine what this faulty input can be, and check whether the gate preceding the final one might be responsible for this output. If so, I will also add this to the 'possible bug list', and continue by assuming this gate actually works correctly, and so forth, until I reach the beginning gate. Then I will go forward in the algorithm and see whether gates that are in the 'possible bug list' should not be there, because they also have output which is responsible for a correct output elsewhere in the algorithm.

Wednesday January 14th:
- Today I will continue to implement the method described on Tuesday. This will involve a lot of book keeping, and it will take quite some time to make it work properly.
- Change of plans: I will calculate for each combination of faulty gates (the power set of all gates) whether a certain bug can be explained by that specific combination of bugs.