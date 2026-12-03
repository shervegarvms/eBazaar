# EBAAZAAR – OpenRouter AI Product Recommendation Demo

A responsive e-commerce storefront prototype. Customers describe their needs, budget, preferred category and priority. A Netlify serverless function sends the preferences and current demo catalogue to OpenRouter. The AI may recommend only catalogue product IDs; the browser displays the matching catalogue records.

## Included
- Responsive storefront with sample products and category filters
- Search, demo cart and browser-local product addition
- AI recommendation form and result cards
- Secure Netlify Function proxy (API key stays server-side)
- Netlify deployment configuration

## Run locally
The storefront can be opened as static HTML, but the AI endpoint requires a Netlify Functions-compatible local server.

1. Install Node.js and Netlify CLI.
2. In this folder, run `npm install -g netlify-cli`.
3. Create a local `.env` file (do not commit it) containing:
   `OPENROUTER_API_KEY=your_key_here`
   `OPENROUTER_MODEL=openai/gpt-4o-mini`
4. Run `netlify dev`.
5. Open the local URL shown by Netlify CLI.

The default model is an example. Change `OPENROUTER_MODEL` to a model currently available to your OpenRouter account.

## Deploy to Netlify
1. Create an OpenRouter account and API key at https://openrouter.ai/settings/keys.
2. Push this folder to a GitHub repository.
3. In Netlify, choose **Add new site → Import an existing project** and connect the repository.
4. Build command: leave blank. Publish directory: `.`. The included `netlify.toml` configures the function directory.
5. In **Site configuration → Environment variables**, add:
   - `OPENROUTER_API_KEY` = your private OpenRouter key
   - `OPENROUTER_MODEL` = a model ID available in your OpenRouter account (optional)
   - `OPENROUTER_SITE_URL` = your deployed site URL (optional)
6. Trigger a deploy. Test the recommendation form on the deployed site.

## Important security and production notes
- Never put the OpenRouter key in `index.html`, browser JavaScript, GitHub, or any public file.
- The included product list and admin additions are demo data stored in each visitor's browser. They are not shared across customers or devices.
- This prototype has no real checkout, payment processing, inventory synchronization, customer accounts, or production admin authentication.
- Before commercial launch, connect a server-side database (for example Supabase), implement authenticated admin roles, validate inventory and prices server-side, add rate limiting/abuse protection, and review privacy/consumer-protection obligations.
- AI output is filtered so only IDs from the supplied catalogue can be displayed. Still verify product details before purchase.
