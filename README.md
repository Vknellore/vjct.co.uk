# VJ CloudTech Website (vjct.co.uk)

Premium static site for VJ CloudTech — IT, SAP SuccessFactors, cloud and cybersecurity partner.

## What's included

- Polished multi-page site (Home, About, Services, Industries, AI Assistant, Contact, Login)
- Shared design system (navy / primary blue, richer grading, consistent cards and CTAs)
- Floating AI chat widget + full AI page
- Contact form → same Zapier webhook notification pipeline
- Login page with demo accounts; session stored in localStorage and **auto-fills** the contact form
- Ready for a real AI endpoint via `window.VJ_AI_ENDPOINT`

## Demo login (auto-fill)

| Email | Password | Role |
|-------|----------|------|
| demo@vjct.co.uk | demo123 | Client |
| admin@vjct.co.uk | admin123 | Admin |

After login you are redirected to Contact with name, email, company and phone pre-filled.

## Email / notifications

Uses the existing Zapier catch hook:

`https://hooks.zapier.com/hooks/catch/26526447/ucfeqg8/`

Events: `visitor_open`, `contact_form_submit`, `ai_chat_message`, `login_success`.

## AI

By default the chat uses a high-quality local keyword engine (SAP, cloud, security, pricing, managed IT).

To connect a real model, set before `main.js` loads:

```html
<script>
  window.VJ_AI_ENDPOINT = 'https://your-api.example.com/chat';
  window.VJ_AI_MODEL = 'gpt-4o'; // optional
</script>
```

Expected POST body: `{ message, history, model? }`  
Expected JSON: `{ reply }` or OpenAI-style `choices[0].message.content`.

## Deploy / GitHub Pages

1. Repo → **Settings → Pages**
2. Source: **Deploy from a branch** → `main` / `/ (root)`
3. Point `vjct.co.uk` DNS (CNAME or A records) to GitHub Pages
4. Add custom domain in Pages settings and enable HTTPS

Live preview after Pages is on: `https://vknellore.github.io/vjct.co.uk/`

## Connect as a connector (Grok / ChatGPT / Claude)

### ChatGPT (Custom GPT + Actions)
1. Create a Custom GPT
2. Actions → Import OpenAPI schema pointing at your public API (or a thin proxy that wraps this site’s form/AI)
3. Example operation: POST `/notify` or your AI endpoint
4. Authenticate if needed (API key header)

### Claude (Projects / MCP)
1. Claude Project → add project knowledge (export key pages as PDF/MD)
2. Or expose an MCP server that wraps the Zapier hook + AI endpoint
3. Tools: `submit_consultation`, `ask_vj_ai`

### Grok (xAI connectors / tools)
1. Define tools in your Grok app or automation:
   - `submit_consultation` → POST Zapier webhook
   - `ask_site_ai` → POST your AI endpoint
2. Share the OpenAPI or tool schema with the connector config

Minimal OpenAPI sketch for Actions:

```yaml
openapi: 3.0.0
info: { title: VJ CloudTech, version: 1.0.0 }
paths:
  /hooks/catch/26526447/ucfeqg8/:
    post:
      operationId: notify
      summary: Send contact or chat notification
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                eventType: { type: string }
                name: { type: string }
                email: { type: string }
                message: { type: string }
      responses:
        '200': { description: OK }
```

## Local files

All polished HTML/CSS/JS were built in this delivery. Push remaining page files (`about.html`, `services.html`, `industries.html`, `ai-chat.html`, `contact.html`, `shared.css`, `main.js`) from your machine if any are missing from the repo, or ask Grok to continue uploading them.

© 2026 VJ CloudTech
