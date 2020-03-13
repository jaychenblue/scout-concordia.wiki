SonarQube is an automatic static code review tool which helps improve the quality of the code and help fix errors early in development. 

It can be integrated within the existing workflow in order to enable continuous code inspection across project branches and pull requests. It helps us:
- insert list here


### Metrics SonarQube will measure
* Complexity
* Reliability
* Maintainability
* Duplications
* Size
* Documentation 
* Issues 

### Complexity
Complexity helps us predict testing effort, defects, maintenance costs, etc. 
 
Cyclomatic complexity measures the number of "linearly independent paths" through a block of code. Essentially, a linearly independent path is a unique path where we count loops only once. Essentially, it is calculated based on the number of paths through the code. When the control flow of a function splits, the complexity is incremented. 

Cyclomatic complexity can manually be calculated using a control flow graph, which can be tedious with large projects. 

The formula to calculate cyclomatic complexity is: M = E - N + 2. Where
- M: calculated complexity of the code
- E: number of edges on the control flow graph 
- N: number of nodes

Essentially, we need to count ever while, for, and case statements in the code. 

Cyclomatic complexity rankings:
| Complexity  | Meaning |
| ------------- | ------------- |
| 1-10 | Structured and well written <br> High testability <br> Cost and effort is less |
| 10-20  | Complex code <br> Medium Testability <br> Cost and effort is medium|
| 20-40  | Very complex code <br> Low testability <br> Cost and effort are high|
| >40 | Not at all testable <br> Very high cost and effort |

Source: Software measurement 1 slides from SOEN 343 from Dr. Morales

### Duplication
Duplicate code is the repetition of lines or blocks of code in the same file. Duplicate code i
Measures the number of:
* Duplicated files <br>
`Number of files involved in duplication`
* Duplicated blocks <br>
`Number of duplicated blocks of line`
* Duplicated lines <br>
`Number of lines duplicated`
* Duplicated lines % <br>
`Formula = duplicatedLines/lines*100`
