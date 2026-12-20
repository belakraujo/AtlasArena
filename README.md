# Atlas Arena — Project Definition & Development Plan

**Project type:** Competitive geography gaming platform with AI  
**Primary mode:** AI Country Guesser  
**Default language:** English  
**Visual identity:** Dark gaming UI, neon accents, interactive maps and animated feedback  
**Account system:** Required  
**Architecture:** Modular monolith  
**Frontend:** React + TypeScript + Vite  
**Backend:** NestJS + Node.js  
**Database:** PostgreSQL + Prisma  

---

# 1. Product vision

Atlas Arena is a competitive geography gaming platform where players challenge an adaptive AI in geography-based games.

The main experience is AI Country Guesser:

1. The player secretly chooses a country.
2. Atlas AI asks up to 10 strategic questions.
3. The player responds with Yes, No, Maybe / Partially, or I don't know.
4. Atlas uses the answers to eliminate possible countries.
5. The AI attempts to guess the selected country.
6. The result is displayed on an animated victory or defeat screen.
7. The game result is saved to the player's profile and leaderboard.

The experience should feel like playing a polished online game, not interacting with a generic chatbot.

## Product goals

- Demonstrate advanced React and TypeScript skills.
- Demonstrate integration with an AI service.
- Build a reliable game engine with deterministic rules.
- Create a polished, responsive and interactive interface.
- Demonstrate authentication, database modeling and API design.
- Implement testing, CI/CD and deployment.
- Build a project suitable for an international frontend engineering portfolio.

---

# 2. Game modes

## Mode 1 — AI Country Guesser

**Priority: MVP — main feature**

The player thinks of a country, and the AI tries to discover it.

### Game rules

- Maximum of 10 questions.
- Answers: Yes, No, Maybe / Partially, I don't know.
- The AI must adapt its next question to the remaining candidates.
- Unknown answers do not eliminate candidates.
- Maybe answers must be treated as uncertain, not automatically as Yes or No.
- The AI can attempt a guess before the tenth question when confidence is sufficient.
- If the guess is wrong, the game continues if questions remain.
- If the AI fails to guess within the limit, the player wins.

### Game screens

**A. Game introduction**
- Atlas AI character.
- Short explanation of the rules.
- Start game button.
- Difficulty selection, potentially in a later release.

**B. Active game**
- AI character and animated reactions.
- Current question number.
- Question displayed prominently.
- Four answer options.
- Progress indicator.
- Previous answers displayed as clues.
- Candidate count or investigation progress.
- Smooth transitions between questions.

**C. AI guessing**
- Dramatic transition.
- AI thinking animation.
- Country name, flag and image.
- Confirmation from the player.

**D. Victory / defeat**
- YOU WIN or ATLAS WINS.
- Country revealed.
- Animated celebration.
- Questions used.
- Game duration.
- Points earned.
- Play again button.
- Link to player profile and leaderboard.

## Mode 2 — Country Battle

**Priority: MVP, after Country Guesser**

A competitive geography quiz between the player and AI.

- Five rounds per game.
- Multiple-choice questions.
- Three difficulty levels: Easy, Medium and Hard.
- Both competitors receive equivalent questions.
- Score comparison.
- Final winner screen.

## Mode 3 — Daily Challenge

**Priority: Post-MVP**

- A shared daily geography challenge.
- Same challenge for all players.
- Daily leaderboard.
- Streak tracking.
- Historical performance.

## Mode 4 — World Explorer

**Priority: Future release**

- Interactive world map.
- Country identification challenges.
- Geographic quizzes.
- Progressive challenges by region.

---

# 3. AI Country Guesser — technical design

This is the most important technical part of Atlas Arena.

We should not simply send the player's answers to an LLM and ask it to guess. That approach can produce contradictory questions, incorrect geographical facts and inconsistent results.

Instead, we will use a hybrid architecture.

## 3.1 Country knowledge base

Create a structured database containing countries and their geographic attributes.

Example attributes:

| Attribute | Example |
|---|---|
| Name | Laos |
| Continent | Asia |
| Region | Southeast Asia |
| Landlocked | Yes |
| Population | Approximate value |
| Borders | China, Vietnam, Cambodia, Thailand, Myanmar |
| Former Soviet Union | No |
| Government type | Republic |
| Major religions | Buddhism, others |
| Official languages | Lao |

