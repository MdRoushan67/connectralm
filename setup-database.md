# Quick Database Setup Instructions

## Run This SQL in Supabase

1. **Open Supabase Dashboard:**
   - Go to: https://supabase.com/dashboard/project/fjculqsgvzjmtqajrzwe
   - Click on **SQL Editor** in the left sidebar

2. **Create New Query:**
   - Click **New Query** button
   - Or use the SQL Editor directly

3. **Copy and Paste:**
   - Open the file `supabase-schema.sql` in this folder
   - Copy ALL the contents (Ctrl+A, Ctrl+C)
   - Paste into Supabase SQL Editor (Ctrl+V)

4. **Run the Query:**
   - Click the **Run** button (or press Ctrl+Enter)
   - Wait for "Success" message

5. **Verify:**
   - Go to **Table Editor** in Supabase
   - You should see these tables:
     - profiles
     - communities
     - community_members
     - posts
     - post_likes
     - comments
     - follows
     - saved_posts
     - notifications
     - trending_topics

6. **Check Storage:**
   - Go to **Storage** in Supabase
   - You should see these buckets:
     - avatars
     - covers
     - posts
     - reels
     - community-avatars
     - community-covers

## That's It!

Once the schema is run, your database is ready and you can start using the app!

