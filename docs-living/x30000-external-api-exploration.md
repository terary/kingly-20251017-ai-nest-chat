# External API Exploration (Standalone Scripts)

### Learn weather and stock APIs by creating standalone TypeScript scripts that test them independently of any web framework.

### 1. pre setup

First step is to copy the folder _TEMPLATE_ into '30000-external-api-exploration.md'.

Second step, copy the content of the document into the 00000-feature-overview.md file.

**What we're going to do:** Learn weather and stock APIs by creating standalone TypeScript scripts that test them independently of any web framework.

**What to expect:** Working scripts that fetch real weather and stock data, handle errors gracefully, and help you understand API response formats before integrating into NestJS.

### Tasks:

- [ ] Switch to git branch `main` (`git checkout main`)
- [ ] Checkout git status/branch `git status` observe - are you on correct branch 'main'?
- [ ] Checkout new feature branch `git checkout -b 30000-external-api-exploration`
- [ ] Create standalone weather API test script
- [ ] Create standalone stock API test script
- [ ] Add comprehensive error handling
- [ ] Test different cities and stock symbols
- [ ] Create utility functions for parsing responses
- [ ] commit changes `git add .` then `git commit -am "Section 3: External API exploration complete"`
- [ ] push to remote repo `git push` -
- [ ] create pull request (when you push to new branch you will get url to create pull request)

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