We should use a verified country dataset as our source of truth and maintain a clear update process.

The system should support:
- Countries with multiple official languages.
- Countries with disputed or ambiguous geographic classifications.
- Different interpretations of religious and cultural attributes.
- Population values with a reference date.
- Unknown or incomplete attributes.

## 3.2 Question Engine

The Question Engine is responsible for selecting the next question.

It should:
- Track all possible countries.
- Eliminate countries based on reliable answers.
- Avoid asking questions that have already been answered.
- Prefer questions that divide the remaining candidates effectively.
- Account for Maybe and I don't know responses.
- Detect when the remaining candidates are insufficiently distinguishable.

For example:

If 150 countries remain, asking whether the country is in Asia could eliminate many candidates.

If only 8 countries remain, asking whether the country borders China may be more useful.

This can be implemented using information gain and candidate filtering.

## 3.3 AI Reasoning Layer

The LLM is responsible for the conversational experience.

It can:
- Phrase questions naturally.
- Generate short reactions to answers.
- Explain the reasoning behind a guess.
- Decide when to attempt a guess based on the engine's candidate set and confidence.
- Make the game feel like an intelligent opponent.

It must not invent geographic facts or independently decide whether an answer is correct.

The backend validates every proposed question and guess.

## 3.4 Game Engine

The Game Engine is the authority for game rules.

Responsibilities:
- Start and finish games.
- Record answers.
- Validate question limits.
- Update candidate countries.
- Manage guesses.
- Calculate results and scores.
- Prevent invalid state transitions.
- Save game history.

The game engine must work even if the LLM provider is unavailable.

## 3.5 Handling inconsistent answers

An important lesson from our demonstration: a sequence of answers may leave no country that satisfies all the clues.

For example, a country cannot be both landlocked and have a coastline under the same definition.

The system must detect this situation.

Possible responses:
- Ask the player to review a previous answer.
- Explain which answers appear contradictory.
- Offer to mark an answer as uncertain.
- Continue with a reduced-confidence guess if appropriate.

Never silently invent a country that fits the clues.

---

# 4. Technology stack

| Area | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Components | shadcn/ui |
| Animation | Framer Motion |
| Routing | React Router |
| Server state | TanStack Query |
| Client state | Zustand |
| Forms | React Hook Form + Zod |
| Backend | NestJS |
| Runtime | Node.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT + refresh tokens |
| AI integration | LLM API through backend |
| Frontend tests | Vitest + React Testing Library |
| Backend tests | Jest |
| End-to-end tests | Playwright |
| Infrastructure | Docker + Docker Compose |
| CI/CD | GitHub Actions |
| Frontend deployment | Vercel |
| Backend deployment | Cloud hosting |

We will use a modular monolith instead of microservices. This is simpler to develop, test and maintain while still allowing us to demonstrate good architecture.

---

# 5. Application architecture

## Frontend structure

```text
frontend/
  src/
    app/
      router/
      providers/
    components/
      ui/
      layout/
    features/
      authentication/
      country-guesser/
      country-battle/
      leaderboard/
      profile/
    hooks/
    services/
      api/
    store/
    types/
    utils/
    pages/
    assets/
```

The main features should be independent modules.

For example, the Country Guesser feature will contain its own:
- Game screen.
- Question component.
- Answer options.
- Clue history.
- AI avatar.
- Guess confirmation.
- Result screen.
- Hooks and types.

## Backend structure

```text
backend/
  src/
    auth/
    users/
    players/
    games/
    ai/
    countries/
    question-engine/
    leaderboard/
    achievements/
    common/
    database/
```

The backend modules should have clear responsibilities and communicate through well-defined services.

## Database entities

Initial entities:

- User
- PlayerProfile
- Country
- CountryAttribute
- Game
- GameAnswer
- GameGuess
- LeaderboardEntry
- Achievement
- PlayerAchievement

The game history should be persistent so users can revisit their previous matches.

---

# 6. Development roadmap

We will develop the project in phases. Each phase must have a working deliverable before we move on.

## Phase 0 — Product and architecture

**Goal:** Establish the project's foundation.

Tasks:
- [ ] Create the GitHub repository `atlas-arena`.
- [ ] Create the README.
- [ ] Define product requirements.
- [ ] Define MVP scope.
- [ ] Document game rules.
- [ ] Define architecture.
- [ ] Design initial database schema.
- [ ] Document API contracts.
- [ ] Create initial GitHub issues.

