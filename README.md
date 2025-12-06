# Connect Realm by TechgramLabs

A futuristic, glassmorphic social learning platform that combines the best features of LinkedIn, Instagram, and Reddit, specifically curated for educational purposes.

## Features

- 🎓 **Educational Focus**: Social network exclusively for students and learners
- 📱 **Feed System**: Posts, reels, trending topics, and personalized content
- 👥 **Communities**: Create and join communities based on exams and interests
- 🤖 **AI Features**: Long Cat API integration for personalized recommendations, bio generation, skill analysis, and career guidance
- 📸 **Media Upload**: Support for images and videos (posts and reels)
- 👤 **User Profiles**: Complete profile management with image uploads
- 🔐 **Authentication**: Sign up with Google, Email, or Phone (OTP)
- 🎨 **Modern UI**: Futuristic glassmorphic design with dark theme

## Tech Stack

- **Frontend**: React + TypeScript + Vite
- **UI Library**: Radix UI + Tailwind CSS
- **Backend**: Supabase (PostgreSQL + Storage + Auth)
- **AI**: Long Cat API
- **State Management**: TanStack Query (React Query)

## Setup Instructions

### 1. Environment Variables

Create a `.env` file in the `arcadia-verse` directory:

```env
VITE_SUPABASE_URL=https://fjculqsgvzjmtqajrzwe.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImZqY3VscXNndnpqbXRxYWpyendlIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjQ5NTI3MzEsImV4cCI6MjA4MDUyODczMX0.6qNdxX2nzyWRZjv3xBqSDVry9qE0DrVim3pTUnklPOU
VITE_LONGCAT_API_KEY=ak_1qU6Af6Qe0Dq7Hc5hp6OZ1Ei6Nx8F
```

### 2. Database Setup

1. Go to your Supabase project dashboard
2. Navigate to the SQL Editor
3. Run the SQL script from `supabase-schema.sql` to create all necessary tables, policies, and functions

### 3. Install Dependencies

```bash
cd arcadia-verse
npm install
```

### 4. Run Development Server

```bash
npm run dev
```

The app will be available at `http://localhost:8080`

## Project Structure

```
arcadia-verse/
├── src/
│   ├── components/
│   │   ├── ai/              # AI Dashboard components
│   │   ├── explore/         # Explore section
│   │   ├── groups/          # Communities/Groups
│   │   ├── home/            # Home feed components
│   │   ├── layout/          # Layout components (Sidebar, TopBar)
│   │   ├── onboarding/      # Onboarding form
│   │   ├── profile/         # Profile components
│   │   ├── reels/           # Reels section
│   │   └── ui/              # Reusable UI components
│   ├── hooks/               # Custom React hooks
│   │   ├── useAuth.ts       # Authentication hook
│   │   ├── useProfile.ts    # Profile management
│   │   ├── usePosts.ts      # Posts and reels
│   │   ├── useCommunities.ts # Communities
│   │   └── useComments.ts   # Comments
│   ├── lib/
│   │   ├── supabase.ts      # Supabase client
│   │   ├── longcat.ts       # Long Cat API integration
│   │   └── utils.ts         # Utility functions
│   └── pages/               # Page components
├── supabase-schema.sql      # Database schema
└── package.json
```

## Key Features Implementation

### Authentication
- Email/Password signup and login
- Google OAuth
- Phone OTP authentication
- Automatic profile creation on signup
- Onboarding flow after signup

### Posts & Reels
- Create posts with text, images, and videos
- Hashtag support
- Like, comment, and share functionality
- Reels with video playback
- Feed filtering (For You, Following, Trending)

### Communities
- Create communities with categories
- Join/leave communities
- Public and private communities
- Community member management

### Profile Management
- Edit profile information
- Upload avatar and cover images
- Display posts, reels, and saved content
- Skills, education, and experience sections

### AI Features
- Generate professional bios
- Skill analysis based on content
- Career path suggestions
- Community recommendations
- AI chat assistant

## Database Schema

The database includes tables for:
- `profiles` - User profiles
- `posts` - Posts and reels
- `communities` - Community information
- `community_members` - Community memberships
- `comments` - Post comments
- `post_likes` - Post likes
- `follows` - User follows
- `saved_posts` - Saved posts
- `notifications` - User notifications

See `supabase-schema.sql` for complete schema.

## Storage Buckets

The following storage buckets are configured:
- `avatars` - User profile pictures
- `covers` - User cover images
- `posts` - Post media
- `reels` - Reel videos
- `community-avatars` - Community avatars
- `community-covers` - Community covers

## Deployment

### Deploy to Vercel

1. **Push your code to Git repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

2. **Import to Vercel**
   - Go to [vercel.com](https://vercel.com) and sign in
   - Click "Add New Project"
   - Import your Git repository
   - Vercel will auto-detect Vite settings

3. **Add Environment Variables**
   In Vercel project settings, add:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_LONGCAT_API_KEY`

4. **Deploy**
   - Click "Deploy"
   - Your app will be live in minutes!

5. **Update Supabase Redirect URLs**
   - Go to Supabase Dashboard → Authentication → URL Configuration
   - Add your Vercel URL: `https://your-project.vercel.app`

For detailed deployment instructions, see [DEPLOYMENT.md](./DEPLOYMENT.md)

## Contributing

This is a private project for TechgramLabs. For questions or issues, please contact the development team.

## License

Proprietary - TechgramLabs
