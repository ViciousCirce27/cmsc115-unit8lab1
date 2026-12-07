# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Julia Nelson

## GitHub Repository URL
https://github.com/ViciousCirce27/cmsc115-unit8lab1

---

# Commit 1: Initial Commit

## What did you include in this commit?
-I committed all 12 starter files exactly as they came, without changing any code: BuggyProgram, the 3 test files, README.md, reflection.md, pom.xml and the settings files. Message: "Initial commit: BuggyProgram starter with JUnit tests"
Shared it to GitHub as cmsc115-unit8lab1

## What was the purpose of this commit?
The purpose of this commit was to establish a baseline of the code that I will work with.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
Both tests failed: testGrades() and testEdges(). With the original code, a high score (like 95), should have been "Exceeds" but got "Meets".
A middle score (like 85), should have been "Meets" but got "Exceeds".
Exactly 90, should have been "Exceeds" but got "Exceeds" only by accident of the swap. Since 90 isn't > 90, it fell into the 80s branch. 
Exactly 80, should have been "Meets" but got "Does Not Meet".

## What was the issue in the code?
The method had two bugs. The labels for the top two tiers were swapped, so the highest scores returned "Meets" and the middle scores returned "Exceeds". The comparisons also used > instead of >=, so scores exactly on a cutoff (90 or 80) were put in the tier below where they belonged.

## What change did you make to fix it?
I swapped the return values so scores of 90 and above return "Exceeds" and scores from 80 to 89 return "Meets". I also changed score > 90 to score >= 90 and score > 80 to score >= 80 so the cutoff scores are included in the higher tier. 

## How did the tests help guide your fix?
The failing tests showed the expected output next to the actual output, which pointed straight at the problems. Seeing "Meets" where "Exceeds" was expected for a high score showed the labels were swapped. A failure at exactly 80 or 90 showed the boundary was wrong, which led to changing > to >=. After the fix, rerunning the tests and seeing them all pass confirmed the change worked without breaking the cases that were already correct.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
All 3 tests failed: testSumEvenNumbers(), testOddNumbers() and testEmpty(). They all crashed with ArrayIndexOutOfBoundsException.

## What was the issue in the code?
Task 2 had two bugs:

- Loop went one step too far by using <= instead of <. Making all 3 tests crash with ArrayIndexOutOfBoundsException
- Next, Sum started at 1 instead of 0, so then, even after fixing the crash, every result was 1 too high

## What change did you make to fix it?
i <= values.length → i < values.length (line 20), and int sum = 1; → int sum = 0; (line 18)

## How did the tests help guide your fix?
Every test first crashed with ArrayIndexOutOfBoundsException at line 21. Fixing that revealed a second (new) bug: Expected 0, Actual 1 on the empty array showed the sum started 1 too high

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
-only one test (testSumRangeReverseOrder) was failing before the fix, because the other two passed with using the smaller numbers first.

## What was the issue in the code?
The problem was that the loop only works when start is the smaller number. Also, when the numbers come in backwards, it never runs.

## What change did you make to fix it?
 I changed it so that before the loop the smaller number was in start and the bigger one in end

## How did the tests help guide your fix?
- The Actual of 0 showed the loop never ran at all, which led me to the loop condition and backwards input.
- After the fix, all 3 tests passed, which showed the fix worked for backwards order without breaking the normal and single-value cases.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
- I felt that the first task was the easiest because the fix was simple (add the =).

## Which task was the most difficult? Why?
- I felt the last one was most difficult because I sometimes struggle with loops and being that this was the last one, I did it later in the day and my brain was tired. haha

## How did Git help you track your progress through the debugging process?
- It helped me remember where I left off when I had to split the assignment over multiple time frames

## Why is it important to make small, frequent commits when debugging code?
-  So that you can avoid having to go back and repeat steps you already completed due to lost work and so that you can catch hidden bugs as you work through the issue at hand.

## What did you learn about using JUnit tests to guide debugging?
- I learned that they can be helpful to track down errors that might be easily missed at first glance

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- all 3 methods fixed (getGrade, sumEvenNumbers, sumRange)
 -  all tests passing
  - which parts of the README you filled in

## Why is it useful to document your work after completing a programming task?
- It is useful because it helps future me: if I came back to this project in 6 months, would I remember why I changed > to >=? (not a chance)
A teammate or instructor can see from commits and notes without asking me
 