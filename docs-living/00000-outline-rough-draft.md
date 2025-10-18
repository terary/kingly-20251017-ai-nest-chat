# Kingly Project: AI-Powered Data Aggregation Service

## Section 0: Project Overview

**Project Name:** Kingly - AI Assistant for Real-Time Data  
**Primary Focus:** Backend API development with AI integration, minimal frontend chat client  
**Tech Stack:** NestJS, OpenAI API, TypeScript, Git, ts-node

**This Document:**
As the case with all the documents named `n0000-projection-section.md`, where `n` is any number 0-9, The documents are 'living' and not considered 'source of truth' or 'accurate'. They are a general guideline for what is to be accomplished. As things change the documents will not likely get updated.

### What You'll Build

An AI-powered backend service that fetches real-time weather and stock data through natural language queries. The AI agent uses OpenAI's function calling to automatically determine which APIs to call based on user requests.

### Learning Approach

This project follows a **"docs-living"** philosophy with executable TypeScript scripts that serve as both documentation and working examples. All scripts run via `npx ts-node` from the project root.

**Important Note:** Resources in the `docs-living` directory are **support materials for development**, not part of the final project deliverable. These scripts and examples could safely be added to `.gitignore`, but we keep them during development for learning and testing purposes.

### Security Model

Simple API key authentication using `X-API-KEY` headers - practical security suitable for learning without complex JWT implementations.

---

## Section 1: Project Setup & Basic NestJS Foundation

**What we're going to do:** Initialize a new NestJS project with TypeScript configuration, environment management, and basic project structure.

**What to expect:** A working NestJS application that starts up successfully, loads environment variables, and provides a health check endpoint.

### Tasks:

- [ ] Initialize NestJS project with CLI
- [ ] Configure TypeScript with strict settings
- [ ] Set up environment variable management
- [ ] Create basic health check endpoint
- [ ] Initialize Git repository with proper .gitignore
- [ ] Set up Winston logging system
- [ ] Create docs-living directory structure

### AI Prompt for Cursor:

```
Create a new NestJS project called 'kingly-api' with the following requirements:
- Initialize with NestJS CLI and TypeScript strict configuration
- Configure environment variables using @nestjs/config
- Add a health check endpoint at GET /health that returns {"status": "ok"}
- Set up Winston logging with console and file outputs
- Initialize Git repository with Node.js .gitignore
- Create docs-living/artifacts/scripts directory structure
```

### ✅ Definition of Done:

- [ ] `npm run start:dev` runs successfully on port 3000
- [ ] `GET http://localhost:3000/health` returns `{"status": "ok"}`
- [ ] Environment variables load from `.env` file
- [ ] Winston logs appear in console and files
- [ ] Git repository initialized with initial commit
- [ ] Project structure includes docs-living directories

---

## Section 2: Authentication & Basic API Endpoints

**What we're going to do:** Add simple API key authentication and create a "parrot" endpoint that echoes messages back - our first real API endpoint with security.

**What to expect:** Working authentication middleware that protects endpoints and a simple API you can test with curl commands.

### Tasks:

- [ ] Create API key authentication middleware
- [ ] Implement parrot endpoint (GET and POST methods)
- [ ] Add request/response validation
- [ ] Create curl test scripts
- [ ] Test authentication (should reject without API key)

### AI Prompt for Cursor:

```
Add authentication and parrot endpoint:
- Create middleware that checks for X-API-KEY header against process.env.API_KEY
- Create ParrotController with GET /parrot?message=text and POST /parrot {message}
- Both methods should return the message back with timestamp
- Apply authentication middleware to parrot endpoint (but not health)
- Create curl scripts in docs-living/artifacts/scripts/test-parrot-get.sh and test-parrot-post.sh
```

### ✅ Definition of Done:

- [ ] Parrot endpoint rejects requests without X-API-KEY header
- [ ] `curl -H "X-API-KEY: dev-key" "http://localhost:3000/parrot?message=hello"` works
- [ ] `curl -X POST -H "X-API-KEY: dev-key" -H "Content-Type: application/json" -d '{"message":"test"}' http://localhost:3000/parrot` works
- [ ] Requests without API key return 401 Unauthorized
- [ ] Winston logs show authentication attempts
- [ ] Curl test scripts work from docs-living/artifacts/scripts/

---

## Section 3: External API Exploration (Standalone Scripts)

**What we're going to do:** Learn weather and stock APIs by creating standalone TypeScript scripts that test them independently of any web framework.

**What to expect:** Working scripts that fetch real weather and stock data, handle errors gracefully, and help you understand API response formats before integrating into NestJS.

### Tasks:

- [ ] Create standalone weather API test script
- [ ] Create standalone stock API test script
- [ ] Add comprehensive error handling
- [ ] Test different cities and stock symbols
- [ ] Create utility functions for parsing responses

