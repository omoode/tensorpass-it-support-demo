# IT Support & Triage Portal — TensorPass AI Connect Demo

A lightweight, zero-backend IT Helpdesk demo built with [`@tensorpass/aiconnect-elements`](https://github.com/tensorpass/aiconnect).

## What this demonstrates
- **Zero-Backend Web Component Integration:** Uses `<aiconnect-chat variant="inline">` loaded via jsDelivr with no build step required.
- **Custom `--aic-*` Design Tokens:** Styled to match an enterprise helpdesk interface using `--aic-ink`, `--aic-surface`, `--aic-border`, and `--aic-accent`.
- **Support-Focused UX:** Includes pre-built troubleshooting `suggestions`, custom `title`/`intro`/`footer` copy, and a structured Tier 1 triage `system` prompt.
- **Zero Server Token Cost:** Every troubleshooting session runs directly on the visitor's own AI account via **AI Wallet** (or OpenRouter web sign-in).

## How to test it
1. Install the **AI Wallet** extension for [Chrome/Edge/Brave](https://chromewebstore.google.com/detail/ai-wallet/gkmgamdkmlidbjfmheeghkcjdofdafge) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/ai-wallet/) and connect an AI account.
2. Open the live GitHub Pages demo link (https://omoode.github.io/tensorpass-it-support-demo/).
3. Click **Connect** inside the chat widget and select one of the sample IT support prompts.
