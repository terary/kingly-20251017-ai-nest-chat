# OpenAI API Mastery (Standalone Scripts)

### Master OpenAI's API through progressive standalone scripts: basic synchronous calls, streaming responses, and function calling (AI Agent) - all independent of any web framework.

### 1. pre setup

First step is to copy the folder _TEMPLATE_ into '40000-openai-api-mastery.md'.

Second step, copy the content of the document into the 00000-feature-overview.md file.

**What we're going to do:** Master OpenAI's API through progressive standalone scripts: basic synchronous calls, streaming responses, and function calling (AI Agent) - all independent of any web framework. We are not using the NestJS app for this, we will integrate with that once this step is completed.

**What to expect:** Complete understanding of OpenAI integration patterns built step-by-step, culminating in a standalone script that demonstrates AI agent behavior with function calling.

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

### Section 4.5: OpenAI Mastery Complete

**Concluding Remarks:** Now that we've mastered OpenAI through standalone scripts, you understand:

- How to make basic OpenAI API calls with proper error handling
- The difference between complete and streaming responses
- How AI agents work through function calling
- How to build conversational AI with context and memory

**Key Achievement:** You have a complete AI agent script that demonstrates professional-level OpenAI integration patterns. This knowledge will transfer directly to NestJS integration in the next section.

**Ready for Next Step:** Section 5 will take these exact patterns and integrate them into your NestJS application, calling your own services instead of external APIs directly.

### Tasks:

- [ ] Switch to git branch `main` (`git checkout main`)
- [ ] Checkout git status/branch `git status` observe - are you on correct branch 'main'?
- [ ] Checkout new feature branch `git checkout -b 40000-openai-api-mastery`
- [ ] Create basic OpenAI script (Section 4.1)
- [ ] Create streaming OpenAI script (Section 4.2)
- [ ] Create function calling script (Section 4.3)
- [ ] Create complete AI agent script (Section 4.4)
- [ ] commit changes `git add .` then `git commit -am "Section 4: OpenAI API mastery complete"`
- [ ] push to remote repo `git push` -
- [ ] create pull request (when you push to new branch you will get url to create pull request)
