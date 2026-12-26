1. Project Overview
    This is a Portfolio Building Web Application, it will allow me to create profiles/login to create my website portfolio.

    This system is aimed at approaching the process of having to create a portfolio from the sketch, coding your own website, as young professionals or students constantly stack up projects, the process of having to code in your new project is avoidable with the creating or the development of this system.

    Targeted user is me

2. Functional Requirements

Feature 1: [Feature Name]
User Story: As a student I want create a profile so that I can create a website portfolio

Acceptance Criteria (The Rules):
    WHEN the owner saves a project with a slug that already exists, THEN the system SHALL reject it and state why.
    WHEN the owner wants to create a profile with the same an existiing email address THEN the system SHALL refuse to create the profile and state why.
    WHEN the owner saves a project without a title or slug THEN the system SHALL to refuse to save the project and state why.
    


3. Non-Functional Requirements (System rules & Constraints)

    Tech Stack: Python & FastAPI for backend, React & TypeScript for frontend, PostgreSQL(Supabase) for the database.
    Security & Privacy: Every password is hashed and stored on Supabase, oly the owner can change their records, visitors cannot see the drafts, and which contact details are public(email, GitHub)
    Perfomamce: Approximately 95% of API requests respond within 500ms, excluding cold starts.
    Compatability: The system will work on a mobile device, usable by keyboard, images have alt text


4. Out of Scope (What it Will NOT Do)

    Multiple users
    Comments
    Blog
    Analytics
    Multiple designs (later)