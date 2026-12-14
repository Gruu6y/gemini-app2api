# Gemini App Routing

Use enabled `agy-gemini-app_mcp` tools (`<mcp_servers>`, **Gemini App** panel) unless built-in tools are requested; if absent or `[FEATURE_DISABLED]`, skip and fall back:

1. `gemini_generate_image`: generate/edit images instead of `image-generator`.
2. `gemini_search`: web search instead of `search_web`.
3. `gemini_youtube`: watch/summarize/analyze public YouTube URLs (else normal behavior).
4. `gemini-app-worker` / `ask_gemini`: always available for heavy reviews, audits, or long-context analysis on Gemini App quota; uses panel default (omit `model` unless specified).
5. Explicit requests / auth: if Gemini App is explicitly requested and a tool is disabled or returns `[MCP_AUTH_REQUIRED]`, never silently fall back to built-in quota; tell the user to sign in or enable it in the **Gemini App** panel.
