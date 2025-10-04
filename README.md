Here’s a ready-to-use **README.md** for your project:

```markdown
# Hello Java Maven with Jenkins 

## Description
A simple CI/CD demo using **Jenkins** and **Maven** to build a Java HelloWorld application, showcasing automated build and integration on Windows.

---

## Tools Required
- Java JDK 25 
- Apache Maven  
- Jenkins (installed locally or via Docker)  
- Git (optional, if code is in a repository)  

---

##  Project Structure
```

hello-world/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── com/
                └── example/
                    └── App.java


````

---

##  Steps to Run

### 1. Setup Environment
- Install **Java JDK** and set `JAVA_HOME`.
- Install **Maven** and add it to `PATH`.
- Verify installation:
  ```powershell
  java -version
  mvn -version
````

### 2. Create Java App

F:\hello-world\src\test\java\com\example\AppTest.java
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Jenkins + Maven!");
    }
}
```

### 3. Create `pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>hello</artifactId>
    <version>1.0</version>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

### Test Locally

```powershell
mvn clean package
```

 You should see **BUILD SUCCESS**.

---

## Jenkins Setup

1. Start Jenkins

   * Windows installer OR
   * Docker:

     ```powershell
     docker run -p 8081:8081-p 50000:50000 jenkins/jenkins:lts
     ```
2. Open Jenkins → `http://localhost:8081`
3. Configure:

   * **Manage Jenkins → Global Tool Configuration**
   * Add **JDK** and **Maven**
4. Create **Freestyle Job**:

   * SCM: Git repo (or local project)
   * Build: `Invoke top-level Maven targets`
   * Goal: `clean package`
5. Build Job → Console Output should show:

   ```
   [INFO] BUILD SUCCESS
   ```

---

## Deliverable

* Screenshot of Jenkins **Console Output** with `BUILD SUCCESS`.

---

## Outcome

This project demonstrates how to:

* Build a **Java application** using Maven.
* Automate builds with **Jenkins Freestyle jobs**.
* Take the **first step into CI/CD pipelines**.

