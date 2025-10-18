# OpenAI Integration & Function Calling into NestJS

### Take the OpenAI knowledge from Section 4's standalone scripts and integrate it into NestJS, making function calls to your own weather and stock services instead of external APIs directly.

### 1. pre setup

First step is to copy the folder _TEMPLATE_ into '60000-openai-integration-nestjs.md'.

Second step, copy the content of the document into the 00000-feature-overview.md file.

**What we're going to do:** Take the OpenAI knowledge from Section 4's standalone scripts and integrate it into NestJS, making function calls to your own weather and stock services instead of external APIs directly.

**What to expect:** An AI service that can understand natural language requests and automatically call the appropriate NestJS services, demonstrating true AI agent behavior integrated into your web framework.

### Tasks:

- [ ] Switch to git branch `main` (`git checkout main`)
- [ ] Checkout git status/branch `git status` observe - are you on correct branch 'main'?
- [ ] Checkout new feature branch `git checkout -b 60000-openai-integration-nestjs`
- [ ] Create OpenAI service in NestJS (using lessons from Section 4)
- [ ] Define function schemas that call your NestJS services (not external APIs)
- [ ] Implement function calling logic
- [ ] Create basic chat endpoint
- [ ] Test AI agent decision making
- [ ] Add conversation context management
- [ ] commit changes `git add .` then `git commit -am "Section 6: OpenAI integration with NestJS complete"`
- [ ] push to remote repo `git push` -
- [ ] create pull request (when you push to new branch you will get url to create pull request)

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