**Deliverable:** Complete technical documentation and an organized repository.

## Phase 1 — Visual identity and UI prototype

**Goal:** Build the complete visual experience before implementing the game logic.

Tasks:
- [ ] Define color palette and typography.
- [ ] Create design tokens.
- [ ] Build the main layout.
- [ ] Create landing page.
- [ ] Create login and registration screens.
- [ ] Create game introduction screen.
- [ ] Create active game screen.
- [ ] Create answer history component.
- [ ] Create AI thinking animation.
- [ ] Create victory screen.
- [ ] Create defeat screen.
- [ ] Make the experience responsive.

**Deliverable:** A navigable frontend prototype with mocked game data.

Important: We should reproduce the visual experience we tested, including the dramatic final reveal and result screen.

## Phase 2 — Backend foundation and authentication

**Goal:** Make the application capable of identifying and storing players.

Tasks:
- [ ] Configure NestJS.
- [ ] Configure PostgreSQL.
- [ ] Configure Prisma.
- [ ] Create database migrations.
- [ ] Implement user registration.
- [ ] Implement login.
- [ ] Implement JWT authentication.
- [ ] Implement refresh tokens.
- [ ] Create player profiles.
- [ ] Implement protected routes.
- [ ] Add backend tests.

**Deliverable:** Users can register, log in and access their profiles.

## Phase 3 — Country database and game engine

**Goal:** Implement the game independently of the AI provider.

Tasks:
- [ ] Import and validate country data.
- [ ] Define country attributes.
- [ ] Implement candidate filtering.
- [ ] Implement answer handling.
- [ ] Implement Maybe and Unknown behavior.
- [ ] Implement question selection.
- [ ] Implement question limit.
- [ ] Implement guess validation.
- [ ] Implement game state transitions.
- [ ] Detect contradictory answers.
- [ ] Implement deterministic scoring.
- [ ] Write unit tests for game rules.

**Deliverable:** A fully functional Country Guesser engine using simulated AI responses.

This is a critical milestone. We should be able to play the complete game without any LLM integration.

## Phase 4 — AI integration

**Goal:** Turn the deterministic engine into an adaptive AI opponent.

Tasks:
- [ ] Select and configure the LLM provider.
- [ ] Store API credentials securely.
- [ ] Create the AI service in NestJS.
- [ ] Define structured AI response schemas.
- [ ] Implement natural-language question generation.
- [ ] Implement contextual reactions.
- [ ] Implement guess explanations.
- [ ] Validate all AI outputs against the game engine.
- [ ] Handle API errors and timeouts.
- [ ] Add rate limiting and usage controls.
- [ ] Test the AI with different countries and answer combinations.

**Deliverable:** Atlas AI can play complete games with adaptive questions and validated guesses.

## Phase 5 — Full frontend integration

**Goal:** Connect the UI to the real backend.

Tasks:
- [ ] Connect authentication.
- [ ] Connect game creation.
- [ ] Connect question retrieval.
- [ ] Connect answer submission.
- [ ] Connect guess confirmation.
- [ ] Connect game results.
- [ ] Implement loading and error states.
- [ ] Add animations and transitions.
- [ ] Persist and restore active games where appropriate.
- [ ] Test the complete experience on desktop and mobile.

**Deliverable:** A complete playable AI Country Guesser.

## Phase 6 — Profiles and competitive features

**Goal:** Make the platform feel like a real gaming product.

Tasks:
- [ ] Create player profile page.
- [ ] Store match history.
- [ ] Implement player statistics.
- [ ] Create global leaderboard.
- [ ] Implement points and achievements.
- [ ] Add player rankings.
- [ ] Create daily activity tracking.

**Deliverable:** Players can track their progress and compete.

## Phase 7 — Country Battle

**Goal:** Add a second playable game mode.

Tasks:
- [ ] Create question database.
- [ ] Implement difficulty levels.
- [ ] Implement five-round matches.
- [ ] Implement AI opponent scoring.
- [ ] Create results screen.
- [ ] Add match history.
- [ ] Integrate with player statistics.

**Deliverable:** A second complete game mode.

## Phase 8 — Quality, deployment and portfolio

**Goal:** Prepare Atlas Arena for public use and portfolio presentation.

