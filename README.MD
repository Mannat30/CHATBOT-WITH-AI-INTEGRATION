CHATBOT-WITH-AI-INTEGRATION: AI-Powered Chatbot Solution
Build Status License Version

Table of Contents
About / Overview
Features
Tech Stack
Project Structure
Getting Started
API Endpoints
Contributing Guidelines
License
About / Overview
The CHATBOT-WITH-AI-INTEGRATION project is a Java-based application that utilizes Spring Boot to develop a chatbot with AI integration. This project follows a monolithic architecture style, with a single application handling both frontend and backend logic.

Features
AI-powered chatbot functionality
Spring Boot-based application for simplified dependency management and application configuration
YAML configuration file for flexible and configurable approach
Maven-based build process
Tech Stack
Java: Used as the primary programming language for the application
Spring Boot: Utilized for simplified dependency management and application configuration
YAML: Used for configuration files
Maven: Used for build process
Project Structure
chatbot/
  mvnw
  mvnw.cmd
  pom.xml
  src/
    main/
      java/
        genai_chatbot/
          chatbot/
            ChatbotApplication.java
      resources/
        application.yaml
    test/
      java/
        genai_chatbot/
          chatbot/
            ChatbotApplicationTests.java
Getting Started
Prerequisites
Java 11 or higher
Maven 3.6 or higher
Spring Boot 2.5 or higher
Installation
Clone the repository: git clone https://github.com/Mannat30/CHATBOT-WITH-AI-INTEGRATION.git
Navigate to the project directory: cd CHATBOT-WITH-AI-INTEGRATION
Build the project using Maven: ./mvnw clean install
Environment Variables
JAVA_HOME: Path to the Java installation directory
MAVEN_HOME: Path to the Maven installation directory
Running the Project
Navigate to the project directory: cd CHATBOT-WITH-AI-INTEGRATION
Run the project using Maven: ./mvnw spring-boot:run
API Endpoints
The API endpoints are not explicitly defined in this project. However, the ChatbotApplication.java file may contain API endpoint definitions.

Contributing Guidelines
Fork the repository: git fork https://github.com/Mannat30/CHATBOT-WITH-AI-INTEGRATION.git
Create a new branch: git branch feature/your-feature
Commit your changes: git commit -m "Your commit message"
Push your changes: git push origin feature/your-feature
Create a pull request: git pull-request
License
This project is licensed under the MIT License. See the LICENSE file for details.
