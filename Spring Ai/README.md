
# Spring AI Ollama Demo

## Project Description

This project demonstrates the integration of Spring AI
with Ollama using Spring Boot.

The application allows users to send messages to a
locally running AI model through a REST API.

## Technologies Used

- Java
- Spring Boot
- Spring AI
- Ollama
- Maven
- REST API
- Postman

## Project Tasks

### Task 1: Run Ollama Independently

Ollama is used to run the Llama 3.2 1B model locally.

Commands:

```bash
ollama pull llama3.2:1b
ollama run llama3.2:1b
```

### Task 2: Spring Boot Project

Created a Spring Boot application using Spring AI
Ollama Starter.

### Task 3: Explain Concepts

1. ChatModel:
An interface for communicating with AI chat models.

2. OllamaChatModel:
Connects Spring AI with locally running Ollama models.

3. ChatClient:
A high-level API for sending prompts and receiving
AI responses.

4. Spring Boot Auto-Configuration:
Automatically configures application components
based on dependencies and properties.

### Task 4: Constructor Injection

ChatClient.Builder is injected into ChatService
through its constructor.

### Task 5: REST API

Endpoint:

GET http://localhost:8080/api/chat?message=Hello

The endpoint returns the question and AI response.

## How to Run

1. Install Java and Maven.
2. Install Ollama.
3. Download the model:

```bash
ollama pull llama3.2:1b
```

4. Start Ollama.
5. Run the application:

```bash
mvn spring-boot:run
```

6. Test using Postman or curl.

## Author

Spring AI Lab Project
