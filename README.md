# LifeHub — Personal Life & Finance Management Platform

LifeHub is a centralized personal management web application designed to bring everyday planning, personal records, financial tracking, and shared group expenses into one organized workspace.

Instead of moving between separate tools to manage tasks, notes, goals, reminders, budgets, and shared spending, users can access these activities through a single responsive dashboard. The application combines a React-based interface with Supabase authentication and a PostgreSQL database, with Row Level Security (RLS) policies helping protect user-specific information.

## Project Overview

LifeHub is built around five connected areas:

- **Dashboard** — a consolidated view of important activity and personal progress.
- **Life** — a workspace for tasks, notes, goals, reminders, and ideas.
- **Finance** — personal income, expenses, and monthly budget tracking.
- **Splitwise** — group expense sharing, member balances, and settlements.
- **Profile** — account and personal profile management.

The goal is to make routine personal management simpler, more visible, and easier to maintain over time.

## Why Was LifeHub Developed?

Everyday personal information often becomes scattered across multiple applications: one for to-do lists, another for notes, a spreadsheet for expenses, a calendar for reminders, and a separate tool for splitting group bills.

This fragmented approach can make it harder to maintain a clear picture of priorities, commitments, and finances. LifeHub was developed to bring these common workflows together in one practical application.

The project also represents a hands-on implementation of a modern web application: from interface design and reusable components to authentication, database modelling, access policies, and deployment.

## Why Is It Useful?

LifeHub provides one place to:

- Organize personal and work-related tasks.
- Keep notes and ideas accessible.
- Define goals and monitor progress.
- Record reminders and important follow-ups.
- Track income, expenses, and monthly budgets.
- Share group expenses and understand who owes whom.
- Review key activity through a single dashboard.

It is intended for everyday personal organization, individual financial awareness, and managing shared expenses among friends, family, or other groups.

## Key Features

### 1. Personal Dashboard

- Overview of pending tasks and active goals.
- Monthly savings and financial activity summary.
- Splitwise net-balance snapshot.
- Quick access to recent goals and transactions.
- Centralized view of important personal activity.

### 2. Life Management

The Life workspace brings five everyday productivity tools together:

| Module | Purpose |
|---|---|
| **Tasks** | Create, view, update, and delete tasks. |
| **Notes** | Maintain personal notes and useful information. |
| **Goals** | Define goals and keep track of progress. |
| **Reminders** | Record important reminders and follow-ups. |
| **Ideas** | Capture ideas for later reference. |

### 3. Personal Finance

- Record income and expenses.
- Organize transactions by category.
- View category-wise spending through a chart.
- Create monthly budgets.
- Monitor budget usage with visual progress indicators.
- Review personal financial activity from one section.

### 4. Splitwise — Shared Expense Management

- Create groups for shared activities and expenses.
- Add existing LifeHub users to a group using their email address.
- Record expenses and identify who paid.
- Select the members who participated in each expense.
- Split an expense equally among selected members.
- View calculated balances for each group member.
- Record settlements between members and update balances.

**Understanding balances:** A positive balance means a member is owed money; a negative balance means the member owes money. Balances account for recorded expenses and settlements.

### 5. Profile & Account Management

- Manage profile information.
- Update name and avatar.
- Change account password.
- Sign out securely.

### 6. Responsive User Interface

- Sidebar navigation for desktop layouts.
- App-style bottom navigation for mobile layouts.
- Layouts designed to adapt to different screen sizes.
- Consistent interface elements, icons, and visual feedback.

## Technology Stack

| Area | Technologies |
|---|---|
| **Frontend** | React 19, JavaScript (ES Modules), HTML5 |
| **Build Tool** | Vite |
| **Routing** | React Router |
| **Styling** | Tailwind CSS v4, CSS |
| **Backend Services** | Supabase |
| **Database** | PostgreSQL (Supabase) |
| **Authentication** | Supabase Auth |
| **Database Security** | Row Level Security (RLS) |
| **Charts & Data Visualisation** | Recharts |
| **Icons** | Lucide React |
| **Date Utilities** | date-fns |
| **Version Control** | Git and GitHub |
| **Deployment** | GitHub Pages using the gh-pages deployment workflow |

## Application Architecture

LifeHub uses a React frontend connected to Supabase services.

- **React** renders the application interface and its interactive sections.
- **React Router** manages client-side navigation.
- **Supabase Auth** handles user registration, sign-in, and session management.
- **PostgreSQL** stores application records.
- **Row Level Security** applies database-level access rules so users can access their own records and permitted group data.
- **Vite** provides the development server and production build process.

