# Vercel Deployment Guide for Smart Attendance System

This repository is fully configured for deployment on **Vercel** using Python Serverless Functions.

---

## 🚀 Option 1: Deploying via Vercel CLI (Recommended)

1. **Install Vercel CLI** (if not already installed):
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy from the project root**:
   ```bash
   vercel
   ```
   Follow the interactive prompts:
   - **Set up and deploy?**: `y`
   - **Which scope?**: Select your account/team
   - **Link to existing project?**: `n`
   - **What's your project's name?**: `smart-attendance-system`
   - **In which directory is your code located?**: `./`

4. **Deploy to Production**:
   ```bash
   vercel --prod
   ```

---

## 🌐 Option 2: Deploying via GitHub & Vercel Dashboard

1. Push this project repository to **GitHub / GitLab / Bitbucket**.
2. Go to [Vercel Dashboard](https://vercel.com/dashboard) and click **Add New... -> Project**.
3. Import your GitHub repository.
4. Keep the Framework Preset as **Other** (Vercel will auto-detect `vercel.json` and `api/index.py`).
5. Click **Deploy**.

---

## 🔑 Environment Variables (Optional)

You can set custom environment variables in Vercel under **Project Settings -> Environment Variables**:

| Variable | Description | Recommended Value |
| :--- | :--- | :--- |
| `SECRET_KEY` | Flask session secret key | Generate a random hex string |
| `VERCEL` | Auto-detected flag | `1` |

---

## 📝 Technical Notes

- **Database Persistence**: On Vercel, the SQLite database is automatically copied to `/tmp/smart_attendance.db` on cold-start to prevent read-only filesystem errors. Note that data in `/tmp` is ephemeral and resets periodically across serverless function restarts. For a persistent production database, integrate hosted services such as Turso, Supabase, or Vercel Postgres.
- **Face Recognition**: Heavy ML binaries (`opencv-python`, `dlib`) are omitted from Vercel's `requirements.txt` to keep the bundle under Vercel's 50MB limit. The web application runs with verification bypass mode enabled on Vercel.