### AI Prompt for Cursor:

```
Create standalone API testing scripts:
- docs-living/artifacts/scripts/test-weather-api.ts using OpenWeatherMap API
- docs-living/artifacts/scripts/test-stock-api.ts using Alpha Vantage API
- Both should run with: npx ts-node docs-living/artifacts/scripts/test-weather-api.ts
- Include error handling for invalid API keys, bad requests, rate limits
- Test multiple cities/symbols in each script
- Log requests, responses, and extracted data for learning
- Create utility functions for parsing and formatting responses
```

### ✅ Definition of Done:

- [ ] `npx ts-node docs-living/artifacts/scripts/test-weather-api.ts` returns real weather data
- [ ] `npx ts-node docs-living/artifacts/scripts/test-stock-api.ts` returns real stock data
- [ ] Scripts handle invalid API keys gracefully
- [ ] Scripts handle invalid cities/symbols gracefully
- [ ] You can explain the API response formats
- [ ] Utility functions extract only needed data from responses
- [ ] All API keys configured in .env file

---

## Section 4: OpenAI API Mastery (Standalone Scripts)

**What we're going to do:** Master OpenAI's API through progressive standalone scripts: basic synchronous calls, streaming responses, and function calling (AI Agent) - all independent of any web framework. We are not using the NestJS app for this, we will integrate with that once this step is completed.

**What to expect:** Complete understanding of OpenAI integration patterns built step-by-step, culminating in a standalone script that demonstrates AI agent behavior with function calling.

---

### Section 4.1: Basic OpenAI Response

**What we're doing:** Create your first OpenAI script that sends a message and gets a complete response back.

### AI Prompt for Cursor:

```
Create basic OpenAI script in docs-living/artifacts/scripts/test-openai-basic.ts:
- Install OpenAI SDK and configure with API key from environment
- Create simple script that sends "Hello, how are you?" to GPT-4
- Wait for complete response (handle up to 2-minute delays)
- Include error handling for invalid API keys, rate limits, network issues
- Log both the request and full response for learning
- Test with different system messages
```

### ✅ Done When:

- [ ] `npx ts-node docs-living/artifacts/scripts/test-openai-basic.ts` successfully gets response from OpenAI
- [ ] Script handles invalid API key gracefully with clear error message
- [ ] You can see the full request/response cycle in logs
- [ ] Script tolerates slow responses (up to 2 minutes)
- [ ] You understand how OpenAI chat completion works

---

### Section 4.2: Streaming OpenAI Response

**What we're doing:** Modify the basic script to stream responses character-by-character instead of waiting for the complete response.

### AI Prompt for Cursor:

```
Create streaming OpenAI script in docs-living/artifacts/scripts/test-openai-streaming.ts:
- Copy the basic script from 4.1 as starting point
- Modify to use OpenAI streaming instead of complete response
- Stream response character by character to console
- Add visual indicators for start/end of streaming
- Include proper cleanup when streaming completes or errors
- Handle streaming-specific errors and interruptions
```

### ✅ Done When:

- [ ] `npx ts-node docs-living/artifacts/scripts/test-openai-streaming.ts` shows streaming response
- [ ] You can see characters appearing one by one in real-time
- [ ] Clear visual indicators show when streaming starts and ends
- [ ] Script handles streaming errors gracefully
- [ ] You understand the difference between streaming and complete responses

---

### Section 4.3: Function Calling with Streaming Response

**What we're doing:** Create an AI agent that can decide to call weather or stock functions based on user input, then stream the formatted response.

### AI Prompt for Cursor:

```
Create function calling script in docs-living/artifacts/scripts/test-openai-functions.ts:
- Start with streaming script from 4.2
- Define getWeather(city) function that calls OpenWeatherMap API
- Define getStockPrice(symbol) function that calls Alpha Vantage API
- Set up OpenAI function calling with proper schemas
- Let OpenAI decide which functions to call based on user message
- Handle function calls, execute them, and return results to OpenAI
- Stream the final formatted response to console
```

### ✅ Done When:

- [ ] Script asks "What's the weather in London?" and calls weather function automatically
- [ ] Script asks "Get Apple stock price" and calls stock function automatically
- [ ] Script asks "Tell me a joke" and responds without calling any functions
- [ ] All responses stream to console beautifully
- [ ] Function calls are logged so you can see the AI's decision-making
- [ ] You understand how AI agents work through function calling

---

### Section 4.4: Complete AI Agent Script

**What we're doing:** Create the ultimate standalone script that combines everything and can handle complex queries.

### AI Prompt for Cursor:

```
Create complete AI agent script in docs-living/artifacts/scripts/test-openai-complete.ts:
- Combine all previous learnings into one comprehensive script
- Handle complex queries like "Compare weather in London vs Tokyo"
- Support multiple function calls in one conversation
- Add conversation context/memory
- Include comprehensive error handling for all scenarios
- Make it production-quality with proper logging and cleanup
- Add interactive mode where you can keep chatting
```

### ✅ Done When:

- [ ] Script handles: "What's the weather in London and Apple's stock price?"
- [ ] Script handles: "Compare weather in London vs Tokyo"
- [ ] Interactive mode lets you have ongoing conversations
- [ ] Conversation maintains context across multiple exchanges
- [ ] All errors are handled gracefully with helpful messages
- [ ] You have a complete, working AI agent running in your terminal

---

### Section 4.5: OpenAI Mastery Complete

**Concluding Remarks:** Now that we've mastered OpenAI through standalone scripts, you understand:

- How to make basic OpenAI API calls with proper error handling
- The difference between complete and streaming responses
- How AI agents work through function calling
- How to build conversational AI with context and memory

**Key Achievement:** You have a complete AI agent script that demonstrates professional-level OpenAI integration patterns. This knowledge will transfer directly to NestJS integration in the next section.

**Ready for Next Step:** Section 5 will take these exact patterns and integrate them into your NestJS application, calling your own services instead of external APIs directly.

---

## Section 5: External API Integration into NestJS

**What we're going to do:** Take the knowledge from standalone scripts and integrate weather and stock APIs into proper NestJS services with endpoints you can call via HTTP.

**What to expect:** Working REST API endpoints that return real weather and stock data with proper error handling and TypeScript types.

### Tasks:

- [ ] Create WeatherService using lessons from standalone script
- [ ] Create StockService using lessons from standalone script
- [ ] Add weather and stock controllers with endpoints
- [ ] Implement proper DTOs and validation
- [ ] Add comprehensive unit tests with mocks
- [ ] Apply authentication to all endpoints

### AI Prompt for Cursor:

```
Integrate external APIs into NestJS (similar to standalone scripts but calling our own services):
- Create WeatherService and StockService classes
- Use @nestjs/axios for HTTP requests with proper error handling
- Create WeatherController with GET /api/weather?city=London
- Create StockController with GET /api/stocks?symbol=AAPL
- Add DTOs for request/response validation using class-validator
- Apply API key authentication middleware to all endpoints
- Add unit tests with Jest, mocking external API calls
- Include proper TypeScript interfaces for all API responses
```

### ✅ Definition of Done:

- [ ] `GET /api/weather?city=London` returns real weather data
- [ ] `GET /api/stocks?symbol=AAPL` returns real stock data
- [ ] Both endpoints require X-API-KEY header
- [ ] Invalid cities/symbols return proper error messages
- [ ] All unit tests pass with `npm test`
- [ ] Tests run without making real API calls (mocked)
- [ ] Response data follows consistent TypeScript interfaces
- [ ] Winston logs show API calls and responses

---

## Section 6: OpenAI Integration & Function Calling into NestJS

**What we're going to do:** Take the OpenAI knowledge from Section 4's standalone scripts and integrate it into NestJS, making function calls to your own weather and stock services instead of external APIs directly.

**What to expect:** An AI service that can understand natural language requests and automatically call the appropriate NestJS services, demonstrating true AI agent behavior integrated into your web framework.

### Tasks:

- [ ] Create OpenAI service in NestJS (using lessons from Section 4)
- [ ] Define function schemas that call your NestJS services (not external APIs)
- [ ] Implement function calling logic
- [ ] Create basic chat endpoint
- [ ] Test AI agent decision making
- [ ] Add conversation context management

### AI Prompt for Cursor:

```
Integrate OpenAI with function calling into NestJS (similar to Section 4 scripts but calling our own services):
- Create AIService that uses OpenAI SDK with GPT-4
- Define function schemas for getWeather(city) and getStockPrice(symbol)
- Implement function calling logic that calls your existing WeatherService and StockService
- Create basic POST /ai/chat endpoint that processes natural language
- Handle OpenAI function calls and return formatted responses
- Include conversation context to maintain chat history
- Add comprehensive error handling for all OpenAI operations
```

### ✅ Definition of Done:

- [ ] `POST /ai/chat {"message": "What's the weather in London?"}` calls weather function
- [ ] `POST /ai/chat {"message": "Get Apple stock price"}` calls stock function
- [ ] AI automatically decides which function to call based on user message
- [ ] Function calls execute successfully and return formatted responses
- [ ] Conversation maintains context across multiple messages
- [ ] All function calls logged in console for debugging
- [ ] Error handling when OpenAI API fails or is rate limited

---

## Section 7: AI Agent Development & Chat Endpoints

**What we're going to do:** Build a complete AI agent with advanced chat capabilities, including complex queries that might call multiple functions and intelligent response formatting.

