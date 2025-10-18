# Authentication & Basic API Endpoints

### Add simple API key authentication and create a "parrot" endpoint that echoes messages back - our first real API endpoint with security.

### 1. pre setup

First step is to copy the folder _TEMPLATE_ into '20000-auth-parrot-endpoints.md'.
Second step, copy the content of the document into the 00000-feature-overview.md file.

**What we're going to do:** Add simple API key authentication and create a "parrot" endpoint that echoes messages back - our first real API endpoint with security.

**What to expect:** Working authentication middleware that protects endpoints and a simple API you can test with curl commands.

### Tasks:

- [ ] Switch to git branch `main` (`git checkout main`)
- [ ] Checkout git status/branch `git status` observe - are you on correct branch 'main'?
- [ ] Checkout new feature branch `git checkout -b 20000-auth-parrot-endpoints`
- [ ] Create API key authentication middleware
- [ ] Implement parrot endpoint (GET and POST methods)
- [ ] Create curl test scripts
- [ ] Test authentication (should reject without API key)
- [ ] commit changes `git add .` then `git commit -am "Section 2: Authentication and parrot endpoints complete"`
- [ ] push to remote repo `git push` -
- [ ] create pull request (when you push to new branch you will get url to create pull request)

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