Tasks:
- [ ] Add end-to-end tests.
- [ ] Audit accessibility.
- [ ] Optimize frontend performance.
- [ ] Review security.
- [ ] Configure production environment.
- [ ] Configure CI/CD.
- [ ] Deploy frontend.
- [ ] Deploy backend.
- [ ] Deploy database.
- [ ] Document environment setup.
- [ ] Create screenshots and demo video.
- [ ] Write final technical documentation.

**Deliverable:** Publicly accessible Atlas Arena with a professional GitHub repository.

---

# 7. Division of responsibilities

We will work as a small engineering team, with clear ownership of each area.

| Responsibility | Owner | Main activities |
|---|---|---|
| Product and architecture | Me + ChatGPT | Requirements, technical decisions, planning |
| Frontend | Me | React, TypeScript, UI, animations, integration |
| Backend | Me + ChatGPT | NestJS, API, authentication, database |
| AI engineering | Me + ChatGPT | Question engine, LLM integration, validation |
| QA | Me + ChatGPT | Test plans, edge cases, automated tests |
| DevOps | Me + ChatGPT | Docker, GitHub Actions, deployment |

## How we will work together

**My responsibility:**
- Write and understand the code.
- Implement the features.
- Run the application.
- Test functionality.
- Commit changes.
- Make technical decisions with an understanding of the trade-offs.

**ChatGPT's responsibility:**
- Act as a technical lead and development mentor.
- Break down each phase into small tasks.
- Help define architecture and implementation details.
- Review code and identify bugs.
- Suggest improvements.
- Help create tests.
- Explain unfamiliar concepts.
- Review pull requests and implementation decisions.

I should not simply copy code without understanding it. The goal is to build a project I can confidently explain in an international technical interview.

---

# 8. GitHub workflow

We will use GitHub Issues and Pull Requests to simulate a professional development workflow.

Suggested labels:

- `frontend`
- `backend`
- `ai`
- `database`
- `testing`
- `devops`
- `documentation`
- `bug`
- `enhancement`

Branch naming:

```text
main
develop
feature/authentication
feature/country-guesser-ui
feature/question-engine
feature/ai-integration
bugfix/game-state-validation
```

Commit examples:

```text
feat: add country guesser question screen
feat: implement candidate filtering
feat: add AI guess validation
test: add question engine unit tests
fix: prevent duplicate game answers
docs: update API documentation
```

Each feature should have:
1. A clear requirement.
2. A small implementation task.
3. Tests.
4. Code review.
5. A merge into the development branch.

---

# 9. MVP scope and priorities

We should resist the temptation to build everything at once.

| Feature | MVP |
|---|---|
| Registration and login | Yes |
| Player profile | Yes |
| AI Country Guesser | Yes |
| Country database | Yes |
| Adaptive question engine | Yes |
| LLM integration | Yes |
| Victory and defeat screens | Yes |
| Game history | Yes |
| Basic leaderboard | Yes |
| Country Battle | After main mode |
| Daily Challenge | Future |
| World Explorer | Future |
| Achievements | Future |
| Multiplayer | Future |

**Definition of MVP complete:**

A user can register, start a Country Guesser match, answer up to 10 questions, see Atlas make a validated guess, confirm the result, and have the game saved to their profile.

---

# 10. Success criteria

The project should demonstrate:

- Advanced React and TypeScript usage.
- Reusable and maintainable components.
- State management for complex interactions.
- API integration and asynchronous states.
- Backend architecture with NestJS.
- Relational database modeling.
- AI integration with structured outputs.
- Deterministic business logic.
- Automated testing.
- GitHub Actions and deployment.
- Responsive and accessible design.
- Internationalization readiness.

The application should default to English, but its architecture should support additional languages.

---

# 11. Immediate next steps

We should not start implementing all the phases immediately.

Our first sprint should be:

1. Create the `atlas-arena` repository.
2. Create the project documentation.
3. Define the detailed Country Guesser game rules.
4. Define the database schema.
5. Create the initial React frontend.
6. Build the visual prototype of the game screens.

**First milestone:** A polished, navigable Atlas Arena interface with the complete Country Guesser experience simulated using mock data.

After that, we will build the real game engine and integrate it with the frontend.

The AI integration comes after the engine works reliably.

---

**Final product direction:** Atlas Arena should feel like a small, polished gaming startup product, with AI Country Guesser as its signature feature and Country Battle as its second game mode.
