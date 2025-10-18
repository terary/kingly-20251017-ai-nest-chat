# Project Setup & Basic NestJS Foundation

### Initialize a new NestJS project with TypeScript configuration, environment management, and basic project structure.

### 1. pre setup

First step is to copy the folder _TEMPLATE_ to '10000-setup-nest-env-git.md'.

Second step, copy the content of the document into the 00000-feature-overview.md file.

**What we're going to do:** Initialize a new NestJS project with TypeScript configuration, environment management, and basic project structure.

**What to expect:** A working NestJS application that starts up successfully, loads environment variables, and provides a health check endpoint.

### Tasks:

- [ ] clone repo `git clone https://github.com/terary/kingly-20251017-ai-nest-chat`
- [ ] create branch `10000-setup-nest-env-git` (use `git branch -r 10000-setup-nest-env-git`).
- [ ] Initialize NestJS project with CLI
- [ ] Set up environment variable management
- [ ] Set up Winston logging system
- [ ] Create basic health check endpoint
- [ ] Initialize Git repository with proper .gitignore
- [ ] commit changes `git add .` then `git commit -am "Section 1: Project setup complete"`
- [ ] push to remote repo `git push` -
- [ ] create pull request (when you push to new branch you will get url to create pull request)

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
