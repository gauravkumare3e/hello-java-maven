🚀 Hello Java Maven Project
A simple Java + Maven project that prints "Hello, World!".
This project is used as a demo for Jenkins CI/CD pipeline to understand build automation and Continuous Integration.

📂 Project Structure
hello-java-maven/

├── pom.xml

└── src/

    └── main/
    
        └── java/
        
            └── HelloWorld.java

🛠 Tools & Technologies

☕ Java 17

🏗 Maven 3.9.11

🤖 Jenkins (CI/CD)

🐙 Git & GitHub

▶ How to Run

1️⃣ Clone the repository
git clone https://github.com/gauravkumare3e/hello-java-maven.git
cd hello-java-maven

2️⃣ Build with Maven
mvn clean package

3️⃣ Run the JAR
java -jar target/hello-java-maven-1.0-SNAPSHOT.jar

🖥 Output
Hello, World!

📦 CI/CD with Jenkins

This project is configured with a Jenkins Freestyle Job to:

Pull code from GitHub.

Build the project using Maven (clean package).

Archive and generate JAR files as artifacts.

📌 About
A Hello World Java Maven project designed for learning Jenkins CI/CD pipelines.
Perfect for beginners in DevOps & Cloud 🚀.

