# Real-Time Chat Application
* This is a simple, real-time chat application built with Spring Boot and WebSockets. It allows multiple users to connect and exchange messages instantly, showcasing a classic publish-subscribe messaging model.

# Features
* Real-Time Messaging: All connected users receive messages instantly.

* Multi-User Support: Supports multiple clients from different devices or browser tabs.

* Simple UI: A clean and minimalist chat interface.

* Robust Backend: Built on the Spring Framework for reliable performance.

# Technologies Used
## Backend
* Java: The primary programming language.

* Spring Boot: Framework for building the application.

* Spring WebSockets: Enables real-time, bi-directional communication.

* STOMP: A messaging protocol used over WebSockets.

## Frontend
* HTML: The structure of the webpage.

* CSS (Bootstrap): For styling and layout.

* JavaScript: Manages client-side logic and WebSocket connection.

* SockJS: A browser library that provides a WebSocket-like API.

* STOMP.js: A JavaScript library for STOMP communication.

# Prerequisites
To run this project locally, you need to have the following installed:

Java Development Kit (JDK) 17 or higher

Maven 3.6+ or Gradle 7.0+

A web browser

Getting Started
Follow these steps to get a copy of the project up and running on your local machine.

Clone the repository:

git clone [your-repository-url]
cd [your-project-directory]

Build the project:
Use your preferred build tool to package the application.

# For Maven
./mvnw clean package

# For Gradle
./gradlew build

This will create an executable .jar file in the target/ or build/libs/ directory.

Run the application:

java -jar target/your-app-name-0.0.1-SNAPSHOT.jar

The application will start on http://localhost:8080.

Open the client:
Open your web browser and navigate to http://localhost:8080/chat. You can open this URL in multiple tabs or devices to test the real-time functionality.

# Creator
# Shivansh Agrawal