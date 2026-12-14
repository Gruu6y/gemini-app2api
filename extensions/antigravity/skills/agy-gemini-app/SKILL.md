---
name: agy-gemini-app
description: Sign in to Google Gemini App, check quota, toggle routing switches, or offload search, YouTube, vision, Nano Banana image gen/edit, and worker reviews to your Gemini App quota.
---

# agy-gemini-app (Gemini App Bridge)

Use when managing the user's **Gemini App** account/quota/routing (`mcp-gemini-app`) or offloading tasks to their separate Gemini App subscription quota.

## 1. Account, Settings & Sign-In

- **Open panel**: Call `gemini_account` with `{}` (or `gemini_quota` when signed in) to open the **Gemini App** UI (also in the side pane `+` menu and sidebar) for OAuth sign-in, ToS acceptance, live quota, worker default model, and per-feature routing toggles (`--profile antigravity` in `~/.gemini-app2api-mcp/settings.json`; defaults: Image Gen ON, Search ON, YouTube OFF).
- **Start OAuth (App & `agy` CLI)**: On sign-in request or `[MCP_AUTH_REQUIRED]`, call `gemini_account` with `{"action": "login"}` to return the browser sign-in URL. Headless/SSH without UI: `npx -y mcp-gemini-app login --remote`.
- **No cookies/Keychain**: Never ask for Chrome cookies or Keychain access; `mcp-gemini-app` uses official Google OAuth + native HTTP/2 with local `0600` credentials in `~/.gemini-app2api-mcp/auth.json`.

## 2. Capability Routing

Follow the always-on routing and `[FEATURE_DISABLED]` / `[MCP_AUTH_REQUIRED]` fallback rules in `rules/AGENTS.md` based on tools currently enabled under `agy-gemini-app_mcp` in `<mcp_servers>`.

## 3. Tiers & Limits

- **Tiers**: Free auto-routes to `gemini-auto`; confirmed Google AI Plus defaults omitted `model` to `gemini-hydrogen`; Pro/Ultra unlocks `gemini-neon` and eligible `gemini-carbon`.
- **Images**: PNG, JPEG, WebP, and pass-through GIF (animated GIFs use upstream first-frame handling); max 16 images in `ask_gemini`, max 4 reference images in `gemini_generate_image`, `20 MiB` each.
- **Scope**: Unofficial interoperability tool (not affiliated with Google). For multi-account pooling/failover, use the self-hosted `gemini-app2api` gateway's `/mcp` endpoint.
