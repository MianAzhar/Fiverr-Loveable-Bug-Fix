# 📌 Bug Fix Report & Setup Notes

This project is a Vite + React + TypeScript app using shadcn-ui and Tailwind CSS, with Supabase (DB + Edge Functions) for persistence and emails.

## What I fixed

1) **Leads weren’t saved to the database**  
   - The form submitted straight to the email function instead of inserting into `public.leads`.  
   - ✅ **Fix:** Insert into `leads` first (with a lightweight `session_id`), then send the confirmation email.  
   - **Files:** `src/components/LeadCaptureForm.tsx`

2) **Email function was called twice**  
   - Duplicate `supabase.functions.invoke('send-confirmation')`.  
   - ✅ **Fix:** Remove the first call and keep a single call after a successful DB insert.  
   - **Files:** `src/components/LeadCaptureForm.tsx`

3) **Supabase Edge Function issues**  
   - Used `RESEND_PUBLIC_KEY` (incorrect). Resend expects `RESEND_API_KEY`.  
   - Picked `choices[1]` from OpenAI response instead of the first item.  
   - ✅ **Fixes:**  
     - Switched to `RESEND_API_KEY`.  
     - Safely read `choices?.[0]?.message?.content`.  
   - **Files:** `supabase/functions/send-confirmation/index.ts`

## How to run (local)

1. **Install deps**
   ```bash
   npm install
   ```

2. **Start Supabase (optional if you use your hosted project)**
   ```bash
   supabase start
   supabase db reset   # applies migrations in /supabase/migrations
   ```

3. **Set Edge Function secrets (required for emails + AI copy)**
   ```bash
   supabase functions secrets set RESEND_API_KEY=your_resend_api_key
   supabase functions secrets set OPENAI_API_KEY=your_openai_api_key
   ```

4. **Run the app**
   ```bash
   npm run dev
   ```

## Verify

- Submit the form → a row appears in `public.leads`.  
- You receive a welcome email (make sure your Resend sender domain/address is verified).  

## Notes / TODO

- The Supabase anon URL/key are hardcoded in `src/integrations/supabase/client.ts`. That works, but for production you should switch to:
  ```ts
  const SUPABASE_URL = import.meta.env.VITE_SUPABASE_URL
  const SUPABASE_PUBLISHABLE_KEY = import.meta.env.VITE_SUPABASE_ANON_KEY
  ```
  and add a `.env.local`.

- Sender: `from` must be a verified sender in Resend. Replace the placeholder address with yours.

---

# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/94b52f1d-10a5-4e88-9a9c-5c12cf45d83a

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/94b52f1d-10a5-4e88-9a9c-5c12cf45d83a) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/94b52f1d-10a5-4e88-9a9c-5c12cf45d83a) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/tips-tricks/custom-domain#step-by-step-guide)
