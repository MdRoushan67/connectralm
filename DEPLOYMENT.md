# Connect Realm - Deployment Guide

## Step 1: Run Database Schema

### Option A: Using Supabase Dashboard (Recommended)

1. Go to your Supabase project: https://supabase.com/dashboard/project/fjculqsgvzjmtqajrzwe
2. Navigate to **SQL Editor** in the left sidebar
3. Click **New Query**
4. Copy the entire contents of `supabase-schema.sql`
5. Paste it into the SQL Editor
6. Click **Run** (or press Ctrl+Enter)
7. Wait for all queries to complete successfully

### Option B: Using Supabase CLI

```bash
# Install Supabase CLI (if not installed)
npm install -g supabase

# Login to Supabase
supabase login

# Link your project
supabase link --project-ref fjculqsgvzjmtqajrzwe

# Run the schema
supabase db push
```

## Step 2: Verify Database Setup

After running the schema, verify these tables exist:
- ✅ profiles
- ✅ communities
- ✅ community_members
- ✅ posts
- ✅ post_likes
- ✅ comments
- ✅ follows
- ✅ saved_posts
- ✅ notifications
- ✅ trending_topics

Verify storage buckets exist:
- ✅ avatars
- ✅ covers
- ✅ posts
- ✅ reels
- ✅ community-avatars
- ✅ community-covers

## Step 3: Deploy to Vercel (Recommended)

### Prerequisites
- GitHub account
- Vercel account (free tier works)

### Steps:

1. **Push code to GitHub:**
   ```bash
   cd "C:\Users\Md Rojid Alam\Downloads\connect"
   git init
   git add .
   git commit -m "Initial commit - Connect Realm"
   git branch -M main
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

2. **Deploy to Vercel:**
   - Go to https://vercel.com
   - Click "New Project"
   - Import your GitHub repository
   - Add Environment Variables:
     - `VITE_SUPABASE_URL` = `https://fjculqsgvzjmtqajrzwe.supabase.co`
     - `VITE_SUPABASE_ANON_KEY` = `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImZqY3VscXNndnpqbXRxYWpyendlIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjQ5NTI3MzEsImV4cCI6MjA4MDUyODczMX0.6qNdxX2nzyWRZjv3xBqSDVry9qE0DrVim3pTUnklPOU`
     - `VITE_LONGCAT_API_KEY` = `ak_1qU6Af6Qe0Dq7Hc5hp6OZ1Ei6Nx8F`
   - Click "Deploy"
   - Wait for deployment to complete

3. **Configure Vercel:**
   - The `vercel.json` file is already configured
   - Framework: Vite (auto-detected)
   - Build Command: `npm run build`
   - Output Directory: `dist`

## Step 4: Deploy to Netlify (Alternative)

1. **Push code to GitHub** (same as above)

2. **Deploy to Netlify:**
   - Go to https://netlify.com
   - Click "New site from Git"
   - Connect your GitHub repository
   - Build settings:
     - Build command: `npm run build`
     - Publish directory: `dist`
   - Add Environment Variables (same as Vercel)
   - Click "Deploy site"

## Step 5: Deploy to Other Platforms

### Railway
- Connect GitHub repo
- Add environment variables
- Build command: `npm run build`
- Start command: `npm run preview`

### Render
- Connect GitHub repo
- Add environment variables
- Build command: `npm run build`
- Static site deployment

## Step 6: Update Supabase Auth Settings

After deployment, update your Supabase Auth settings:

1. Go to Supabase Dashboard → Authentication → URL Configuration
2. Add your production URL to:
   - **Site URL**: `https://your-app.vercel.app`
   - **Redirect URLs**: 
     - `https://your-app.vercel.app/**`
     - `https://your-app.vercel.app/auth/callback`

## Step 7: Test Deployment

1. Visit your deployed URL
2. Test signup/login
3. Test creating posts
4. Test uploading images
5. Test community creation

## Troubleshooting

### Database Issues
- Check Supabase logs for SQL errors
- Verify all tables were created
- Check RLS policies are enabled

### Build Issues
- Ensure all environment variables are set
- Check build logs for errors
- Verify Node.js version (18+ recommended)

### Runtime Issues
- Check browser console for errors
- Verify API keys are correct
- Check network requests in DevTools

## Local Development

To run locally:
```bash
cd "C:\Users\Md Rojid Alam\Downloads\connect"
npm run dev
```

The app will be available at `http://localhost:8080`
