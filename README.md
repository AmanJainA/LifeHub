# LifeHub — Personal Life & Finance Management

LifeHub is a web application that helps you manage everyday activities and personal finances from one place.

You can use it to keep track of what you need to do, save notes and ideas, set goals and reminders, record your income and spending, and split shared bills with other people. Instead of maintaining separate lists, spreadsheets, and expense records, LifeHub brings these tools together in one simple workspace.

## What Can You Do with LifeHub?

LifeHub is organised into five main sections:

| Section | What it helps you do |
|---|---|
| **Dashboard** | Get a quick overview of your tasks, goals, money, and shared expense balances. |
| **Life** | Organise tasks, notes, goals, reminders, and ideas. |
| **Finance** | Record income and expenses, set monthly budgets, and understand where your money goes. |
| **Splitwise** | Share group expenses, calculate each member's share, and keep track of payments. |
| **Profile** | Manage your account details and profile settings. |

## How LifeHub Helps in Everyday Use

Imagine using LifeHub throughout a normal week:

- **Planning your day:** Add tasks you need to complete and keep useful information in Notes.
- **Working towards something:** Create a goal and update its progress as you move forward.
- **Remembering important things:** Save reminders and ideas so you can come back to them later.
- **Keeping track of money:** Add the income you receive and the expenses you make. Set a monthly budget and check how much you have used.
- **Managing shared bills:** Create a group for a trip, outing, or household expenses. Add expenses, choose who took part, and let LifeHub calculate each person's share.
- **Checking your overall activity:** Visit the Dashboard for a combined view of important information.

## Features in Detail

### 1. Dashboard — Your Quick Overview

The Dashboard brings important information together so you can quickly see:

- Pending tasks and active goals.
- Monthly savings and financial activity.
- Your net balance in Splitwise groups.
- Recent goals and transactions.

It gives you a convenient starting point without having to open every section separately.

### 2. Life — Your Personal Organiser

The Life section contains five tools for keeping everyday information organised.

| Tool | How you can use it |
|---|---|
| **Tasks** | Add tasks, update them, and keep track of what needs to be done. |
| **Notes** | Save information, thoughts, and details you may need later. |
| **Goals** | Set personal goals and monitor your progress. |
| **Reminders** | Keep a record of important dates and follow-ups. |
| **Ideas** | Quickly capture ideas for future use. |

### 3. Finance — Understand Your Money

The Finance section helps you maintain a record of your personal finances.

- Add money received as income.
- Record day-to-day expenses.
- Group transactions by category.
- View spending by category through charts.
- Set a budget for each month.
- Check budget usage through visual progress indicators.

This makes it easier to review your spending and see how it compares with the budget you have set.

### 4. Splitwise — Share Expenses with Others

Use Splitwise when you share expenses with friends, family, flatmates, or a group travelling together.

**How it works:**

1. Create a group for an activity or shared expense.
2. Add other registered LifeHub users to the group using their email address.
3. Record an expense and select the person who paid.
4. Select the members who participated in that expense.
5. LifeHub divides the amount equally among the selected members.
6. View each member's balance and record payments when someone settles up.

**Understanding the balance:**
- A **positive balance** means that the member should receive money.
- A **negative balance** means that the member needs to pay money.

Balances are calculated using the expenses and settlements recorded in the group.

### 5. Profile — Manage Your Account

The Profile section lets you:
- View and update your profile information.
- Change your name and avatar.
- Change your account password.
- Sign out of your account.

### 6. Designed for Desktop and Mobile

LifeHub uses a responsive layout that adapts to different screen sizes. Desktop users get sidebar navigation, while mobile users get app-style bottom navigation, making the main sections easy to access on different devices.

## Who Can Use LifeHub?

LifeHub is designed for anyone who wants to keep everyday planning and personal money records organised.

It can be useful for:
- Individuals managing their daily tasks and personal goals.
- People who want to record income, expenses, and monthly budgets.
- Friends or families who regularly share bills.
- Travellers who need to divide trip expenses among a group.
- Anyone who prefers keeping these activities together instead of using multiple separate tools.

## Technology Behind the Application

LifeHub is built as a full-stack web application. The user interface is developed with React, while Supabase provides authentication and database services.

| Area | Technologies |
|---|---|
| **Frontend** | React 19, JavaScript (ES Modules), HTML5 |
| **Build Tool** | Vite |
| **Routing** | React Router |
| **Styling** | Tailwind CSS v4, CSS |
| **Backend Services** | Supabase |
| **Database** | PostgreSQL (Supabase) |
| **Authentication** | Supabase Auth |
| **Data Security** | Row Level Security (RLS) |
| **Charts** | Recharts |
| **Icons** | Lucide React |
| **Date Utilities** | date-fns |
| **Version Control & Hosting** | Git, GitHub, GitHub Pages |

## How the Application Works

In simple terms, these technologies work together:

- **React** displays the pages, forms, and interactive features.
- **Supabase Auth** manages account registration, sign-in, and user sessions.
- **PostgreSQL** stores user information, tasks, transactions, budgets, and shared expense records.
- **Row Level Security (RLS)** applies database rules to help ensure users can access only their own personal records and the group information they are permitted to see.
- **Vite** builds the application for development and production.

The application is organised into separate feature areas, making it easier to maintain and improve each part.

## Database & Security

The database structure is maintained in `supabase/schema.sql`. It includes tables and related database rules for:

- User profiles.
- Tasks, notes, goals, reminders, and ideas.
- Income, expenses, and budgets.
- Splitwise groups, members, shared expenses, and settlements.

Supabase Row Level Security policies help protect personal records and control access to shared group information. The database schema also includes a trigger for profile creation.

For local development, the Supabase project needs to be configured with the database schema and required environment variables. Private keys and credentials should never be committed to the repository.

## Development Skills Demonstrated

This project brings together practical work in:

- Building responsive interfaces with React.
- Creating reusable components and managing application state.
- Implementing navigation, forms, and user interactions.
- Connecting a frontend application to Supabase.
- Designing relational database tables and relationships.
- Implementing authentication and database access policies.
- Working with financial summaries, charts, and shared expense calculations.
- Using Git, GitHub, Vite, and GitHub Pages for development and deployment.

## Future Improvements

Possible areas for future development include:

- Exporting and backing up personal data.
- Recurring tasks, reminders, and budget entries.
- More detailed financial reports and spending trends.
- Additional ways to split expenses and settle balances.
- Better search, filters, and activity history.
- Optional calendar integrations and notifications.
- Further accessibility and performance improvements.

These are ideas for future development, not features currently described as available.

## Project Summary

LifeHub brings personal organisation, basic finance tracking, and shared expense management into one application. It helps users keep their plans, records, budgets, and group expenses in one place, while demonstrating how a modern full-stack application can be designed, connected to a database, and deployed.

---

**Developed by [Aman Jain](https://github.com/AmanJainA)**
