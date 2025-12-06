# Troubleshooting Guide

## Create Post Not Working

### Common Issues:

1. **"Not authenticated" error**
   - Make sure you're logged in
   - Check browser console for auth errors
   - Try logging out and logging back in

2. **"Failed to create profile" error**
   - The system will auto-create a profile if missing
   - If this fails, complete onboarding first
   - Check Supabase profiles table exists

3. **"Failed to upload media" error**
   - Check storage buckets exist in Supabase:
     - `posts` bucket for images
     - `reels` bucket for videos
   - Verify storage policies are set correctly
   - Check file size (should be under 50MB)

4. **Database errors**
   - Ensure `posts` table exists
   - Check RLS policies allow inserts
   - Verify user has a profile in `profiles` table

### Fix Steps:

1. **Check Database Schema:**
   ```sql
   -- Run in Supabase SQL Editor
   SELECT * FROM posts LIMIT 1;
   SELECT * FROM profiles WHERE id = auth.uid();
   ```

2. **Check Storage Buckets:**
   - Go to Supabase → Storage
   - Verify `posts` and `reels` buckets exist
   - Check they're public

3. **Check Browser Console:**
   - Open DevTools (F12)
   - Look for errors in Console tab
   - Check Network tab for failed requests

## Create Community Not Working

### Common Issues:

1. **"Not authenticated" error**
   - Same as post creation
   - Ensure you're logged in

2. **"Failed to create community" error**
   - Check `communities` table exists
   - Verify RLS policies
   - Check required fields (name, description, category)

3. **"Failed to join as admin" error**
   - Community is created but auto-join fails
   - This is non-critical, you can join manually
   - Check `community_members` table

### Fix Steps:

1. **Verify Tables:**
   ```sql
   SELECT * FROM communities LIMIT 1;
   SELECT * FROM community_members LIMIT 1;
   ```

2. **Check RLS Policies:**
   - Go to Supabase → Authentication → Policies
   - Verify policies for `communities` table allow inserts

3. **Test with SQL:**
   ```sql
   -- Test insert (replace with your user ID)
   INSERT INTO communities (name, description, category, creator_id)
   VALUES ('Test Community', 'Test Description', 'JEE', auth.uid())
   RETURNING *;
   ```

## General Database Issues

### If nothing works:

1. **Re-run Database Schema:**
   - Go to Supabase SQL Editor
   - Copy entire `supabase-schema.sql`
   - Run it again (it uses IF NOT EXISTS, so safe)

2. **Check Environment Variables:**
   - Verify `.env` file exists
   - Check values are correct
   - Restart dev server after changing `.env`

3. **Clear Browser Cache:**
   - Clear localStorage
   - Clear sessionStorage
   - Hard refresh (Ctrl+Shift+R)

4. **Check Supabase Dashboard:**
   - Go to Logs → API Logs
   - Look for errors
   - Check Authentication → Users

## Still Not Working?

1. Check browser console for detailed errors
2. Check Supabase logs for database errors
3. Verify all tables and policies are created
4. Ensure user profile exists before creating posts/communities

