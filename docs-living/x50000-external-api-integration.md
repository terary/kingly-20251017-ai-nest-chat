# External API Integration into NestJS

### Take the knowledge from standalone scripts and integrate weather and stock APIs into proper NestJS services with endpoints you can call via HTTP.

### 1. pre setup

First step is to copy the folder _TEMPLATE_ into '50000-external-api-integration.md'.

Second step, copy the content of the document into the 00000-feature-overview.md file.

**What we're going to do:** Take the knowledge from standalone scripts and integrate weather and stock APIs into proper NestJS services with endpoints you can call via HTTP.

**What to expect:** Working REST API endpoints that return real weather and stock data with proper error handling and TypeScript types.

### Tasks:

- [ ] Switch to git branch `main` (`git checkout main`)
- [ ] Checkout git status/branch `git status` observe - are you on correct branch 'main'?
- [ ] Checkout new feature branch `git checkout -b 50000-external-api-integration`
- [ ] Create WeatherService using lessons from standalone script
- [ ] Create StockService using lessons from standalone script
- [ ] Add weather and stock controllers with endpoints
- [ ] Implement proper DTOs and validation
- [ ] Add comprehensive unit tests with mocks
- [ ] Apply authentication to all endpoints
- [ ] commit changes `git add .` then `git commit -am "Section 5: External API integration complete"`
- [ ] push to remote repo `git push` -
- [ ] create pull request (when you push to new branch you will get url to create pull request)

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
