We will report quality metrics using SonarQube.

### Metrics we will measure
* Complexity
* Reliability
* Maintainability
* Duplications
* Size
* Documentation 
* Issues 


### Complexity
Cyclomatic complexity is calculated based on the number of paths through the code. When the control flow of a function splits, the complexity is incremented. 
It helps us predict testing effort, defects, maintenance costs, etc. 
Cyclomatic complexity rankings:
| Complexity  | Meaning |
| ------------- | ------------- |
| 1-10 | Structured and well written <br> High testability <br> Cost and effort is less |
| 10-20  | Complex code <br> Medium Testability <br> Cost and effort is medium|
| 20-40  | Very complex code <br> Low testability <br> Cost and effort are high|
| >40 | Not at all testable <br> Very high cost and effort |

Source: Software measurement 1 slides from SOEN 343 from Dr. Morales

### Duplication
Measures the number of:
* Duplicated files <br>
`Number of files involved in duplication`
* Duplicated blocks <br>
`Number of duplicated blocks of line`
* Duplicated lines <br>
`Number of lines duplicated`
* Duplicated lines % <br>
`Formula = duplicatedLines/lines*100`