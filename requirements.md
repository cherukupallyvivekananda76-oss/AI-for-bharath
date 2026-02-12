# Bharat Skills Copilot — Requirements

Bharat Skills Copilot is a friendly AI mentor for students and young professionals in India who want a clear path to real tech jobs. It asks about the learner’s background, skills, interests, and constraints, then builds a realistic 6–12 month plan with projects they can actually complete. The goal is clarity, confidence, and steady progress.

## Problem statement
Many students in Tier‑2/3 colleges, ITIs, and non‑elite institutes are unsure which skills to learn for the jobs they want. They see too many courses and mixed advice, but no clear direction that fits their level, time, or budget.

Most career platforms give the same guidance to everyone and are often English‑first. They do not account for local language comfort, limited internet, or the need to learn while studying or working part‑time.

Because of this, learners either jump between random topics or give up, even though they have the potential to do more with the right guidance.

## Goals and scope (MVP)
**What the MVP will do**
- Create a simple profile for each learner (education, skills, interests, constraints).
- Suggest 1–2 realistic target roles (e.g., junior AI/ML engineer, full‑stack web developer).
- Generate a 6–12 month roadmap broken into phases or months.
- Suggest practical project ideas tied to the roadmap.
- Run weekly check‑ins and update the roadmap based on progress.

**What the MVP will not do yet**
- Support all roles and industries across India.
- Integrate with college portals, job platforms, or paid course providers.
- Provide certification, assessments, or proctored exams.
- Offer full offline use or advanced multilingual support (beyond simple mixed language responses).

## User personas
### Persona 1: Tier‑2/3 CSE/IT student (2nd year)
- **Background:** Studying CSE/IT, knows basic programming, has limited project experience.
- **Pain points:** Unsure which stack to focus on, confused by online advice, has limited weekly time.
- **What they want:** A clear roadmap, small projects that build confidence, and a target role that feels realistic.

### Persona 2: ITI / diploma learner
- **Background:** Practical learner with hands‑on skills, wants to enter tech or digital roles.
- **Pain points:** Doesn’t know the right path into software roles, prefers simple explanations, limited English comfort.
- **What they want:** A step‑by‑step plan, project ideas they can build with modest resources, and guidance in simple language.

### Persona 3: Early‑career professional switching roles
- **Background:** 1–3 years of work in a non‑tech or support role, wants to move into AI/data/web.
- **Pain points:** Limited time after work, unsure what is realistic in 12 months, needs structure.
- **What they want:** A practical roadmap that fits 5–8 hours/week, with clear milestones and outcomes.

## User stories / use cases
- **As a student**, I want to create a simple profile so that the copilot can understand my background.
- **As a learner**, I want a roadmap for a realistic role so that I know what to learn first and next.
- **As a user**, I want project ideas tied to my roadmap so that I can build a portfolio.
- **As a learner**, I want weekly check‑ins so that my plan stays updated to my progress.
- **As a user**, I want a basic progress view so that I can see how far I’ve come.

## Functional requirements
### Onboarding & profile
1. The system should let the user enter education level, branch, year, and current skills.
2. The system should capture interests (AI, web, cloud, data) and constraints (time/week, budget, language comfort, internet quality).
3. The system should store the profile and allow the user to edit it later.

### Roadmap generation
1. The system should suggest 1–2 realistic target roles based on the profile.
2. The system should generate a 6–12 month roadmap with phases or monthly milestones.
3. The system should include clear topics for each phase, in simple language.
4. The system should save the roadmap and allow the user to view it anytime.

### Project suggestion
1. The system should provide 2–4 project ideas aligned with the chosen role and roadmap stage.
2. Each project should include a short, simple description and expected outcome.

### Weekly check‑ins & updates
1. The system should prompt the user weekly for completed tasks and blockers.
2. The system should update the roadmap based on reported progress.
3. The system should keep a history of check‑ins and roadmap versions.

### Basic SkillGraph behaviour
1. The system should use a curated SkillGraph that links roles → skills → learning units → projects.
2. The system should ensure the roadmap and projects are grounded in this SkillGraph.
3. The system should allow manual updates to the SkillGraph by the admin/team.

## Non‑functional requirements
- The UI should be simple and responsive on low‑end devices.
- The language should be easy to understand, with optional mixed‑language support.
- The system should respond reasonably fast on typical mobile internet.
- The system should avoid collecting unnecessary personal data.
- The system should keep AI usage costs low with basic rate limits and prompt size controls.

## Assumptions and constraints
- The team and time are limited (hackathon scope).
- The SkillGraph is manually curated for a small set of roles.
- External integrations (college portals, job boards) are out of scope for MVP.
- The MVP targets 1–2 learner segments and 1–2 roles only.
