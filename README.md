# Lifeboy Data GH — three-portal starter

This is the first front-end foundation for the separate customer, agent and admin experiences.

## Portal paths for the first deployment
- Customer: `/`
- Agent: `/agent/`
- Admin: `/admin/`

These are separate links on one Netlify site for initial testing. Later, DNS and hosting can map them to separate subdomains such as `agents.example.com` and `admin.example.com`, while all portals use one secure backend.

## Important status
This package is a front-end prototype only. Login forms and action buttons show preview messages. It does NOT yet:
- authenticate customers, agents or admins;
- accept or process real payments;
- create real wallets, commissions or withdrawals;
- send orders to DataMart;
- track supplier delivery in real time.

Do not enter real passwords or API keys into these demo pages.

## Deploy to the existing GitHub repository
Upload the contents of this folder into the repository root, keeping the `agent`, `admin`, and `assets` folders. The root `index.html` is the customer homepage. Netlify should publish from the repository root (`/`).

Keep a backup of the current live version before replacing files. If the GitHub upload workflow is confusing, do not delete anything; ask for step-by-step guidance.

## Next engineering stages
1. Secure backend and database.
2. Server-side DataMart API integration using a private environment variable for the API key.
3. Customer order creation and supplier status handling.
4. Agent accounts, commission ledger and withdrawal workflow.
5. Admin permissions, order queue, hold/release and refund controls.
6. Payment provider integration and end-to-end testing.

Never put a DataMart API key in HTML, JavaScript shipped to browsers, or a public GitHub repository.
