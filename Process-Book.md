Monday January 12th:
- Decided to make a separate class for AnalyzeAnswers, and then a separate class for each manipulation.
- Implemented the subtraction algorithm as described by Self (Model-Based Cognitive Diagnosis, User Modeling and User-Adapted Interaction 3: 89-106, 1993, Kluwer Academic Publishers, Printed in the Netherlands)
- Still deciding on how I will implement the finding bugs/diagnosis algorithm.

Tuesday January 13th:
#### NOT VERY INTERESTING ANYMORE ####
- Today I've done a lot of thinking: how can I properly implement the diagnosis algorithm. Hopefully I found a decent solution, after multiple hours of thinking. I will work backwards in the original subtraction algorithm. I will add the gate which gives wrong output to the 'possible bug list'. After that I will assume it works correctly and assume it received faulty input to start with. I determine what this faulty input can be, and check whether the gate preceding the final one might be responsible for this output. If so, I will also add this to the 'possible bug list', and continue by assuming this gate actually works correctly, and so forth, until I reach the beginning gate. Then I will go forward in the algorithm and see whether gates that are in the 'possible bug list' should not be there, because they also have output which is responsible for a correct output elsewhere in the algorithm.

Wednesday January 14th:
- Today I will continue to implement the method described on Tuesday. This will involve a lot of book keeping, and it will take quite some time to make it work properly.
- Change of plans: I will calculate for each combination of faulty gates (the power set of all gates) whether a certain bug can be explained by that specific combination of bugs.

Thursday January 15th:
- I will not consider the power set anymore. As soon as a faulty gate can be held responsible for the wrong answer, it will be removed from the 'to test' list. The same with pairs of gates...
- I assume that gates returning boolean values will still return boolean values if buggy. Gates returning int values will return the same int but negative if buggy. I will keep in mind that buggy input into a buggy gate, may return a non-buggy value.
- I decided to split the borrower and zeroer gates, so they return only a single int.
- To do: make the comparer react to buggy input (if comparer buggy and input buggy: output can be non buggy, if just one of them buggy: output will be buggy).
- To do: what to do with zeroes (if we want to make them negative...).
- It is easy to see whether a specific exercise 'should have been done incorrectly' if you suspect a specific bug: just throw it through the analyser with that specific bug activated.
- Made some great progress on the analyse algorithm. It seems to be working correctly for some test cases. Now I will generalise it, so it can do analysis for multiple questions.

Monday January 19th:
- The analysing works properly for subtraction!
- Considering "don't repeat yourself" I've decided to make a FindBugs class, which is a parent to SubtractionAnalysis. As soon as I implement an AdditionAnalysis, I only need to create the addition algorithm. The finding bugs will be done by the FindBugs class. Only thing to keep in mind: give the amount of possible bugs as an argument to super.
- Starting to work on my "analysis of multiple problems". This will be the responsibility of AnswerAnalysis.

Tuesday January 20th:
- Decided to stop considering gates with two outputs as either half broken or completely broken per se. Each output can be broken and combinations of the two outputs can be broken, the same way combinations as other gates can be broken.
- Harrie helped me to write a nicer looking algorithm to decide which gates to probe. I will implement this tomorrow.

Wednesday January 21st:
- Implemented the iteration algorithm. Code in FindBugs class looks much, much nicer.
- Implementing the AnalyseAnswers class. Creating fitting texts for specific bugs, which can be displayed after a round of problems.
- Started thinking about the GenerateProblems class. Don't have any pseudo code so far, but will start working on this tomorrow.

Thursday January 22nd:
- Implemented a view which will show the analysis of the problems. I added a histogram to give a visual representation of the bugs that occurred.

Friday January 23rd:
- Started to implement the ProblemAnalysis: this will tell whether a specific problem can be used to test a hypothesis. After all, for some problems, if the user makes a specific bug, the answer will not be wrong. Therefore, one must ask solely the questions to which the answer will actually provide you with information.
- An extra advantage of the ProblemAnalysis is the fact that you can create an a priori expectation of bugs that can be spotted. The absolute amount a bug can explain a faulty answer, is much less interesting than the ratio of a faulty answer being provided to the amount of times a bug can be held responsible for a faulty answer.

Monday January 26th:
- Not too much progress today. Wrote the code for creating specific problems to test bugs. Haven't tested it yet.

Tuesday January 27th:
- To do: Place all views in a dynamic layout.
- Implemented and tested the problem generating algorithm.
- Added an additional information view.

Wednesday January 28th:
- To do: fix bug when correct answers are added after one iteration.
- To do: add extra information.
- Fixed all bugs. 
- implemented more information about bugs, both in text form and by showing in which problems a specific bug occurred.

Thursday January 29th:
- Updated all comments.
- Fixed all problems pointed out by code reviews.
- To do: update Proposal / Design
- To do: add Readme