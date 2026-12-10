# Java-Based Online Quiz Platform

> **Live website:** [https://java-review02-platform.onrender.com/](https://java-review02-platform.onrender.com/)

A role-based online quiz management system built with **Java 17**. The project combines a Java Swing desktop application (Review 1) with a browser-based Servlet portal (Review 2). The web portal supports three user roles—**Administrator, Creator, and Participant**—with separate permissions and connected quiz-creation, approval, participation, and reporting workflows.

> **Evaluator note:** Admin login credentials are provided in the project evaluation PowerPoint presentation submitted with this repository. Please refer to that presentation for the admin username and password.

---

## Table of Contents

- [Project at a Glance](#project-at-a-glance)
- [User Roles](#user-roles)
- [End-to-End Quiz Workflow](#end-to-end-quiz-workflow)
- [Web Portal Walkthrough](#web-portal-walkthrough)
- [Dashboard and Analytics](#dashboard-and-analytics)
- [Servlet and Session Monitoring](#servlet-and-session-monitoring)
- [Project Concepts & Evaluation Rubric](#project-concepts--evaluation-rubric)
  - [Review 1 — Pre-Midterm](#review-1--pre-midterm)
  - [Review 2 — Final Submission](#review-2--final-submission)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Requirements and Setup](#requirements-and-setup)
- [Running the Applications](#running-the-applications)
- [Running Automated Tests](#running-automated-tests)
- [Additional Documentation](#additional-documentation)

---

## Project at a Glance

The platform provides a structured process for creating and managing quizzes:

1. A **Creator** prepares a quiz by entering its title, category, duration, questions, four answer options, the correct answer, and an optional explanation.
2. The quiz is initially saved as a **Draft**.
3. The Creator submits the draft for administrative review.
4. An **Administrator** opens the submitted quiz, inspects its questions and answer key, and approves or rejects it. A review note can be entered; a note is required when rejecting a quiz.
5. Approved quizzes become available for participants to attempt.
6. Participants complete timed quizzes, and their attempts contribute to results and leaderboard information.

The portal also provides user and role management, quiz search and filtering, result reporting, leaderboard analytics, and Servlet session/lifecycle monitoring.

## User Roles

### 1. Administrator

The Administrator has platform-level access and can:

- View the administrative dashboard and platform statistics.
- Browse and manage all quizzes.
- Inspect quizzes submitted by Creators.
- Approve or reject quiz submissions.
- Manage registered accounts: add users, change roles, and delete accounts.
- View quiz results and leaderboard analytics.
- Open the Servlet Lifecycle Monitor to inspect session and Servlet information.

The dashboard identifies the signed-in account and displays the role permissions associated with the Administrator role.

![Administrator dashboard](docs/screenshots/readme/admin-home.png)

### 2. Creator

The Creator is responsible for preparing quiz content. The Creator can:

- Create a quiz with a title, category, and time duration.
- Add multiple-choice questions.
- Provide four unique options (A–D) for each question.
- Select the correct answer and optionally add an explanation.
- Save a quiz as a draft.
- Inspect and edit their quiz.
- Submit a draft for Administrator review.
- Track and manage their own quizzes and view results for those quizzes, subject to the application's permissions.

A Creator's draft is not the same as an approved quiz: it must pass the review process before it is made available to participants.

![Creator dashboard](docs/screenshots/readme/creator-home.png)

### 3. Participant

The Participant uses the platform to:

- Browse quizzes made available for participation.
- Search or filter quizzes by title or category.
- Attempt a quiz within its configured time limit.
- View submitted attempt results and performance information.
- View leaderboard standings.

The platform records quiz attempts so that results and rankings can be presented.

![Participant dashboard](docs/screenshots/readme/participant-home.png)

---

## End-to-End Quiz Workflow

This is the central workflow connecting the Creator and Administrator roles.

### Step 1 — Creator prepares a quiz

From the **Quizzes** page, the Creator selects **Create New Quiz**. The form accepts:

- Quiz title
- Category
- Duration in seconds
- Question text
- Four answer options (A, B, C, and D)
- Correct answer
- Optional explanation

The form indicates that at least one multiple-choice question is required and that the options must be unique.

![Creator quiz list with Create New Quiz](docs/screenshots/readme/creator-quizzes.png)

### Step 2 — Quiz is saved as a draft

After creation, the quiz appears in the Creator's quiz list with the **Draft** status. The Creator can inspect or edit it before sending it for review.

![Quiz saved as draft](docs/screenshots/readme/draft-saved.png)

### Step 3 — Creator submits the quiz for review

The Creator selects **Submit for Review**. This sends the quiz into the administrative review process. It is now awaiting an Administrator's decision rather than being treated as an approved quiz.

![Draft with Submit for Review button](docs/screenshots/readme/submit-review.png)

### Step 4 — Administrator inspects the submission

The Administrator opens the submitted quiz using the **Inspect** action. The inspection page displays the quiz category, duration, current status, and its questions.

For each question, the Administrator can examine the question text, all four options, the marked correct answer, and any explanation supplied by the Creator.

![Administrator inspecting a submitted quiz](docs/screenshots/readme/admin-inspect.png)

### Step 5 — Administrator approves or rejects it

The **Administrator Review Decision** section provides two actions:

- **Approve Quiz:** approves the submission so it can proceed to the available-quizzes stage.
- **Reject Quiz:** rejects the submission. A review note is required when rejecting, allowing the Administrator to explain what needs to be corrected.

This review step gives the platform a moderation process: Creators prepare content, while Administrators inspect it before approval.

### Step 6 — Approved quiz becomes available

Approved quizzes are listed with an **Approved** status. Participants can browse the approved quiz catalogue and attempt quizzes that are available to them.

![Approved quizzes as seen by a participant](docs/screenshots/readme/approved-quizzes.png)

### Step 7 — Attempts feed results and analytics

After participants submit attempts, the platform can present scores, accuracy, time used, result history, and leaderboard rankings. Administrators can review platform-wide results, while Creator result access is limited by role permissions.

---

## Web Portal Walkthrough

The following pages and controls are visible in the submitted application screenshots. They are arranged here by their place in the user journey, not by the order in which the screenshots were captured.

### Sign-in page

The sign-in page asks the user for a registered email address and password. It explains that signing in starts a Servlet `HttpSession`. A separate **Create Account** action is available from the sign-in screen.

The interface also displays a logged-out notice when a user has signed out and the associated session has been invalidated.

![Sign-in page after logout](docs/screenshots/readme/sign-in.png)

### Administrator dashboard

The dashboard welcomes the signed-in Administrator and provides shortcuts to:

- Browse Quizzes
- Create New Quiz
- View Results
- Leaderboard & Analytics
- Servlet Lifecycle Monitor

The dashboard also displays summary cards for total quizzes, approved quizzes, pending review, completed attempts, and average score. A category distribution table shows the number of quizzes in each category.

A permissions panel lists the Administrator's capabilities, and an Active HttpSession panel displays session-related information such as the session identifier, sign-in time, and configured timeout.

### Quiz catalogue and management

The **Quizzes** page provides:

- Search by quiz title or category
- Category filtering
- Apply Filter and Reset controls
- A list of quizzes with ID, title, category, duration, and status
- Role-dependent actions such as Inspect, Edit, Delete, and Submit for Review

The status shown in the list helps distinguish a draft from a quiz that has been approved. The available actions depend on the signed-in user's role and permissions.

![Quiz management as Administrator](docs/screenshots/readme/catalogue.png)

### Create New Quiz page

The quiz creation form groups the quiz metadata and question content in one place. Each question contains a text field, four option fields, a correct-answer selector, and an explanation field. The configured duration is expressed in seconds.

![Create New Quiz form](docs/screenshots/readme/create-quiz.png)

### Inspect Quiz page

The inspection page is used by the Administrator during moderation. It shows the submitted quiz details and the question content, including the answer options and correct answer. The Administrator Review Decision panel contains the approval and rejection controls and the review-note field.

### User management page

The **Users** page allows the Administrator to add a user by entering a name, email, password, and role. The registered-accounts table displays each account's ID, name, email, and current role.

The Administrator can change an account's role using the role selector and **Save Role** action. The page also provides a Delete action for accounts where deletion is permitted. The Administrator account is shown as a protected account in the displayed list.

![User management page](docs/screenshots/readme/users.png)

### Leaderboard and quiz analytics

The **Leaderboard & Quiz Analytics** page ranks participant performances. The page supports filtering by quiz and displays a Top Performers table with:

- Rank
- Participant
- Quiz
- Score
- Accuracy
- Time used
- Submission timestamp

The displayed ranking uses score and completion performance, and the page description also identifies per-quiz pass-rate analytics.

![Leaderboard and analytics](docs/screenshots/readme/leaderboard.png)

### Results

The Results area provides access to quiz attempt information. The project documentation and role permissions describe result access for Administrators, and result access for Creators is limited to their own quizzes. Participants can view their own attempt reports.

![Participant results](docs/screenshots/readme/results.png)

---

## Dashboard and Analytics

The dashboard summarizes platform activity through the following metrics:

| Metric | Meaning |
|---|---|
| Total Quizzes | Number of quizzes recorded by the platform |
| Approved Quizzes | Number of quizzes that have passed review |
| Pending Review | Number of quizzes awaiting an Administrator decision |
| Completed Attempts | Number of submitted quiz attempts |
| Average Score | Average score across the attempts included in the dashboard calculation |

The **Quizzes by Category** table provides a category-wise distribution of quizzes.

The leaderboard presents participant performance using score, accuracy, and time used. It can be filtered to show overall or quiz-specific performance.

---

## Servlet and Session Monitoring

The web application demonstrates the Java Servlet lifecycle and HTTP session management.

- **Servlet lifecycle:** the project uses Servlet lifecycle methods such as `init()`, request handling through `service()` / `doGet()` / `doPost()`, and `destroy()`.
- **HttpSession:** a successful sign-in creates a session for the user. The dashboard exposes active session information, including the session identifier, sign-in time, and session timeout.
- **Logout:** the sign-out flow invalidates the user's `HttpSession`, preventing the previous session from remaining active.
- **Servlet Lifecycle Monitor:** the portal provides a dedicated monitoring page for inspecting Servlet lifecycle and session details.

The login screen's logged-out notice explicitly confirms that the session has been invalidated.

![Role permissions and HttpSession panel](docs/screenshots/readme/session-info.png)

---

## Project Concepts & Evaluation Rubric

This section maps the requirements shown in the **Java GUI Based Projects Marking Rubric 1** to the project's implementation. It is organised using the same Review 1 and Review 2 categories as the marking sheet.

### Review 1 — Pre-Midterm

| Rubric requirement | Marks | Implementation in this project |
|---|---:|---|
| **OOP: Polymorphism, Inheritance, Exception Handling, Interfaces** | 10 | `User.java` defines the common user type, with `Admin`, `QuizCreator`, and `Participant` role classes extending it and overriding role/permission methods. Application code uses a `User` reference to work with role-specific behaviour. `QuizNotFoundException` is a custom checked exception. `Repository<T>` and `DatabaseOperations<T>` define generic interfaces implemented/used by the data-access layer. |
| **Collections & Generics** | 6 | The project uses `List<Question>` to preserve quiz question order, `HashSet<String>` to validate unique answer options, `Map` structures for answer and lookup data, and generic repository/data-operation types such as `DataRepository<T>` and `DatabaseOperations<T>`. |
| **Multithreading & Synchronization** | 4 | `QuizWindow` runs a countdown thread; `QuizSession` synchronizes access to in-progress quiz state; `QuizMaintenanceService` runs as a background task for expired web attempts. Synchronization and database locking protect the race between automatic expiry and manual submission. Swing UI updates are dispatched with `SwingUtilities.invokeLater`. |
| **Model classes and database operations** | 7 | Model classes such as `User`, `Quiz`, `Question`, and `Attempt` represent application data. `UserDAO`, `QuizDAO`, and `ResultDAO` handle persistence, while `Database` and `DatabaseConnection` initialise the schema and create JDBC connections. |
| **Database Connectivity (JDBC), CRUD and PreparedStatement** | 3 | `DatabaseConnection` obtains JDBC connections through `DriverManager`. The DAO classes use `PreparedStatement` and `ResultSet` for database operations. User and quiz operations include create, read, update, and delete actions, subject to application rules that protect records with existing attempts. |
| **Transaction Management** | 3 | Multi-step operations use JDBC transactions with `setAutoCommit(false)`, `commit()`, and `rollback()`. For example, saving a quiz and its questions, or saving an attempt and its answers, is treated as an atomic operation so partial data is not left behind after a failure. |

### Review 2 — Final Submission

| Rubric requirement | Marks | Implementation in this project |
|---|---:|---|
| **Servlet Implementation: lifecycle, form handling and session management** | 10 | `BaseServlet.java` extends `HttpServlet` and handles lifecycle methods including `init()`, request processing through `service()`, and `destroy()`. `AuthServlet` handles login, registration and logout forms. `QuizServlet` handles quiz creation, editing, inspection and review-decision forms. `HttpSession` stores signed-in user/session state; logout invalidates the session. The deployment descriptor is `webapp/WEB-INF/web.xml`. |
| **Code Quality & Execution** | 5 | The project separates models, DAOs, Swing UI and Servlet controllers into distinct classes/packages. It uses meaningful class responsibilities, Javadoc comments, try-with-resources for JDBC resources, HTML escaping, and CSRF-token validation for POST forms. Automated checks are provided by `ProjectTest.java` and `Review2ServletTest.java`; the project documentation records 69 Review 1 checks and 23 Review 2 checks. |
| **Innovation / Extra Effort** | 2 | Additional features include the quizzes-by-category dashboard chart, ranked leaderboard and per-quiz pass-rate analytics, CSV results export, a Servlet lifecycle/session monitor, and quiz search/category filtering. These extend the core create–review–attempt workflow. |

### Where to demonstrate each requirement

- **OOP and interfaces:** open `User.java`, `DatabaseOperations.java`, and `QuizDAO.java`; compare the role-specific permissions and show a caller using a shared interface/reference.
- **Collections and Generics:** show the ordered question list, answer-option uniqueness validation, and generic repository types.
- **Multithreading:** run a timed quiz and explain the countdown and background expiry path; the test suite also checks the expiry/manual-submission race.
- **JDBC and transactions:** show a DAO method and the transaction boundary around a multi-record save.
- **Servlet lifecycle and sessions:** start the portal, open the Servlet Lifecycle Monitor, sign in, and then log out to demonstrate session invalidation.
- **Innovation:** show the category chart, leaderboard, CSV export, and lifecycle monitor in the running portal.

For the detailed source-file mapping and demonstration steps, see [REVIEW1.md](REVIEW1.md) and [REVIEW2.md](REVIEW2.md). The descriptions above map the rubric to documented project implementation; the evaluator's score remains their assessment.

## Technology Stack

- **Language:** Java 17
- **Web layer:** Java Servlet API (`javax.servlet`, Servlet 4.0)
- **Desktop interface:** Java Swing
- **Database:** H2 embedded database; optional PostgreSQL JDBC support when `DATABASE_URL` is configured
- **Database access:** JDBC and `PreparedStatement`
- **Web session management:** `HttpSession`
- **Build and execution:** Windows batch scripts and Unix shell scripts
- **Testing:** Java-based automated test suites

The project also demonstrates object-oriented programming and role polymorphism, custom checked exceptions, Collections and Generics, multithreading and synchronization, JDBC CRUD operations, and transaction management.

## Project Structure

```text
java_project_2/
├── src/quiz/                     # Core models, DAOs, JDBC, Swing GUI, analytics
│   └── servlet/                  # javax.servlet classes and embedded ServletContainer
├── webapp/WEB-INF/web.xml        # Servlet 4.0 deployment descriptor
├── database/
│   ├── schema.sql                # Users, quizzes, questions, attempts, answers
│   └── web-schema.sql            # Active attempt and session tables
├── lib/
│   ├── h2-2.3.232.jar            # Embedded H2 JDBC driver
│   ├── postgresql-42.7.13.jar    # Optional PostgreSQL JDBC driver
│   └── servlet-api-4.0.1.jar     # javax.servlet API
├── test/quiz/
│   ├── ProjectTest.java          # Review 1 automated checks
│   └── Review2ServletTest.java   # Review 2 Servlet checks
├── run.bat / run.sh              # Launch Review 1 Swing application
├── run-servlet.bat / .sh         # Launch Review 2 Servlet portal
├── build-war.bat                 # Package a ROOT.war for Tomcat 9
├── test.bat                      # Run Review 1 tests
├── test-review2.bat / .sh        # Run Review 2 tests
├── REVIEW1.md                    # Review 1 rubric mapping
├── REVIEW2.md                    # Review 2 rubric mapping and Tomcat guide
└── BEGINNER_GUIDE_REVIEW2.md     # Setup walkthrough and viva preparation
```

### Architecture note

The duplicate legacy web stack (`src/quiz/WebServer.java` and the static `web/` folder) was removed in favour of a single Servlet-based web stack. Shared helpers such as `WebStore.java`, `Json.java`, and `database/web-schema.sql` remain because the Servlet and maintenance components use them for active-attempt locking, background expiry, and attempt-report assembly.

---

## Requirements and Setup

- Install **JDK 17 or newer**.
- Ensure `java` and `javac` are available on your system PATH.
- No Maven, MySQL, or separate Tomcat installation is required for the default local run. H2 and the Servlet API library are included in `lib/`.

Check the Java installation:

```bash
java -version
javac -version
```

## Running the Applications

### Review 2 — Servlet Web Portal

**Windows:** Double-click `run-servlet.bat` (or `run-web.bat`, if present in your checkout).

**Linux / macOS:**

```sh
sh run-servlet.sh
```

Then open:

```text
http://localhost:8080
```

The project includes `build-war.bat` for packaging a standard `ROOT.war` with the deployment descriptor, compiled classes, and JDBC drivers. The embedded `ServletContainer` is the verified local execution path; deployment on an external Apache Tomcat 9 server should be tested separately if required.

### Review 1 — Swing Desktop Application

**Windows:** Double-click `run.bat` (run `build.bat` first if Java source files have been edited).

**Linux / macOS:**

```sh
sh run.sh
```

Do not run the desktop application and web server simultaneously against the same local H2 database file (`data/quiz.mv.db`).

---

## Running Automated Tests

Both test suites use isolated in-memory H2 databases and do not modify `data/quiz.mv.db`.

### Windows (Command Prompt)

```bat
mkdir test-build
javac --release 17 -encoding UTF-8 -cp "lib/*" -d test-build src\quiz\*.java src\quiz\servlet\*.java test\quiz\ProjectTest.java test\quiz\Review2ServletTest.java
java -cp "test-build;lib/*" quiz.ProjectTest
java -cp "test-build;lib/*" quiz.Review2ServletTest
```

Alternatively, run `test.bat` and `test-review2.bat`.

### Linux / macOS

```sh
mkdir -p test-build
javac --release 17 -encoding UTF-8 -cp 'lib/*' -d test-build src/quiz/*.java src/quiz/servlet/*.java test/quiz/ProjectTest.java test/quiz/Review2ServletTest.java
java -cp 'test-build:lib/*' quiz.ProjectTest
java -cp 'test-build:lib/*' quiz.Review2ServletTest
```

### Recorded verification

The existing project verification record reports:

- **Review 1:** 69/69 checks passed in `ProjectTest`.
- **Review 2:** 23/23 checks passed in `Review2ServletTest`.

These are the recorded test results in the project documentation; rerun the test scripts to verify the current checkout.

---

## Additional Documentation

- **[REVIEW1.md](REVIEW1.md):** Review 1 rubric-to-code mapping.
- **[REVIEW2.md](REVIEW2.md):** Review 2 rubric mapping, Servlet/Tomcat architecture, and demo guidance.
- **[BEGINNER_GUIDE_REVIEW2.md](BEGINNER_GUIDE_REVIEW2.md):** Beginner setup guide and viva questions.

## Admin Access for Evaluators

The Administrator account is used to demonstrate quiz moderation, user management, results, analytics, and Servlet monitoring.

**The admin login credentials are intentionally provided in the project evaluation PowerPoint presentation, not in this public README.** Evaluators should refer to the submitted PPT for the admin username and password.

---

*This README describes the functionality evidenced by the current project documentation and the supplied application screenshots.*
