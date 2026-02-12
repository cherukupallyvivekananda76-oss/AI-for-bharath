# Bharat Skills Copilot — Design

This document explains the system design for Bharat Skills Copilot. It covers the main components, how data flows, and how the AI layer is used to generate and update personalised roadmaps.

## High‑level system overview
The system has four main parts: a web frontend, a backend API, an AI/LLM layer, and data storage. The frontend is where users create a profile, view their roadmap, and chat with the copilot. The backend handles requests, keeps user data, and coordinates calls to the AI.

The AI/LLM layer (via AWS, such as Amazon Bedrock) turns user profiles and the SkillGraph into roadmaps and explanations. The SkillGraph is a structured map of roles, skills, learning units, and projects. It keeps the AI grounded in realistic paths.

Data storage keeps user profiles, roadmaps, and check‑ins. It also stores the SkillGraph itself. The backend reads and writes data here and provides responses to the frontend.

## Architecture components
### Frontend
- A simple web app (mobile‑friendly) where users:
  - Sign in and create their profile.
  - View the recommended roles and roadmap.
  - See project ideas and progress.
  - Do weekly check‑ins in simple language.

### Backend / API
- A service that:
  - Receives profile and check‑in data from the frontend.
  - Reads the SkillGraph and user history.
  - Calls the AI service with the right context.
  - Stores the roadmap and progress updates.

### AI / LLM layer (AWS)
- Uses Amazon Bedrock (or similar AWS LLM service) to:
  - Generate an initial roadmap from a profile.
  - Suggest projects and explain them simply.
  - Update the roadmap based on weekly progress.
- The prompts are grounded in the SkillGraph to avoid random or unrealistic advice.

### Data storage
- **User data**: profiles, roadmaps, check‑ins (DynamoDB or RDS).
- **SkillGraph**: roles, skills, learning units, and projects (JSON in S3 or a small database).
- **Logs**: basic request and response logs for debugging and improvement.

## Data model (high‑level)
- **User**: basic profile (education, skills, interests, constraints).
- **Role**: target job role (e.g., junior AI/ML engineer).
- **Skill**: a specific capability (e.g., Python, SQL, React).
- **LearningUnit / Topic**: a small learning block tied to a skill.
- **Project**: a practical project idea tied to skills and roles.
- **Roadmap**: a plan for a user, linked to a role.
- **RoadmapPhase / Milestone**: chunks of the roadmap (monthly or phase‑based).
- **CheckIn**: weekly progress updates from the user.

Relationships (simple view):
- A **Role** requires many **Skills**.
- A **Skill** is covered by multiple **LearningUnits**.
- A **Project** uses a set of **Skills** and fits a **Role**.
- A **Roadmap** belongs to one **User** and one **Role**.
- A **Roadmap** has multiple **RoadmapPhases**.
- A **User** has many **CheckIns**.

## Key flows / sequence descriptions
### User onboarding and profile creation
1. The user fills a short form in the frontend.
2. The frontend sends the profile to `POST /api/profile`.
3. The backend stores the profile in the database.
4. The backend sends the profile (plus a small SkillGraph summary) to the AI layer to prepare for roadmap generation.

### Generating the initial roadmap
1. The frontend triggers `POST /api/roadmap/generate`.
2. The backend loads the user profile and SkillGraph.
3. The backend calls the AI with:
   - User profile and constraints.
   - Target roles available in the MVP.
   - SkillGraph nodes relevant to those roles.
4. The AI returns a 6–12 month roadmap and suggested projects.
5. The backend stores the roadmap and returns it to the frontend.

### Weekly check‑in and roadmap update
1. The user submits a weekly check‑in via the UI.
2. The frontend calls `POST /api/checkin`.
3. The backend stores the check‑in and loads the current roadmap.
4. The backend calls the AI with:
   - The user’s progress and blockers.
   - The current roadmap and phase.
   - Relevant SkillGraph nodes.
5. The AI returns an updated roadmap (or adjustments to the next phase).
6. The backend saves the updated roadmap and returns it to the frontend.

## Prompting and AI behaviour
- Prompts include:
  - The user profile and constraints (time, budget, language comfort).
  - The target roles and allowed skills from the SkillGraph.
  - The current roadmap (for updates).
- The AI is instructed to:
  - Suggest only skills and projects that exist in the SkillGraph.
  - Keep the plan realistic for 5–10 hours/week.
  - Use simple explanations and optional mixed‑language phrasing.
- This grounding reduces hallucinations and keeps the advice practical for Bharat students.

## API design (rough)
- `POST /api/profile` — Create or update a user profile.
- `POST /api/roadmap/generate` — Generate a roadmap for a user.
- `GET /api/roadmap` — Fetch the current roadmap.
- `POST /api/checkin` — Submit weekly progress and update the roadmap.
- `GET /api/projects` — Get project ideas for the current phase.

## Future extensions
### Integrations
- **College portals**: import academic data and attendance to tailor time‑wise plans.
- **Skilling platforms**: link to curated learning content (NSDC or similar).
- **Job platforms**: map roadmaps to live job openings and required skills.

### Scaling roles, languages, and reach
- Add more roles (cloud, cybersecurity, QA, data engineering).
- Expand language support beyond Hinglish to Telugu, Tamil, Marathi, and more.
- Support more learner segments such as non‑CS backgrounds.

### SkillGraph OS
Over time, the SkillGraph can become a shared service used by many apps. The Copilot would be one UI on top of a broader “Bharat SkillGraph OS” that continuously updates roles, skills, and projects based on market needs.