The application uses a modular structure so that major pages and feature areas can be maintained independently.

## Database & Data Security

The database schema is maintained in `supabase/schema.sql`. It defines the application's core data structures, including:

- User profiles
- Tasks, notes, goals, reminders, and ideas
- Expenses and budgets
- Splitwise groups, group members, shared expenses, and settlements

The schema also includes a profile-creation trigger and Row Level Security policies. These policies are designed to restrict personal records to their owners while allowing access to shared Splitwise information according to group membership and the configured policies.

**Important:** The Supabase project must be configured with the schema and environment variables before running a local development instance. Never commit private service-role keys or other secrets to the repository.

## Skills & Development Concepts Demonstrated

LifeHub brings together practical skills across frontend development, database integration, and application deployment.

**Frontend Engineering**
- React component-based development
- JavaScript ES Modules and application logic
- Responsive UI development
- Client-side routing
- Reusable interface patterns
- Forms, validation, and user interactions
- State and session-aware interface handling

**Backend & Database Integration**
- Supabase client integration
- Authentication and session management
- PostgreSQL schema design
- Relational data modelling
- CRUD operations
- Row Level Security policies
- Database triggers and access control

**Data & Visualisation**
- Expense categorisation
- Budget calculations and progress tracking
- Shared expense and settlement calculations
- Chart-based financial summaries

**Development & Delivery**
- Git and GitHub version control
- Vite development and production builds
- Environment-based configuration
- GitHub Pages deployment
- Debugging, testing, and iterative UI refinement

## Repository Structure

The repository's `main` branch is used for the application source code and development. The `gh-pages` branch contains the production build published through GitHub Pages, along with this project documentation.

A simplified view of the source structure:

```text
LifeHub/
├── src/
│   ├── lib/                 # Supabase client and shared utilities
│   ├── context/             # Authentication and session context
│   ├── components/          # Shared layout and UI components
│   ├── pages/               # Dashboard, Life, Finance, Splitwise, Profile
│   └── features/
│       ├── life/            # Tasks, Notes, Goals, Reminders, Ideas
│       └── splitwise/       # Groups, expenses, balances, settlements
├── supabase/
│   └── schema.sql           # Database schema, trigger, and RLS policies
├── .env.example             # Environment variable template
├── package.json
└── vite.config.js
```

## Run the Application Locally

### Prerequisites

- Node.js and npm
- Git
- A Supabase project

### 1. Clone the repository

```bash
git clone https://github.com/AmanJainA/LifeHub.git
cd LifeHub
```

### 2. Configure Supabase

1. Open the Supabase project dashboard.
2. Go to **SQL Editor** and run the SQL from `supabase/schema.sql`.
3. Ensure Email authentication is enabled in Supabase Auth.
4. Copy the Project URL and anon/public key from the project's API settings.

### 3. Configure environment variables

Create a local `.env` file from the provided template:

```bash
cp .env.example .env
```

Add your project credentials:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Use your own project credentials. Do not commit the populated `.env` file.

### 4. Install dependencies and start the development server

```bash
npm install
npm run dev
```

Open the local URL printed by Vite in your browser.

### 5. Build for production

```bash
npm run build
npm run preview
```

The production-ready files are generated in the `dist/` directory.

## Deployment

The project is configured to publish its Vite production build to the `gh-pages` branch.

To deploy from the source branch:

```bash
npm run deploy
```

The deployment script builds the application and publishes the contents of `dist/` using the `gh-pages` package. GitHub Pages must be configured to serve the `gh-pages` branch.

## Future Enhancements

Potential areas for future development include:

- Data export and backup options.
- Recurring tasks, reminders, and budget entries.
- More detailed financial reports and spending trends.
- Additional expense-splitting options and settlement summaries.
- Improved search, filters, and activity history.
- Optional calendar integrations and notifications.
- Further accessibility and performance improvements.

These are possible enhancements and are not presented as existing application features.

## Project Outcome

LifeHub demonstrates how a collection of everyday personal workflows can be brought into one cohesive web application. It combines productivity tools, personal finance tracking, and shared expense management with authentication and database-level access control.

Beyond its practical use, the project provides hands-on experience in building and deploying a full-stack web application using React, Supabase, PostgreSQL, and modern frontend tooling.

---

**Developed by [Aman Jain](https://github.com/AmanJainA)**  
