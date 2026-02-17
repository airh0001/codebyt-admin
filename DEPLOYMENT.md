# Deployment Guide - CodeByt ADMIN

This guide will walk you through deploying the CodeByt ADMIN app to the Google Play Store.

## Prerequisites

1. **Google Play Console Account** ($25 one-time fee)
2. **EAS (Expo Application Services) Account** (free tier available)
3. **Supabase Project** (configured and running)

## Step 1: Prepare Your App

### Update app.json

Update the following fields in `app.json`:

```json
{
  "expo": {
    "name": "CodeByt ADMIN",
    "slug": "codebyt-admin",
    "version": "1.0.0",
    "android": {
      "package": "com.yourcompany.codebytadmin",
      "versionCode": 1,
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#2563eb"
      },
      "permissions": [
        "CAMERA",
        "READ_EXTERNAL_STORAGE",
        "WRITE_EXTERNAL_STORAGE"
      ]
    }
  }
}
```

### Create App Icons

1. Create a 1024x1024px app icon
2. Save it as `assets/images/icon.png`
3. Create an adaptive icon (foreground) at `assets/images/adaptive-icon.png`

You can use tools like:
- [Icon Kitchen](https://icon.kitchen/)
- [App Icon Generator](https://www.appicon.co/)

## Step 2: Set Up EAS Build

### Install EAS CLI

```bash
npm install -g eas-cli
```

### Login to EAS

```bash
eas login
```

### Configure EAS

```bash
eas build:configure
```

This will create an `eas.json` file. Update it to:

```json
{
  "build": {
    "production": {
      "android": {
        "buildType": "apk"
      }
    },
    "preview": {
      "android": {
        "buildType": "apk"
      }
    },
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    }
  }
}
```

## Step 3: Configure Environment Variables

Set your Supabase credentials in EAS:

```bash
eas secret:create --scope project --name EXPO_PUBLIC_SUPABASE_URL --value your_supabase_url
eas secret:create --scope project --name EXPO_PUBLIC_SUPABASE_ANON_KEY --value your_supabase_anon_key
```

## Step 4: Build for Android

### Build Production APK

```bash
eas build --platform android --profile production
```

This will:
- Upload your code to EAS servers
- Build the Android APK
- Provide a download link when complete

### Build AAB (Recommended for Play Store)

For Play Store submission, use Android App Bundle (AAB):

Update `eas.json`:

```json
{
  "build": {
    "production": {
      "android": {
        "buildType": "app-bundle"
      }
    }
  }
}
```

Then build:

```bash
eas build --platform android --profile production
```

## Step 5: Test Your Build

1. Download the APK from EAS
2. Install on a physical Android device
3. Test all features:
   - Registration and Login
   - Transaction creation with image upload
   - Task creation and progress updates
   - Dashboard statistics
   - Profile management

## Step 6: Prepare Play Store Listing

### Required Assets

1. **App Icon** (512x512px)
2. **Feature Graphic** (1024x500px)
3. **Screenshots** (at least 2, recommended 4-8):
   - Dashboard
   - Transactions list
   - Add transaction screen
   - Tasks list
   - Profile screen

4. **Privacy Policy URL** (required)
5. **App Description**

### Description Template

**Short Description (80 characters max):**
```
Track company funds & employee tasks. Manage income, expenses & work progress.
```

**Full Description:**
```
CodeByt ADMIN is a comprehensive company management solution designed for small to medium-sized businesses. Track your financial transactions, manage employee tasks, and monitor work progress all in one place.

KEY FEATURES:

📊 FINANCIAL MANAGEMENT
• Track income and expenses
• Upload receipt screenshots
• Record UTR numbers for transactions
• Generate financial reports
• Monitor company balance in real-time

✅ TASK MANAGEMENT
• Assign tasks to employees
• Track progress (0-100%)
• Set due dates and priorities
• Monitor completion status
• View task history

👥 EMPLOYEE MANAGEMENT
• Role-based access control
• Designation tracking
• Secure authentication
• Individual task assignments

🔒 SECURITY
• Secure login with email/password
• Row-level security on all data
• Encrypted data storage
• Role-based permissions

Perfect for:
• Small business owners
• Team managers
• Accountants
• HR professionals
• Operations managers

Download CodeByt ADMIN today and streamline your company management!
```

## Step 7: Google Play Console Setup

### Create App

1. Go to [Google Play Console](https://play.google.com/console)
2. Click "Create app"
3. Fill in:
   - App name: CodeByt ADMIN
   - Default language: English (United States)
   - App or game: App
   - Free or paid: Free
4. Accept declarations and create app

### App Content

Complete all required sections:

1. **Privacy Policy**
   - Provide your privacy policy URL
   - Describe data collection practices

2. **App Access**
   - Select "All or some functionality is restricted"
   - Provide test credentials if needed

3. **Ads**
   - Select whether app contains ads

4. **Content Rating**
   - Complete questionnaire
   - Typically rated "Everyone"

5. **Target Audience**
   - Select age groups

6. **Data Safety**
   - Describe data collection
   - Declare data types collected:
     - Personal info (name, email, phone)
     - Financial info (transaction data)
     - Photos (receipt uploads)

### Store Listing

1. **App Details**
   - Short description
   - Full description

2. **Graphics**
   - App icon
   - Feature graphic
   - Phone screenshots (2-8)
   - 7-inch tablet screenshots (optional)
   - 10-inch tablet screenshots (optional)

3. **Categorization**
   - App category: Business
   - Tags: productivity, finance, business

### Release

1. **Production Track**
   - Create new release
   - Upload AAB file from EAS
   - Add release notes
   - Review and rollout

### Review Process

- Initial review: 1-3 days
- Updates: Usually within 24 hours
- Be prepared to respond to review feedback

## Step 8: Post-Launch

### Monitor

- Check Google Play Console for:
  - Crashes and ANRs
  - User reviews
  - Installation statistics
  - Uninstall rate

### Update

To release updates:

1. Increment version in app.json:
```json
{
  "version": "1.0.1",
  "android": {
    "versionCode": 2
  }
}
```

2. Build new version:
```bash
eas build --platform android --profile production
```

3. Upload to Play Console

## Troubleshooting

### Common Issues

1. **Build Fails**
   - Check error logs in EAS dashboard
   - Verify all dependencies are compatible
   - Ensure environment variables are set

2. **App Rejected**
   - Address specific feedback from Google
   - Update privacy policy if needed
   - Provide better screenshots or descriptions

3. **Permissions Issues**
   - Ensure all required permissions are declared
   - Provide permission rationale in app

### Support Resources

- [Expo Documentation](https://docs.expo.dev/)
- [EAS Build Documentation](https://docs.expo.dev/build/introduction/)
- [Google Play Console Help](https://support.google.com/googleplay/android-developer)

## Cost Breakdown

- **Google Play Console**: $25 (one-time)
- **EAS Build**: Free tier available (30 builds/month)
- **Supabase**: Free tier available
- **Total minimum**: $25

## Timeline

- App icon creation: 2-4 hours
- Screenshots preparation: 2-3 hours
- Play Store listing: 1-2 hours
- First build: 30-60 minutes
- Google review: 1-3 days
- **Total**: ~1 week from start to published

## Next Steps

After successful Play Store launch:

1. Set up analytics (Google Analytics for Firebase)
2. Implement crash reporting (Sentry)
3. Plan feature updates
4. Gather user feedback
5. Monitor performance metrics

Good luck with your launch! 🚀
