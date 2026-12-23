# Make the chat robot use real AI

GitHub Pages is public, so the API key must never go in the website. This small
Cloudflare Worker keeps the key secret and answers for your site.

1. Create an API key at console.anthropic.com (add a few dollars of credit; a Claude chat subscription does not include API use). Chat answers here cost a tiny fraction of a cent each.
2. Create a free account at cloudflare.com.
3. In VS Code terminal, inside this `worker` folder:
   ```
   npm install -g wrangler
   wrangler login
   ```
4. Open `wrangler.toml` and set `ALLOWED_ORIGINS` to your site address(es). It is already filled in for your domain and GitHub address.
5. Save the key as a secret, then deploy:
   ```
   wrangler secret put ANTHROPIC_API_KEY
   wrangler deploy
   ```
   Wrangler prints an address like `https://portfolio-ai.YOURNAME.workers.dev`.
6. In `index.html`, search for `AI_ENDPOINT` and set `var AI_ENDPOINT="https://portfolio-ai.YOURNAME.workers.dev";`, then commit and push.
7. In the Anthropic console set a monthly spend limit so the cost can never surprise you.

If the worker is down or the credit runs out, the robot falls back to its built-in answers.

To test on your own computer, copy `.dev.vars.example` to `.dev.vars`, fill in the key and run `wrangler dev`. Never commit `.dev.vars`.
