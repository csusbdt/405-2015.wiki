## Overview

The purpose of this assignment is to practice applying the source code readability criteria in the syllabus. This will help you get into the habit of following patterns that improve the readability of your code.

## Assignment folder

Create a directory named __code__ in your repository to hold the work for this assignment. When you complete this assignment, the contents of this folder will be the following.

    test.js

## Instructions

The following code is a Nodejs program that prints the first 100 prime numbers. Place this code in a file named test.js and verify that it runs as expected.  You can run the program by entering ```node test.js``` on the command line.

~~~~
// This program prints the first 100 priime numbers.

// Return true if n is prime.
function isPrime(n) {
  for (var i = 2; i < n; ++i) {
  if (n % i==0) return false;
  }
  console.log(n);
  return true;

}

   var numberOfPrimesDeleted = 0;
var candidatePrime = 2;
var k = 0;

while (numberOfPrimesDeleted<100) {
	if (isPrime(candidatePrime)) {
		++numberOfPrimesDeleted;
	}
	// Increment candidatePrime.
	++candidatePrime;
}
~~~~

The code given above does not satisfy the readability criteria stated in the course syllabus. For this assignment, you should modify tests.js to resolve these issues. When you are done, the resulting code should satisfy all of the given readability criteria.

There are more efficient algorithms to accomplish prime number detection than the algorithm used in the code. However, this is not a readability issue, so improving the prime detection algorithm is not required for this assignment. However, you can do this if you want to, just make sure the resulting code satisfies the readability criteria.

## Grading Rubric

I will use the following rubric to compute your grade on this assignment.

| Criterion                   | Expected Outcome                      | Percent |
|-----------------------------|---------------------------------------|:-------:|
| Cleanliness                 | The student removed unnecessary code. | 20% |
| Logical indentation         | The student fixed the indent that doesn't show a line's inclusion within a parent statement. | 10% |
| Consistent indentation      | The student removed an unnecessary indent. | 10% |
| Logical spacing             | The student adjusted spacing between operators and operands to better convey the order of operations. | 10% |
| Consistent spacing          | The student achieved consistent spacing between operators and operands. | 10% |
| Expressive and clear naming | The student fixed the misnamed identifier. | 10% |
| Clear responsibilities      | The student restructured the code to increase consistency between the name of a function and the function's responsibilities. | 10% |
| Unnecessary comments        | The student removed unnecessary comments. | 10% |
| Spelling                    | The student fixed the spelling error. | 10% |

My rubric template:

~~~~
Cleanliness: 
Logical indentation: 
Consistent indentation: 
Logical spacing:
Consistent spacing:
Expressive and clear naming:
Clear responsibilities:
Unnecessary comments:
Spelling:
TOTAL:
~~~~

## Readability Criteria for Source Code

For your convenience, the readability criteria in the course syllabus are repeated in the following table.

| Criterion | Description |
|-----------|-------------|
| Cleanliness | Have unnecessary variables and logic been removed from the code? |
| Logical indentation | Does indentation show logical structure? |
| Consistent indentation | Does indentation follow a consistent policy? |
| Portable indentation | If tabs are used for indentation, are they used everywhere instead of spaces? |
| Logical spacing | Does spacing show logical structure? |
| Consistent spacing | Does spacing follow a consistent policy? |
| Expressive and clear naming | Do variables, functions and classes have names that clearly express their purpose in the program? |
| Clear responsibilities | Are responsibilities of functions and classes clear and consistent with their names? Is the code structured to avoid reliance on side effects produced by functions? |
| Necessary comments | Are comments included when needed? |
| Unnecessary comments | Are superfluous comments omitted? |
| Spelling | Are user-defined identifiers free of spelling errors? Are comments and other documentation free of spelling and grammatical errors? |
| Nonredundant | When 2 or more places inside a program need to perform the same activity, is that activity defined as a function and called as such from where it is needed? |
| Robust to changes | Does the code avoid breakage problems when modified. For example, the following code is not robust to changes. <br><code>var s = 'hello';</code><br><code>print 'The length of the string is ' + 5;</code><br>This should be rewritten as follows.<br><code>var s = 'hello';</code><br><code>print "The length of the string is " + s.length;</code> |
| Organization | Is source code well organized into files and folders? |
