MY DIARY — STARTER APP

Included: responsive diary interface, pink/blue themes, local entries, moods, calendar, photo memories, reminders, export, PWA files, membership/pricing preview, free-member ad placeholder and business dashboard preview.

IMPORTANT: This is a front-end demo. It does not yet include real user accounts, cloud sync, secure server storage, payment checkout, recurring billing, verified revenue reports or live advertising. The local PIN is not secure account authentication. Do not store sensitive diary content until the secure backend is implemented.

LOCAL PREVIEW: Open index.html. For PWA testing, serve over localhost or HTTPS (for example: python -m http.server 8000).

MONETIZATION PLAN (WORLDWIDE): Proposed pricing is $2.99 monthly and $24.99 yearly. Prices are provisional.
1. Connect Supabase authentication and database. Enable Row Level Security so users can access only their own entries and media. Never expose service-role keys in browser code.
2. Verify payment provider eligibility for a business based in Kenya, international card acceptance, supported currencies, settlement, recurring billing, fees, refunds and chargebacks before selecting one.
3. Create checkout sessions on a trusted server/function. Verify signed provider webhooks server-side before granting Premium. Never trust a client redirect or browser flag.
4. Track subscription status, renewal, cancellation, failed payments, refunds and grace periods in the database.
5. For native app-store versions, check current Apple/Google digital-subscription and in-app purchase rules for each storefront/region.
6. Connect an approved ad network for Free members only. Do not place ads in private diary entries, writing screens or photo memories. Add privacy disclosures and consent controls where required; never send diary text or mood data to advertisers.
7. Protect the admin dashboard using server-verified admin roles and reconcile revenue with provider reports.

Suggested tables: profiles; entries; media; subscriptions; payment_events; admin_roles.
