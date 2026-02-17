# Quick Start Guide - CodeByt ADMIN

Get your CodeByt ADMIN app up and running in 5 minutes!

## Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- A Supabase account (free tier works)

## Step 1: Install Dependencies

```bash
npm install
```

## Step 2: Set Up Supabase

1. Go to [supabase.com](https://supabase.com) and create a new project
2. Wait for the database to be provisioned (2-3 minutes)
3. Note down your:
   - Project URL
   - Anon/Public key

## Step 3: Configure Environment

Create a `.env` file in the root directory:

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
```

Replace with your actual Supabase credentials.

## Step 4: Initialize Database

The database schema is already configured via migrations. The tables will be created automatically when you first connect.

## Step 5: Run the App

```bash
npm run dev
```

This will start the Expo development server. Choose your platform:

- Press `w` for web (easiest for testing)
- Scan QR code with Expo Go app for mobile testing

## Step 6: Create Your First Account

1. The app will open to the login screen
2. Click "Don't have an account? Register"
3. Fill in:
   - Full Name: Your name
   - Email: Your email
   - Password: At least 6 characters
   - Designation: Select from dropdown
4. Click "Register"

## Step 7: Test Features

### Add a Transaction

1. Navigate to "Transactions" tab
2. Click the "+" button
3. Toggle between Income/Expense
4. Fill in:
   - Amount
   - Client/Vendor name
   - UTR number (optional)
   - Date
   - Description (optional)
5. Upload a screenshot (optional)
6. Click "Add Transaction"

### Create a Task

1. Navigate to "Tasks" tab
2. Click the "+" button
3. Fill in:
   - Task title
   - Description
   - Assign to: Select an employee
   - Due date (optional)
4. Click "Create Task"

### Update Task Progress

1. Click on any task assigned to you
2. Enter progress percentage (0-100)
3. Click "Update Progress"

### View Dashboard

1. Navigate to "Dashboard" tab
2. View:
   - Total income
   - Total expenses
   - Net balance
   - Task statistics
3. Pull down to refresh data

## Quick Tips

### Testing with Multiple Users

To test role-based features, create multiple accounts:

1. **Admin User**:
   - Register first user
   - Manually update role in Supabase dashboard:
     - Go to Table Editor > profiles
     - Find your user
     - Change `role` from "employee" to "admin"

2. **Employee Users**:
   - Register additional accounts normally
   - They'll have "employee" role by default

### Sample Data

Add some sample transactions to see the dashboard in action:

**Income Examples:**
- Client: "ABC Corp", Amount: 50000, Type: Income
- Client: "XYZ Ltd", Amount: 75000, Type: Income

**Expense Examples:**
- Client: "Office Supplies", Amount: 5000, Type: Expense
- Client: "Software License", Amount: 12000, Type: Expense

### Image Uploads

For testing image uploads:
- Use screenshots from your device
- Any image format (PNG, JPG, etc.)
- Images are stored in Supabase Storage
- Public URLs are generated automatically

## Troubleshooting

### App won't start

```bash
# Clear cache and restart
npm start -- --clear
```

### Database connection error

1. Check your `.env` file has correct credentials
2. Verify Supabase project is active
3. Check internet connection

### Authentication issues

1. Check Supabase Auth settings:
   - Go to Authentication > Settings
   - Ensure Email auth is enabled
   - Disable email confirmation (for testing)

### Image upload fails

1. Check Supabase Storage settings:
   - Go to Storage
   - Verify "transaction-screenshots" bucket exists
   - Check RLS policies are correct

## Default Credentials for Testing

The app doesn't come with default credentials. You need to register your first user.

For a complete test environment:

1. Register Admin user: admin@yourcompany.com
2. Register Employee 1: dev@yourcompany.com
3. Register Employee 2: accountant@yourcompany.com

Then update the first user's role to "admin" in Supabase.

## Development Workflow

### Making Changes

1. Edit files in your code editor
2. Changes auto-reload in Expo
3. Check console for errors

### Testing Different Screens

- Use Expo DevTools to navigate
- Press `m` to open menu
- Shake device to open developer menu

### Viewing Database

1. Go to Supabase Dashboard
2. Table Editor to view/edit data
3. SQL Editor to run queries

## Next Steps

Once you've tested the app:

1. Customize branding (colors, app name)
2. Add more designations to the list
3. Configure proper email authentication
4. Set up production environment
5. Follow DEPLOYMENT.md for Play Store release

## Common Tasks

### Reset Database

```sql
-- In Supabase SQL Editor
DROP TABLE IF EXISTS tasks CASCADE;
DROP TABLE IF EXISTS transactions CASCADE;
DROP TABLE IF EXISTS profiles CASCADE;

-- Then re-run migrations
```

### Change App Name

Update `app.json`:
```json
{
  "expo": {
    "name": "Your Company Name"
  }
}
```

### Update Color Scheme

Search and replace color codes:
- Primary blue: #2563eb
- Background: #f8fafc
- Success green: #10b981
- Error red: #ef4444

## Getting Help

If you encounter issues:

1. Check console for error messages
2. Review Supabase logs
3. Verify environment variables
4. Check network requests in browser DevTools

## Video Tutorial

A complete video walkthrough is available at: [Coming Soon]

---

Ready to deploy? See DEPLOYMENT.md for Play Store release guide.
