# X News Poster — @cypherfyve (n8n)

An n8n workflow that:
1. Runs on a schedule (every 4h — change it freely)
2. Fetches the latest AI / tech news from Hacker News (RSS)
3. Normalizes + dedupes the items
4. Uses an LLM (OpenAI / Anthropic / Ollama) to write the tweet
5. (HN-only variant) Uses an LLM (OpenAI / Anthropic / Ollama) to write the tweet — no Serper/Google News dependency
6. Posts it to **@cypherfyve** via the official X API v2
7. Retries on failure + logs the result

## Folder structure

```
n8n/
├── api_keys.env        ← all your API keys (NOT in Git)
├── x-news-poster.json  ← importable n8n workflow
└── README.md
```

## Setup

### 1. Import the workflow
n8n → **Workflows → Import from file** → select `x-news-poster.json`.

### 2. Fill in `api_keys.env`
Copy your real keys from the X Developer Console (`developer.x.com` → your app → Keys & Tokens) into `api_keys.env`.

At minimum you need:
- `X_BEARER_TOKEN` (app-only — reads & basic writes)
- `X_ACCESS_TOKEN` + `X_ACCESS_TOKEN_SECRET` (OAuth 1.0a — **required to actually post** as @cypherfyve)
- One AI provider key (default: `OPENAI_API_KEY`)

> ⚠️ **Important:** n8n cannot read your `.env` file by default — you have 3 options:
> 1. Copy the values straight into n8n **Credentials** (recommended, safest), or
> 2. Host n8n with `--env-file api_keys.env`, or
> 3. Use n8n variables / the **Edit Fields** node.

### 3. Create credentials in n8n
| Credential type | Node it powers | How to get values |
|---|---|---|
| `X (Twitter) OAuth 1.0a` | **Post to X** | api_key + api_secret + access_token + access_token_secret |
| `Header Auth` (name: `Authorization`, value: `Bearer <OPENAI_API_KEY>`) | **AI Write Tweet** | OpenAI platform |
| *(or)* `HTTP Basic` / `Header Auth` | for Anthropic / Ollama | respective provider |

Attach them to the corresponding nodes (open node → Credentials → select).

### 4. Choose: which workflow variant to use
- **Full variant:** `n8n/x-news-poster.json` — uses Hacker News + Google News (Serper). Requires a Serper API key in addition to X OAuth 1.0a + an LLM key.
- **HN-only variant:** `n8n/x-news-poster-hn-only.json` — Hacker News only, no Serper dependency. Requires only X OAuth 1.0a + an LLM key. This is the simpler, lower-secret, lower-failure-point option.

Both variants are already fully automatic — there is no Manual Approval gate in either file. The workflow runs from the Schedule Trigger all the way to Post to X without pausing for approval.

### 5. Test then activate
Click **Execute Workflow** once manually → check output → toggle **Active** in the top-right.

## Changing the news source
The Hacker News fetches hit the Hacker News Algolia API (`https://hn.algolia.com/api/v1/search`). To change the query, edit the `url` parameter on any of the `Fetch HN ...` nodes.

For the full (Serper) variant, the Google News nodes hit `https://google.serper.dev/search`. For the HN-only variant those nodes are removed.
- `https://techcrunch.com/category/artificial-intelligence/feed/`
- `https://blogs.nvidia.com/feed/`
- `https://hnrss.org/newest?q=LLM&count=15`

The `Normalize News` Code node expects standard RSS JSON (`item`/`items` with `title`, `link`, `pubDate`). Most feeds match out of the box.

## Compliance notes
- Automates original content only — no bulk follows, likes, or unsolicited replies.
- The AI prompt is tuned to ≤280 chars and to credit the source with a link.
- X API is pay-per-use; each published post costs ~$0.015 (text-only).

## Troubleshooting
| Symptom | Fix |
|---|---|
| Workflow never fires | Confirm the workflow is **Active** in n8n after import and the trigger scheduler is running. The `Schedule Trigger` is set to every 4 hours. |
| 401 on Post to X | Use an **X (Twitter) OAuth 1.0a** credential (api_key + api_secret + access_token + access_token_secret) on the `Post to X` node. App-only Bearer tokens cannot post as a user. |
| 402/429 on Post to X | X prepaid credits exhausted or rate-limited — fund the account or wait for the rate limit to reset. |
| 401/403 on AI Write Tweet | The `OpenAI Header Auth` (or your chosen LLM credential) is missing/wrong. Attach a valid OpenAI key (or Anthropic/Ollama credential) to the `AI Write Tweet` node. |
| Fetch Google AI News / Fetch Context fail | These are Serper nodes. Either supply a valid `SERPER_API_KEY` and attach a Serper Header Auth credential, or switch to the HN-only variant which removes those nodes entirely. |
| Tweets that are duplicates | The workflow does not currently persist a seen-set between runs. To reduce duplicates, wire a `Seen Links` placeholder to Redis or n8n static data, or rely on the within-run dedup in `Merge & Rank News`. |
| LLM returns unsupported JSON | Check `specifyBody: json` and the model name in `AI Write Tweet`. |
| Want fewer secrets / fewer failure points | Use `n8n/x-news-poster-hn-only.json` instead — it removes the Serper dependency entirely.
