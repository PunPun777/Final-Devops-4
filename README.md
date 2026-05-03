# Program 4: Practical Exercise: Build and Run a Java Application with Maven, Migrate the Same Application to Gradle.
## Step 1: Creating a Maven Project
- Clone the `Final-Devops-2` project into the current directory
  ```
  https://github.com/PunPun777/Final-Devops-2.git
  ```
- run `cd Final-Devops-2`
- run `mvn clean install` to run the maven project (optional)
- after `mvn clean install` run `java -jar target/Program-2-1.0-SNAPSHOT.jar`

## Step 2: Migrate the Maven Project to Gradle
- ```gradle init```
  - yes
  - 2
  - no
- ```gradle build```
- Add the below code in build.gradle:
  ```
  plugins{
    id 'application'
  }
  application{
    mainClass = 'org.example.Main'
  }
  ```
  - the class name should be as in the maven project's src folder (in Final-Devops-2 it is o
- ```gradle run``` 
