# Jums Treat & Surprise

Official website source for Jums Treat & Surprise, Basin Gate Road, Ilorin, Kwara State.

**Tagline:** We satisfy cravings and create everlasting memories.

## Business
- Call / WhatsApp: 08122880203
- Instagram: @Jums_treat_surprise
- TikTok: @chefandbaker_in_ilorin

## Project direction
- Source control: GitHub
- Hosting: Vercel
- Backend and media storage: Supabase

The first source import preserves the existing website and campaign-generator files. The Wix catalogue adapter is legacy code and must be replaced with the Supabase integration before production launch. Booking and order forms currently prepare WhatsApp inquiries; they do not yet save records to Supabase.

## Security notes
- Never commit .env, .env.local, Supabase service-role keys, passwords, or private tokens.
- Only the Supabase publishable/anon key may be used in browser code, together with correctly configured Row Level Security policies.
- Validate all submitted data and calculate prices on the server before accepting payments or orders.

## Local preview
Open index.html in a local development server. The project uses native browser JavaScript modules.
