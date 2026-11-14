# No-payment deployment checklist

This website is a static HTML/CSS/JavaScript site. It does not need a server, database, or paid hosting to go live.

## 1. Create the GitHub repository

Create a **private** repository named `pundix-rwanda-site` under the Pundix organization or the company owner's GitHub account. Do not upload passwords, API keys, card details, or `.env` files.

From this folder, run:

```bash
git init
git add .
git commit -m "Initial Pundix Rwanda website"
git branch -M main
git remote add origin https://github.com/REPLACE_OWNER/pundix-rwanda-site.git
git push -u origin main
```

Replace `REPLACE_OWNER` with the actual GitHub username or organization. Use GitHub's browser sign-in or GitHub CLI authentication; never paste a password into the terminal.

## 2. Connect Cloudflare Pages

1. Log in to Cloudflare.
2. Choose **Workers & Pages**.
3. Choose **Create application → Pages → Connect to Git**.
4. Authorize GitHub and select `pundix-rwanda-site`.
5. Choose the `main` branch.
6. Use these settings:
   - Framework preset: `None`
   - Build command: leave empty
   - Build output directory: `/`
   - Root directory: `/`
7. Deploy.

Cloudflare Pages should serve `index.html` directly. Static asset hosting is suitable for this project and does not require a paid plan.

## 3. Add the domain later

After `pundixrwanda.com` is purchased:

1. Add the domain to Cloudflare.
2. In Pages, open the project → **Custom domains**.
3. Add `pundixrwanda.com` and `www.pundixrwanda.com`.
4. Follow Cloudflare's DNS instructions.
5. Wait for HTTPS to become active.
6. Test both the root and `www` addresses.

Do not purchase the domain through a third party until confirming the exact renewal price and that the account is owned by Pundix Rwanda Limited.

## 4. Pre-launch content tasks

Before public launch, replace the illustrative photos in `assets/` with Pundix-owned or properly licensed photography, replace contact placeholders, and connect the inquiry form to a secure endpoint.

## 5. Form and AI agent

The current form intentionally does not send email yet. The secure next step is a server-side endpoint, ideally a Cloudflare Worker, that accepts the form fields and sends a notification to `admin@pundixrwanda.com`.

Only after basic email delivery works should AI be added for classification, acknowledgement drafting, and follow-up questions. Keep price quotes, availability, delivery dates, bookings, and contractual commitments behind human approval.
