# Speak With Confidence — Project Specification

**Repository:** [armatharva/speak-with-confidence](https://github.com/armatharva/speak-with-confidence)  
**Document:** `project_specification.md`  
**Status:** Initial project specification

## 1. Project overview

### Project name
**Speak With Confidence**

### Problem
Children and teenagers who want to improve their English may not have consistent access to free, organized learning materials or opportunities to practice. This can be especially difficult for students with limited access to tutoring, reliable internet, or learning resources.

The initiative has already provided online English lessons to approximately 30 students across two programs: Infinity and Vizag. The website will make learning materials easier to access and help the initiative continue serving learners.

### Intended users
- **Public learners:** Children and teenagers who want free English lessons. They can use public learning materials without creating an account.
- **Program learners:** Students enrolled in the Infinity or Vizag program. They sign in to access public materials and the resources for their assigned program.
- **Administrator:** The initiative's administrator, who manages lessons, quizzes, program content, and learner accounts.

### Community benefit
The platform will provide free, reusable English-learning resources to students who may not have access to paid instruction. It will also give the initiative a central place to organize materials, support its existing learners, document its impact, and expand to future groups.

## 2. User roles and permissions

The first version has three roles. Public visitors do not need accounts. Program learners need accounts so the platform can restrict access to their assigned program. There will be one administrator.

### CRUD permissions

CRUD means Create, Read, Update, and Delete.

| Resource / action | Public visitor | Program learner | Administrator |
|---|---|---|---|
| Public lessons and resources | Read | Read | Create, Read, Update, Delete |
| Public quizzes and questions | Read and submit answers; score shown without a saved profile | Read and submit answers | Create, Read, Update, Delete |
| Assigned program content | No access | Read assigned program only | Create, Read, Update, Delete |
| Other program content | No access | No access | Create, Read, Update, Delete |
| Own account/profile | No account | Read and update limited account details | Create, Read, Update, deactivate |
| Other learner accounts | No access | No access | Create, Read, Update, deactivate |
| Own quiz-attempt history | Not saved to an account | Create attempts; Read own history | Read for support and basic reporting |
| Program assignments | No access | Read own assignment | Create, Read, Update, Delete |
| Public initiative pages | Read | Read | Create, Read, Update, Delete |

**Permission rules**
- Program learners can access only the program or programs assigned to their account.
- A learner cannot change their own role or program assignment.
- The administrator can manage all program assignments and learning content.
- Deactivating an account should prevent sign-in without unnecessarily exposing or publishing the learner's information.
- Permissions must be enforced on the server and in database access policies. Hiding a link or button is not security.
- Public quiz answers can be scored immediately, but public visitors' results are not attached to an identity or saved as a profile.

## 3. Essential features

### Public learning library
- Free lessons organized by level: Beginner, Intermediate, and Advanced.
- Topics include grammar, vocabulary, reading, listening, and writing.
- Each lesson can include a video, written explanation, examples, and downloadable worksheet or transcript.
- Lessons should be usable on phones and on slower internet connections.

### Quizzes
- Multiple-choice questions with automatic scoring.
- Show the learner their score and useful feedback after submission.
- Public visitors can take public quizzes without registering; their results are not saved to an account.
- Program learners' quiz attempts and scores are saved so they can review their own previous attempts.
- Learners can see only their own attempt history. The administrator can access records when needed to manage the program.
- The first version does not need timed tests, adaptive questions, or complex grading.

### Program learning areas
- Separate learning areas for Infinity and Vizag.
- Program learners sign in and see only the program(s) assigned to them.
- Program areas can contain lessons, worksheets, and program-specific resources.
- The administrator can create accounts, deactivate accounts, and assign learners to a program.

### Administrator dashboard
- Create, edit, publish, archive, and delete lessons and resources.
- Create and manage quizzes and questions.
- Manage program content and learner accounts.
- Assign or change a learner's program.
- View basic platform and quiz activity statistics.

### Initiative information
Public pages explain the initiative, its programs, its impact, and ways people may get involved. Impact claims must be accurate and based on information the initiative can verify.

## 4. Optional future improvements

These features are not required for the first release:
- Speaking practice with AI-generated feedback.
- Audio recording and pronunciation evaluation, only after appropriate consent, privacy, security, and retention requirements are designed.
- Learner progress dashboards and learning recommendations.
- Streaks, achievements, and certificates.
- Volunteer or teacher accounts and tools.
- More languages for explanations, if translations can be checked for accuracy.
- Additional programs and partnerships.
- More advanced search, filtering, and reporting.

The first version will not collect or store learner audio. AI speaking evaluation is a future feature, not a requirement for the initial release.

## 5. Main pages and navigation

### Public navigation
1. **Home** — introduction, purpose, and a clear link to start learning.
2. **Learn English** — browse public lessons by level and topic.
3. **Our Programs** — explain Infinity and Vizag and how program access works.
4. **Our Impact** — share verified program information and progress.
5. **About Us** — explain the initiative and its purpose.
6. **Get Involved** — provide appropriate information for people interested in supporting the initiative.
7. **Log In** — sign-in page for program learners and the administrator.

### Signed-in navigation
- Program learners see their assigned program area and their own quiz history.
- The administrator has a separate dashboard for managing lessons, quizzes, programs, and accounts.
- Navigation must not reveal private program links or learner information to visitors who are not authorized to see them.

### Example user journey: a Vizag learner takes a lesson
1. The learner opens the website and selects **Log In**.
2. The learner signs in with their account.
3. The platform checks the learner's assigned program on the server.
4. The learner opens the Vizag program area.
5. The learner selects a lesson and reviews its video, explanation, and worksheet.
6. The learner completes the lesson's multiple-choice quiz.
7. The platform calculates the score and displays feedback.
8. The platform saves the attempt to that learner's history.
9. The learner can later return to review their own previous attempts.

If the same learner tries to open an Infinity-only resource, the platform denies access.

## 6. Screen sketches

These are early, text-based wireframes. They describe layout and content rather than final colors, fonts, or visual styling.

### Homepage sketch

```text
+--------------------------------------------------------------+
| SPEAK WITH CONFIDENCE       Learn  Programs  Impact  About   |
|                                                   [Log In]   |
+--------------------------------------------------------------+
|                                                              |
|              Learn English. Build Confidence.                |
|                                                              |
|       Free English lessons for children and teenagers.       |
|                                                              |
|                   [Start Learning]                           |
|                                                              |
+--------------------------------------------------------------+
|                    Explore English                           |
|                                                              |
|   +----------------+  +----------------+  +----------------+ |
|   | Beginner       |  | Intermediate   |  | Advanced       | |
|   | Start with the |  | Build your     |  | Improve your   | |
|   | basics         |  | skills         |  | English        | |
|   | [Explore]      |  | [Explore]      |  | [Explore]      | |
|   +----------------+  +----------------+  +----------------+ |
|                                                              |
+--------------------------------------------------------------+
| About the initiative | Our Programs | Our Impact             |
+--------------------------------------------------------------+
| Footer: Contact / Get Involved / Accessibility               |
+--------------------------------------------------------------+
```

### Lesson and quiz task-screen sketch

```text
+--------------------------------------------------------------+
| SPEAK WITH CONFIDENCE       Learn  My Program       [Log Out]|
+--------------------------------------------------------------+
| Vizag Program > Beginner > Lesson 03                         |
|                                                              |
| Lesson: Everyday Vocabulary                                  |
|                                                              |
| +----------------------------------+  +--------------------+ |
| |                                  |  | Lesson notes       | |
| |          Lesson video            |  | Key words          | |
| |                                  |  | Examples           | |
| +----------------------------------+  +--------------------+ |
|                                                              |
| [Download worksheet]  [Read transcript]                      |
+--------------------------------------------------------------+
| Check your understanding                                     |
|                                                              |
| Question 1: Which word completes the sentence?               |
|                                                              |
| ( ) Answer A       ( ) Answer B       ( ) Answer C            |
|                                                              |
|                         [Submit answers]                     |
+--------------------------------------------------------------+
| After submission: score, explanations, and a link to         |
| review this attempt in My Quiz History.                      |
+--------------------------------------------------------------+
```

## 7. Data needs

The application will use a relational database. The initial data model should support the features above without collecting unnecessary information.

| Data entity | Purpose | Example fields |
|---|---|---|
| Users | Program learner and administrator accounts | ID, login identifier, password/auth-provider reference, account status |
| Roles | Define account permissions | ID, role name |
| Programs | Store program information | ID, name, description |
| Program enrollments | Connect learners to assigned programs | User ID, program ID, status |
| Courses / levels | Organize learning content | ID, title, level, topic |
| Lessons | Store lesson information | ID, course ID, title, explanation, video reference, publication status |
| Resources | Store worksheets and transcripts | ID, lesson ID, resource type, file reference |
| Quizzes | Connect quizzes to lessons or programs | ID, lesson ID, title, visibility |
| Questions and choices | Store multiple-choice questions | ID, quiz ID, question text, answer choices, correct answer, explanation |
| Quiz attempts | Save program learners' quiz history | ID, user ID, quiz ID, score, submission time |

Public visitors do not need user records. Public quiz results are calculated for the current session and are not saved to a named profile. Program learner attempts are saved with the minimum information needed to show that learner their history and support program administration.

## 8. Privacy and security decisions

Because the platform serves children and teenagers, it should collect as little personal information as possible.

- Do not collect a learner's home address, phone number, date of birth, or school name unless a future feature has a clear need and appropriate safeguards.
- Public learning materials must be accessible without registration.
- Program accounts should use a secure authentication system. Passwords must never be stored as plain text.
- Use server-side authorization and database-level access policies to enforce role and program restrictions.
- A learner must not be able to view another learner's account or quiz history, or access another program by changing a URL.
- Validate submitted data, use safe database queries, escape user-generated output, and protect state-changing forms against cross-site request forgery.
- Keep secret keys and credentials out of the public repository and source code.
- Use HTTPS in deployment and restrict administrator access.
- Do not publish learner names, photos, scores, or other identifying information as impact statistics.
- Before collecting information from minors, determine and follow applicable consent and privacy requirements, including parent or guardian involvement where required.
- Do not collect or store audio recordings in the first version.
- Establish a reasonable retention and deletion process for program accounts and quiz history.

A public repository must contain only source code, documentation, and sample data. It must never contain real student records, passwords, API keys, private lesson data, or other confidential information.

## 9. Accessibility and usability

- Use a responsive layout that works on phones, tablets, and desktop screens.
- Test at approximately 375px, 768px, and 1280px or wider.
- Avoid horizontal scrolling at common screen sizes.
- Use clear headings, readable text, consistent navigation, and descriptive link labels.
- Provide text alternatives for meaningful images and captions or transcripts for learning videos when available.
- Label form fields and quiz controls clearly.
- Ensure the site can be used with a keyboard, with visible focus indicators.
- Use sufficient color contrast and do not communicate meaning through color alone.
- Show clear validation messages, success messages, and helpful error states.
- Aim for WCAG 2.1 AA accessibility.

## 10. Three development milestones

### Milestone 1 — Plan and design the learning experience
- Confirm the page structure, navigation, and user journeys.
- Create and review the homepage and lesson-screen wireframes.
- Define the database entities and relationships.
- Decide how authentication and program-level access will work.
- Establish the visual design and accessibility requirements.

**Completion outcome:** The design, data model, roles, and first-version requirements are documented and ready to build.

### Milestone 2 — Build the learning platform and access controls
- Build the public pages and lesson library.
- Add lesson content, worksheets, and transcripts.
- Implement program learner sign-in and program assignments.
- Restrict Infinity and Vizag content to the correct learners.
- Add multiple-choice quizzes, automatic scoring, and saved program-learner attempt history.
- Build the administrator tools for managing lessons, quizzes, resources, and accounts.

**Completion outcome:** Visitors can use public lessons, program learners can access only their assigned program, and the administrator can manage learning content.

### Milestone 3 — Test, improve, and deploy
- Test all role and program permissions, including attempts to access restricted URLs.
- Check quiz scoring and saved attempt history.
- Test responsive layouts, keyboard navigation, and accessibility.
- Review privacy and security settings; remove test or sample data that should not be public.
- Improve performance for slower connections.
- Deploy the website and document how the administrator maintains it.

**Completion outcome:** The platform is deployed, usable on common devices, and passes the acceptance criteria below.

## 11. Acceptance criteria

The following criteria use Given / When / Then format.

1. **Public lesson access**  
   **Given** a visitor is not signed in, **when** they open a published public lesson, **then** the lesson content and public resources are available without requiring an account.

2. **Program separation**  
   **Given** a learner is assigned to Vizag, **when** they try to open an Infinity-only lesson or resource, **then** the server denies access and does not return the restricted content.

3. **Quiz scoring and history**  
   **Given** a signed-in program learner submits a completed multiple-choice quiz, **when** the submission is processed, **then** the platform displays the correct score and feedback and saves the attempt to that learner's history.

4. **Administrator permissions**  
   **Given** a signed-in program learner is not an administrator, **when** they try to open an administrator page or perform an administrator action, **then** the platform denies the request even if they enter the URL directly.

5. **Responsive and keyboard-accessible use**  
   **Given** a learner opens the site on a 375px-wide phone or navigates with a keyboard, **when** they browse lessons and complete a quiz, **then** the content remains usable without horizontal scrolling and all interactive controls can be reached and operated with visible focus.

## 12. Technology approach

The project has no required programming language or framework. The technology stack can be selected based on learning value, security, maintainability, and available free tiers.

A possible starting stack is:
- **Frontend and application:** Next.js with React.
- **Styling:** Tailwind CSS.
- **Database and authentication:** Supabase with PostgreSQL and row-level security.
- **Hosting:** Vercel or another suitable hosting provider.
- **Version control:** Git and GitHub.

These are recommendations, not fixed requirements. Free plans have limits and may change. Before launch, verify current limits, data handling, backup options, and whether the services are suitable for an application used by minors. Access restrictions must be enforced by trusted server-side logic and database policies, not just frontend code.

## 13. How AI was used

AI was used to help organize the project requirements, identify missing areas, compare user roles and permissions, suggest privacy and security safeguards, and turn the project decisions into a structured specification.

I reviewed the suggestions and changed or limited several of them:
- I kept public lessons available without accounts instead of requiring every learner to register.
- I limited accounts to program learners and one administrator rather than adding separate parent, teacher, volunteer, and super-administrator roles.
- I kept program access restricted to each learner's assigned program.
- I chose scored multiple-choice quizzes and saved attempt history for program learners.
- I moved AI speaking evaluation, audio recording, certificates, streaks, and advanced analytics to future improvements instead of making them first-version requirements.
- I reduced the amount of personal information collected because the platform serves minors.
- I selected three development milestones so the project can be built and tested in clear stages without removing its longer-term vision.

The final requirements reflect the initiative's actual purpose and the decisions made for this project. AI suggestions were treated as recommendations and reviewed rather than accepted automatically.
