# RouteKeeper Database & Supabase Setup Guide

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Supabase Project Setup](#supabase-project-setup)
- [Database Schema](#database-schema)
- [Environment Configuration](#environment-configuration)
- [Database Setup Scripts](#database-setup-scripts)
- [Authentication Configuration](#authentication-configuration)
- [Testing & Verification](#testing--verification)
- [Troubleshooting](#troubleshooting)
- [Development Tools](#development-tools)
- [Production Deployment](#production-deployment)

---

## 🎯 Overview

RouteKeeper uses **Supabase** as its backend, providing:
- **Authentication** with email confirmation
- **Database** with PostgreSQL
- **Real-time** subscriptions
- **Row Level Security (RLS)** for data protection
- **Storage** for future file uploads

This guide will help you set up the complete database infrastructure for RouteKeeper.

---

## 📋 Prerequisites

Before starting, ensure you have:

- [ ] **Supabase Account**: Sign up at [supabase.com](https://supabase.com)
- [ ] **Node.js 18+**: For running development tools
- [ ] **Git**: For version control
- [ ] **RouteKeeper Repository**: Cloned locally

---

## 🚀 Supabase Project Setup

### 1. Create New Supabase Project

1. **Go to Supabase Dashboard**: [app.supabase.com](https://app.supabase.com)
2. **Click "New Project"**
3. **Fill in details**:
   - **Name**: `route-keeper` (or your preferred name)
   - **Database Password**: Generate a strong password
   - **Region**: Choose closest to your users
4. **Click "Create new project"**

### 2. Get Project Credentials

Once created, go to **Settings > API** and copy:
- **Project URL** (e.g., `https://your-project.supabase.co`)
- **Anon Public Key** (starts with `eyJ...`)

---

## 🗃️ Database Schema

RouteKeeper uses three main tables:

### 📊 Table Structure

#### **profiles** Table
```sql
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  email TEXT UNIQUE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### **drives** Table
```sql
CREATE TABLE drives (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  start_time TIMESTAMP WITH TIME ZONE DEFAULT NOW() NOT NULL,
  end_time TIMESTAMP WITH TIME ZONE,
  start_latitude DECIMAL(10, 8),
  start_longitude DECIMAL(11, 8),
  end_latitude DECIMAL(10, 8),
  end_longitude DECIMAL(11, 8),
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### **stops** Table
```sql
CREATE TABLE stops (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  drive_id UUID REFERENCES drives(id) ON DELETE CASCADE NOT NULL,
  category TEXT CHECK (category IN ('gas', 'food', 'rest', 'maintenance', 'other')) NOT NULL,
  notes TEXT,
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 🔒 Row Level Security (RLS)

All tables have RLS enabled with policies ensuring users can only access their own data:

- **profiles**: Users can only view/update their own profile
- **drives**: Users can only access their own drives
- **stops**: Users can only access stops for their own drives

### 🔧 Database Functions

#### **handle_new_user()** Function
Automatically creates a profile when a new user signs up:

```sql
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
DECLARE
  username_value TEXT;
  counter INTEGER := 0;
BEGIN
  -- Get username from metadata or generate one
  username_value := COALESCE(NEW.raw_user_meta_data->>'username', 'user_' || substr(NEW.id::text, 1, 8));
  
  -- Handle duplicate usernames by adding a number suffix
  WHILE EXISTS (SELECT 1 FROM profiles WHERE username = username_value) LOOP
    counter := counter + 1;
    username_value := COALESCE(NEW.raw_user_meta_data->>'username', 'user_' || substr(NEW.id::text, 1, 8)) || '_' || counter::text;
  END LOOP;
  
  -- Insert profile with error handling
  BEGIN
    INSERT INTO profiles (id, username, email)
    VALUES (NEW.id, username_value, NEW.email);
  EXCEPTION
    WHEN unique_violation THEN
      -- If still getting unique violation, use timestamp-based username
      INSERT INTO profiles (id, username, email)
      VALUES (NEW.id, 'user_' || substr(NEW.id::text, 1, 8) || '_' || extract(epoch from now())::integer, NEW.email);
    WHEN OTHERS THEN
      -- Log the error but don't fail the user creation
      RAISE WARNING 'Error creating profile for user %: %', NEW.id, SQLERRM;
  END;
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### 🔄 Database Triggers

- **on_auth_user_created**: Automatically creates profile when user signs up
- **update_profiles_updated_at**: Updates `updated_at` timestamp on profile changes
- **update_drives_updated_at**: Updates `updated_at` timestamp on drive changes

---

## ⚙️ Environment Configuration

### 1. Create Environment File

Create `.env.local` in your project root:

```bash
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here

# App Configuration
NEXT_PUBLIC_APP_VERSION=2.0.0
NEXT_PUBLIC_APP_URL=http://localhost:3000

# For production (Netlify), these will be overridden by environment variables
# NEXT_PUBLIC_APP_URL=https://route-keeper.netlify.app
```

### 2. Replace Placeholder Values

Replace the placeholder values with your actual Supabase credentials:
- `your_supabase_project_url_here` → Your Supabase Project URL
- `your_supabase_anon_key_here` → Your Supabase Anon Key

### 3. Environment Variables Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project URL | `https://abc123.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your Supabase anonymous key | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` |
| `NEXT_PUBLIC_APP_VERSION` | App version | `2.0.0` |
| `NEXT_PUBLIC_APP_URL` | App URL for redirects | `http://localhost:3000` |

---

## 🗃️ Database Setup Scripts

### Quick Setup (Recommended)

Use the complete setup script for a fresh installation:

1. **Go to Supabase Dashboard > SQL Editor**
2. **Copy and paste** the contents of `dev-tools/routekeeper-complete-setup.sql`
3. **Click "Run"**

This script will:
- ✅ Create all tables with proper relationships
- ✅ Set up indexes for performance
- ✅ Enable Row Level Security (RLS)
- ✅ Create RLS policies
- ✅ Set up trigger functions
- ✅ Enable real-time subscriptions
- ✅ Verify the setup

### Manual Setup

If you prefer step-by-step setup, you can run the sections individually:

1. **Clean existing schema** (if needed)
2. **Create tables**
3. **Create indexes**
4. **Enable RLS**
5. **Create RLS policies**
6. **Create functions**
7. **Create triggers**
8. **Enable real-time**
9. **Verify setup**

### Database Constants

The application uses these constants for database operations:

```typescript
// Table names
export const TABLES = {
  profiles: 'profiles',
  drives: 'drives',
  stops: 'stops',
} as const;

// RLS policy names
export const POLICIES = {
  profiles: {
    viewOwn: 'Users can view own profile',
    updateOwn: 'Users can update own profile',
    insertOwn: 'Users can insert own profile',
  },
  drives: {
    viewOwn: 'Users can view own drives',
    insertOwn: 'Users can insert own drives',
    updateOwn: 'Users can update own drives',
  },
  stops: {
    viewOwn: 'Users can view stops for own drives',
    insertOwn: 'Users can insert stops for own drives',
  },
} as const;

// Function names
export const FUNCTIONS = {
  handleNewUser: 'handle_new_user',
  updateUpdatedAt: 'update_updated_at_column',
} as const;

// Trigger names
export const TRIGGERS = {
  onAuthUserCreated: 'on_auth_user_created',
  updateProfilesUpdatedAt: 'update_profiles_updated_at',
  updateDrivesUpdatedAt: 'update_drives_updated_at',
} as const;

// Index names
export const INDEXES = {
  drivesUserId: 'idx_drives_user_id',
  drivesStartTime: 'idx_drives_start_time',
  stopsDriveId: 'idx_stops_drive_id',
} as const;
```

---

## 🔐 Authentication Configuration

### 1. Enable Email Confirmation

1. **Go to Authentication > Settings**
2. **Enable "Enable email confirmations"**
3. **Set Site URL**:
   - **Development**: `http://localhost:3000`
   - **Production**: `https://route-keeper.netlify.app`

### 2. Configure Redirect URLs

Add these redirect URLs in **Authentication > Settings > Redirect URLs**:

```
http://localhost:3000/auth/confirm
https://route-keeper.netlify.app/auth/confirm
http://localhost:3000/auth/resend
https://route-keeper.netlify.app/auth/resend
```

### 3. Email Templates (Optional)

Customize email templates in **Authentication > Email Templates**:
- **Confirm signup**: Customize the confirmation email
- **Reset password**: Customize password reset emails

### 4. Authentication Flow Configuration

RouteKeeper uses PKCE (Proof Key for Code Exchange) flow for enhanced security:

```typescript
export const supabase = createBrowserClient(supabaseUrl, supabaseKey, {
  auth: {
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: true,
    storage: typeof window !== 'undefined' ? window.localStorage : undefined,
    storageKey: 'sb-auth-token',
    flowType: 'pkce',
  },
  global: {
    headers: {
      'X-Client-Info': 'route-keeper-web',
    },
  },
});
```

---

## 🧪 Testing & Verification

### 1. Run Verification Script

Test your database setup:

```bash
node dev-tools/verify-database.js
```

This will check:
- ✅ Database connection
- ✅ Table existence and structure
- ✅ RLS policies
- ✅ Environment variables
- ✅ Authentication connection

### 2. Run Complete Test Suite

For comprehensive testing:

```bash
node dev-tools/test-api-complete.js
```

This tests:
- ✅ User signup and profile creation
- ✅ Drive creation and management
- ✅ Stop recording
- ✅ Data retrieval
- ✅ RLS policy enforcement

### 3. Manual Testing

1. **Start the development server**: `npm run dev`
2. **Go to**: `http://localhost:3000/signup`
3. **Create a test account**
4. **Check email confirmation**
5. **Test login and dashboard access**

### 4. Email Confirmation Testing

1. **Sign up with a real email address**
2. **Check your email for confirmation link**
3. **Click the confirmation link**
4. **Verify you can sign in**

If email confirmation isn't working, use the debug page:
- Go to `http://localhost:3000/debug-url`
- Paste the confirmation URL to see what parameters are being sent

---

## 🔧 Troubleshooting

### Common Issues

#### ❌ "Database setup required" Error
**Cause**: Database tables or functions don't exist
**Solution**: Run the complete setup script in Supabase SQL Editor

#### ❌ "Invalid API key" Error
**Cause**: Wrong or missing environment variables
**Solution**: Check your `.env.local` file and Supabase credentials

#### ❌ "Profile creation failed" Error
**Cause**: Trigger function not working properly
**Solution**: Check the trigger function in Supabase SQL Editor

#### ❌ "RLS policy violation" Error
**Cause**: Row Level Security policies not set up correctly
**Solution**: Verify RLS policies are correctly configured

#### ❌ "Email confirmation not working" Error
**Cause**: Email settings not configured properly
**Solution**: Check authentication settings and redirect URLs

#### ❌ "Invalid confirmation link" Error
**Cause**: URL parameters not being handled correctly
**Solution**: Check the confirmation page implementation

### Debug Tools

#### 1. Database Status Check
```bash
node dev-tools/verify-database.js
```
Checks database connection, tables, and basic functionality.

#### 2. Trigger Function Debug
```bash
node dev-tools/debug-trigger.js
```
Debugs the profile creation trigger function.

#### 3. Email Confirmation Debug
```bash
node dev-tools/check-email-status.js
```
Checks email confirmation status and provides troubleshooting steps.

#### 4. Signup Error Capture
```bash
node dev-tools/capture-signup-error.js
```
Captures detailed signup error information.

#### 5. User Cleanup
```bash
node dev-tools/delete-user.js
```
Cleans up test user data from the database.

### Fix Scripts

#### 1. Fix Trigger Function
```sql
-- Run in Supabase SQL Editor
-- See: dev-tools/fix-trigger-final.sql
```

#### 2. Fix RLS Policies
```sql
-- Run in Supabase SQL Editor
-- See: dev-tools/check-and-fix-trigger.sql
```

#### 3. Complete Database Reset
```sql
-- Run in Supabase SQL Editor
-- See: dev-tools/routekeeper-complete-setup.sql
```

---

## 🛠️ Development Tools

### Available Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| `verify-database.js` | Check database state | `node dev-tools/verify-database.js` |
| `test-api-complete.js` | Full API test suite | `node dev-tools/test-api-complete.js` |
| `debug-trigger.js` | Debug trigger function | `node dev-tools/debug-trigger.js` |
| `check-email-status.js` | Check email confirmation | `node dev-tools/check-email-status.js` |
| `capture-signup-error.js` | Capture signup errors | `node dev-tools/capture-signup-error.js` |
| `delete-user.js` | Clean up test data | `node dev-tools/delete-user.js` |
| `fix-profile-issue.js` | Fix profile creation issues | `node dev-tools/fix-profile-issue.js` |

### Database Status Component

Use the `DatabaseStatus` component to check connection in the UI:

```tsx
import { DatabaseStatus } from '@/components/common/DatabaseStatus';

// Add to any page for debugging
<DatabaseStatus />
```

### Debug Pages

RouteKeeper includes debug pages for troubleshooting:

- **`/debug-url`**: Debug email confirmation URLs
- **Database Status Component**: Check database connection status

---

## 🚀 Production Deployment

### Netlify Configuration

For production deployment on Netlify:

1. **Set Environment Variables** in Netlify dashboard:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   NEXT_PUBLIC_APP_URL=https://route-keeper.netlify.app
   ```

2. **Configure Supabase** for production:
   - **Site URL**: `https://route-keeper.netlify.app`
   - **Redirect URLs**: Add production URLs

3. **Deploy Settings**:
   - **Build Command**: `npm run build`
   - **Publish Directory**: `.next`
   - **Node Version**: `18`

### Environment Detection

The application automatically detects the environment:

```typescript
// Development
const isDevelopment = process.env.NODE_ENV === 'development';
const baseUrl = isDevelopment ? 'http://localhost:3000' : 'https://route-keeper.netlify.app';

// Email redirect URLs automatically use window.location.origin
emailRedirectTo: `${window.location.origin}/auth/confirm`
```

### Production Checklist

Before deploying to production:

- [ ] **Database setup complete** in Supabase
- [ ] **Environment variables** set in Netlify
- [ ] **Email confirmation** configured
- [ ] **Redirect URLs** added for production domain
- [ ] **RLS policies** tested and working
- [ ] **Trigger functions** tested and working
- [ ] **Build passes** without errors
- [ ] **Email templates** customized (optional)

---

## 📚 Additional Resources

### Supabase Documentation
- [Supabase Documentation](https://supabase.com/docs)
- [Authentication](https://supabase.com/docs/guides/auth)
- [Database](https://supabase.com/docs/guides/database)
- [Row Level Security](https://supabase.com/docs/guides/auth/row-level-security)

### RouteKeeper Specific
- [CHANGELOG.md](./CHANGELOG.md) - Version history and changes
- [README.md](./README.md) - Project overview and setup
- [dev-tools/](./dev-tools/) - Database setup and debugging scripts

### Support
- **Issues**: Create an issue in the GitHub repository
- **Discussions**: Use GitHub Discussions for questions
- **Email**: Contact the development team

---

## 🔄 Database Migration Guide

### From Previous Versions

If you're upgrading from a previous version:

1. **Backup your data** (export from Supabase dashboard)
2. **Run the complete setup script** to ensure all features are available
3. **Test the application** thoroughly
4. **Update environment variables** if needed

### Schema Changes

Major schema changes are documented in the [CHANGELOG.md](./CHANGELOG.md) file.

---

## 🎯 Best Practices

### Development
- **Use environment variables** for all configuration
- **Test database changes** with the verification scripts
- **Keep your Supabase project updated**
- **Use the debug tools** when troubleshooting

### Production
- **Enable RLS** on all tables
- **Use strong passwords** for database access
- **Monitor your usage** in Supabase dashboard
- **Set up proper backup** procedures

### Security
- **Never commit** `.env.local` to version control
- **Use PKCE flow** for authentication
- **Implement proper error handling**
- **Validate all user inputs**

---

**This guide should help you set up and maintain the RouteKeeper database infrastructure. For additional help, refer to the troubleshooting section or create an issue in the repository.**
