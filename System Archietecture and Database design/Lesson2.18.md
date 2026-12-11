# 3. Lesson 2.18 — Final Project Architecture & Database Review


Our goal is to verify that you can explain the complete architecture and database design of the AI Skill & Career Management Platform before we begin implementation.

## 3.18.1 Final Technology Stack
Let's review the technologies we selected.
|Technology	|Role in our project|
|-----------|-------------------|
|React	|Frontend development|
|Spring Boot|Backend development|
|PostgreSQL	|Relational database|
|Gemini API	|AI-powered functionality|
|Spring Security|Application security|
|JWT|Authentication|
|Spring Data JPA|	Database interaction|
|Hibernate|ORM implementation|
|Git & GitHub|Version control and collaboration|
|Docker	|Application containerization|
|CI/CD|Automated testing and deployment|

Our overall architecture:

<img src="./Phase2_Images/Phase2.18_Fig1.PNG" alt="Phase2.18 Fig1"/>

## 3.18.2 Final Database Tables Review
We previously designed the following main database tables.
|No.	|Table	|Purpose|
|-------|-------|-------|
|1	|`users`	|Stores user information|
|2	|`skills`	|Stores available skills|
|3	|`careers`	|Stores career paths|
|4	|`assessments`	|Stores assessment information|
|5	|`assessment_results`	|Stores student assessment attempts/results|
|6	|`learning_resources`	|Stores learning materials|
|7	|`recommendations`	|Stores career and learning recommendations|
|8	|`user_skills`	|Connects users with skills|
|9	|`career_skills`	|Connects careers with required skills|

Additional tables such as `assessment_questions` and `answer_options` can support the assessment functionality.

### Important Primary Keys
|Table	|Primary Key|
|-------|-----------|
|`users`	|`user_id`|
|`skills`	|`skill_id`|
|`careers`	|`career_id`|
|`assessment_results`|	`result_id`|

### Important Foreign Keys
Examples:
- `assessment_results.user_id` references `users.user_id`.
- `assessment_results.assessment_id` references `assessments.assessment_id`.
- `user_skills.user_id` references `users.user_id`.
- `user_skills.skill_id` references `skills.skill_id`.

Remember: Primary keys uniquely identify records, while foreign keys establish relationships between tables.

## 3.18.3 Final Database Relationships Review
These are the important relationships we discussed.
|Relationship	|Type|
|---------------|----|
|User → Assessment|	One-to-Many|
|Assessment → Assessment Result|	One-to-Many|
|User → Skill|	Many-to-Many|
|Career → Skill|	Many-to-Many|
|Assessment Result → Recommendation|	One-to-Many|
|Career → Learning Resource|	One-to-Many|

For Many-to-Many relationships, we use junction tables:
- `user_skills`
- `career_skills`

An important design decision we made was to create a separate `UserSkill` entity because we need to store additional information such as `proficiencyLevel`.

## 3.18.4 Final Spring Boot Entity Mapping Review
We learned how to map PostgreSQL tables to Java entities using JPA.

Important annotations:
|Annotation	|Purpose|
|-----------|-------|
|@Entity	|Marks a Java class as a JPA entity|
|@Table	|Specifies the database table|
|@Id	|Defines the primary key|
|@GeneratedValue|	Configures generated IDs|
|@Column	|Maps a field to a database column|
|@ManyToOne	|Defines Many-to-One relationships|
|@OneToMany	|Defines One-to-Many relationships|
|@JoinColumn	|Specifies the foreign key column|
|@OneToOne	|Defines One-to-One relationships|

We also learned:
- Use `mappedBy` on the inverse side of a bidirectional relationship.
- Use DTOs instead of directly exposing entities.
- Avoid exposing `passwordHash`.
- Use repositories extending `JpaRepository`.
- Use `LocalDateTime` for date and time fields where appropriate.

## 3.18.5 Final API Architecture Review
Here are our proposed API endpoint groups.
|Module	|Example endpoint|
|-------|----------------|
|Authentication	|`POST /api/v1/auth/login`|
|User	|`GET /api/v1/users/me`|
|Skills	|`GET /api/v1/skills`|
|Careers	|`GET /api/v1/careers`|
|Assessments	|`POST /api/v1/assessments`|
|Assessment Results	|`GET /api/v1/assessment-results/me`|
|AI Recommendations|	`POST /api/v1/ai/career-recommendations`|
|Skill Gap Analysis	|`POST /api/v1/ai/skill-gap-analysis`|

These are planned API contracts; implementation will come later.

## 3.18.6 Final Security Review
Before implementing our project, remember these principles:
1. Store password hashes, never plain-text passwords.
2. Use JWT authentication for protected API requests.
3. Apply authorization checks to resources belonging to individual users.
4. Keep Gemini API credentials on the backend.
5. Validate user inputs.
6. Use HTTPS in production.
7. Never expose sensitive database information through API responses.
8. Keep secrets outside GitHub source code.

## 3.18.7 Final AI Integration Review
Our AI integration follows this architecture:
```
React
  |
  v
AIController
  |
  v
AIService
  |
  +------> PostgreSQL
  |
  v
PromptBuilder
  |
  v
GeminiClient
  |
  v
Gemini API
  |
  v
AIService
  |
  v
React (JSON Response)
```

The three main AI functionalities are:
- Career recommendations.
- Skill gap analysis.
- Personalized learning roadmaps.

We will validate Gemini's output before using it in our application. AI-generated recommendations should be treated as guidance, not guaranteed career outcomes.