**What to expect:** A sophisticated AI agent that can handle complex requests like "Compare weather in London vs Tokyo" or "How's Apple stock and what's the weather in New York?"

### Tasks:

- [ ] Create advanced chat endpoint (post-message-to-chat)
- [ ] Implement multi-function calling for complex queries
- [ ] Add intelligent response formatting
- [ ] Create conversation history management
- [ ] Add AI safety and input validation
- [ ] Implement rate limiting for AI endpoints

### AI Prompt for Cursor:

```
Build advanced AI agent capabilities:
- Create POST /post-message-to-chat endpoint (enhanced version of basic chat)
- Handle complex queries that require multiple function calls
- Implement intelligent response formatting for different data types
- Add conversation history storage (in-memory for now)
- Include AI safety measures (content filtering, input validation)
- Add rate limiting specifically for AI endpoints
- Create comprehensive test scenarios for complex AI interactions
```

### ✅ Definition of Done:

- [ ] AI handles complex queries: "Weather in London and Apple stock price"
- [ ] AI can compare data: "Compare weather in London vs Tokyo"
- [ ] Responses are well-formatted and conversational
- [ ] Conversation history maintained across requests
- [ ] Rate limiting prevents API abuse
- [ ] AI gracefully handles requests it cannot fulfill
- [ ] All AI interactions logged for debugging and analysis

---

## Section 8: Frontend Interface & Project Completion

**What we're going to do:** Create a simple web interface for chatting with your AI agent and add final polish like documentation, deployment setup, and comprehensive testing.

**What to expect:** A complete, working application with a web interface you can demo, comprehensive API documentation, and deployment-ready configuration.

### Tasks:

- [ ] Create simple HTML/CSS/JavaScript chat interface
- [ ] Implement WebSocket for real-time chat
- [ ] Add data export functionality
- [ ] Generate comprehensive API documentation
- [ ] Create Docker deployment setup
- [ ] Add final testing and validation

### AI Prompt for Cursor:

```
Create complete frontend and project polish:
- Simple HTML/CSS/JavaScript chat interface served by NestJS
- WebSocket gateway for real-time chat responses
- Export functionality for conversation data (JSON/CSV)
- OpenAPI/Swagger documentation for all endpoints
- Docker setup for easy deployment
- Comprehensive error handling and user feedback
- Final testing script that validates all functionality
```

### ✅ Definition of Done:

- [ ] Visit `http://localhost:3000` and see clean chat interface
- [ ] Can chat with AI agent in real-time via web interface
- [ ] Export buttons download conversation data
- [ ] Swagger documentation available at `/api-docs`
- [ ] Docker container runs complete application
- [ ] All endpoints work through web interface
- [ ] Professional UI suitable for portfolio/interviews

---

## Section 9: Project Completion & Next Steps

🎉 **Congratulations!** You've built a complete AI-powered backend service with function calling, real-time chat, and a working web interface.

### What You've Accomplished:

- **NestJS Mastery:** Built a production-ready API with proper architecture
- **AI Integration:** Implemented OpenAI function calling - the core of modern AI agents
- **External APIs:** Integrated real-world data sources with error handling
- **Security:** Added practical authentication suitable for real applications
- **Full-Stack:** Created both backend services and frontend interface
- **DevOps:** Set up Docker deployment and comprehensive documentation

### Key Learning Outcomes:

- Understanding of how AI agents work through function calling
- Experience with real-world API integration challenges
- Knowledge of modern TypeScript and NestJS patterns
- Practical security implementation
- End-to-end application development

### Portfolio Value:

This project demonstrates current, in-demand skills including AI integration, modern backend development, and practical deployment knowledge - perfect for interviews and professional development.

### Next Steps & Extensions:

- **Mobile App:** Create React Native or Flutter client
- **Advanced AI:** Add custom model fine-tuning or RAG
- **Microservices:** Split into domain-specific services
- **Production:** Deploy to cloud platforms with monitoring
- **Team Features:** Add user management and collaboration

### Final Git Commit:

```bash
git add .
git commit -m "🎉 Project complete - AI agent with function calling, chat interface, and deployment ready"
git push
```

**Remember:** The goal was learning, and you've built something genuinely impressive that showcases modern AI development skills. This project represents the cutting edge of AI application development - function calling, real-time interaction, and practical deployment.

---

## 💡 Development Notes

### Git Workflow Throughout:

For each section: `git add .` → `git commit -m "Section X complete"` → `git push`

### AI-Assisted Development:

- Use Cursor's AI features extensively for code generation
- Ask Claude (through Cursor) to explain concepts you don't understand
- Leverage AI for debugging and optimization suggestions

### Success Metrics:

- All sections completed with working demos
- Comprehensive understanding of AI agent architecture
- Portfolio-ready project with professional polish
- Real-world skills applicable to modern development roles
