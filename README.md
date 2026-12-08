# E-commerce Chatbot

An e-commerce chatbot that guides users through the complete shopping lifecycle—from discovery and account setup to cart management and checkout.

Built with Java, LangChain4j, and Spring Boot.

## Features

- Conversational product discovery
- Shopping-cart management
- Account and profile assistance
- Checkout and order lifecycle guidance
- Context-aware, multilingual conversations
- Integration-ready backend services

## Tech Stack

- Java
- Spring Boot
- LangChain4j
- Maven or Gradle
- An OpenAI-compatible or other supported LLM provider
- PostgreSQL, Redis, or another configured data store

## Prerequisites

- JDK 21 or later
- Maven 3.9+ or Gradle 8+
- An API key for your configured LLM provider
- Optional: Docker and Docker Compose

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Xavier-Josephh/xavier-ecommerce-chatbot.git
   cd xavier-ecommerce-chatbot
   ```

2. Configure environment variables:

   ```bash
   export OPENAI_API_KEY=your-api-key
   export SPRING_PROFILES_ACTIVE=development
   ```

3. Start the application:

   ```bash
   ./mvnw spring-boot:run
   ```

4. Open `http://localhost:8080`.

## Configuration

Add provider credentials and service settings to `application.yml` or environment variables:

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o-mini
```

Never commit API keys or other secrets to source control.

## Running Tests

```bash
./mvnw test
```

## Example Usage

```text
User:  I need running shoes under $100.
Bot:   I found several options. What size do you wear?
User:  Size 10.
Bot:   Here are available size-10 running shoes within your budget.
```

## API

Document the primary endpoints after confirming their paths and request/response formats.

## Project Structure

```text
src/
├── main/
│   ├── java/
│   └── resources/
└── test/
```

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request.

## License

Specify the project license here.
