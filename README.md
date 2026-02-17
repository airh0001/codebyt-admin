# CodeByt ADMIN

A comprehensive company fund tracking and employee work management system built with Expo and React Native.

## Features

### 📊 Dashboard
- Real-time financial overview (income, expenses, net balance)
- Task completion statistics
- Employee role-based access control

### 💰 Transaction Management
- Track income and expenses
- Upload receipt screenshots
- Record UTR numbers and transaction dates
- Client/vendor name tracking
- Detailed transaction descriptions
- Date-based transaction history

### ✅ Task Management
- Assign tasks to employees
- Track task progress (0-100%)
- Set due dates
- Monitor task completion status
- Real-time status updates (pending, in progress, completed)
- View tasks assigned to you or created by you

### 👤 User Management
- Email/password authentication
- Role-based access (Admin & Employee)
- Designation tracking
- Profile management
- Secure session handling

## Tech Stack

- **Framework**: Expo (React Native)
- **Database**: Supabase (PostgreSQL)
- **Storage**: Supabase Storage (for screenshots)
- **Authentication**: Supabase Auth
- **Security**: Row Level Security (RLS) policies

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd codebyt-admin
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Get these values from your Supabase project dashboard.

### 4. Database Setup

The database schema is already configured with the following tables:
- `profiles` - User profiles with designation and role
- `transactions` - Financial transactions with receipt uploads
- `tasks` - Work assignments with progress tracking

Row Level Security (RLS) is enabled on all tables for data protection.

### 5. Run the App

```bash
npm run dev
```

For web build:
```bash
npm run build:web
```

## User Roles

### Admin
- Full access to all transactions and tasks
- Can create tasks and assign to any employee
- View all company financial data
- Manage team members

### Employee
- View all transactions (read-only)
- View tasks assigned to them or created by them
- Update progress on assigned tasks
- Create transactions
- Create tasks and assign to other employees

## Key Features

### Transaction Features
- **Add Income/Expense**: Easy toggle between income and expense types
- **Receipt Upload**: Take photos or upload screenshots of receipts
- **UTR Tracking**: Record unique transaction reference numbers
- **Date Management**: Set transaction dates for accurate record-keeping
- **Client Tracking**: Associate transactions with specific clients/vendors

### Task Features
- **Progress Tracking**: Update task completion percentage (0-100%)
- **Status Management**: Automatic status updates based on progress
  - Pending: 0% progress
  - In Progress: 1-99% progress
  - Completed: 100% progress
- **Employee Assignment**: Assign tasks to specific team members
- **Due Dates**: Set deadlines for task completion

### Security Features
- Secure authentication with Supabase
- Row Level Security on all database tables
- Encrypted token storage
- Role-based access control
- Session management

## Database Schema

### Profiles Table
```sql
- id (uuid) - User ID
- full_name (text) - Full name
- phone (text) - Phone number
- designation (text) - Job title
- role (text) - admin | employee
- is_active (boolean) - Account status
- created_at (timestamp) - Registration date
```

### Transactions Table
```sql
- id (uuid) - Transaction ID
- type (text) - income | expense
- amount (numeric) - Transaction amount
- client_name (text) - Client/vendor name
- utr_number (text) - UTR reference
- screenshot_url (text) - Receipt URL
- transaction_date (date) - Transaction date
- description (text) - Additional notes
- created_by (uuid) - Creator user ID
- created_at (timestamp) - Record creation date
```

### Tasks Table
```sql
- id (uuid) - Task ID
- title (text) - Task title
- description (text) - Task details
- assigned_to (uuid) - Assigned employee ID
- assigned_by (uuid) - Creator user ID
- status (text) - pending | in_progress | completed
- progress (integer) - Completion % (0-100)
- due_date (date) - Deadline
- completed_at (timestamp) - Completion date
- created_at (timestamp) - Creation date
```

## Building for Production

### Web
```bash
npm run build:web
```

### Android/iOS
For mobile app builds, you'll need to:
1. Create an Expo account
2. Configure app.json with your credentials
3. Run EAS Build:

```bash
npx eas-cli build --platform android
npx eas-cli build --platform ios
```

## Play Store Deployment

Before deploying to Play Store:

1. Update app.json with your app details
2. Configure app icons and splash screens
3. Set up signing credentials
4. Build release APK/AAB using EAS
5. Follow Google Play Console guidelines for submission

## Support

For issues or questions, please contact the development team.

## License

Proprietary - All rights reserved
