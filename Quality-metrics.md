SonarQube will be used to track and report any quality metrics of our code. 
Quality metrics that will be measured are:
- Reliability
- Security
- Maintainability
- Coverage
- Duplications
- Size
- Complexity
- Issues


To run a SonarQube analysis, you must:
- Have a local server setup. (Tutorial https://drive.google.com/file/d/19a4liLe2XxrG4UcDft8fpTYYm8ctPJsn/view)
- Run the following command
````
./gradlew sonar
````
- Open localhost:9000 on your browser 