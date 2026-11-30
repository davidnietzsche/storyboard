# Storyboard API (for your AI terminal)

Let Claude Code / Codex read and write your board's cards.

- Base: `https://<your-board-host>/api/ws/<workspace>`
- Token: `ADMIN_TOKEN` in `.storyboard-secrets.json` (every workspace), or `WS_TOKENS.<workspace>` (that one workspace only — made for `verticals` with `"api": true`).
- Send it as `Authorization: Bearer <token>`. Never commit or paste the token anywhere public. Delete a token field and redeploy to cut that person off.

| Endpoint | Does |
|---|---|
| `GET /api/ws/<ws>` | endpoint list + card format guide |
| `GET /scripts?status=&q=` | every card with stage, date, open notes, source (file / api / edited-online) |
| `GET /scripts/<name>` (`?format=md`) | one card with its Markdown |
| `POST /scripts` | new card: raw Markdown body, or JSON `{md, name?, date?, status?}` (default stage `ready`) |
| `PUT /scripts/<name>` | replace the Markdown; on a file card it stores an online copy that wins until DELETE |
| `PATCH /scripts/<name>` | `{status, date, notes, resolve}` — the same as dragging / noting on the board |
| `DELETE /scripts/<name>` | delete an API card / drop an online copy (file cards: PATCH `status: "binned"`) |
| `GET /notes` | open notes on that board |

Stages: `ready` (新稿·待审) `reviewed` (已审·待拍) `filmed` (已拍) `edited` (已剪) `posted` (已发) `binned` (丢掉). The old `idea` / `writing` still work and land in `ready`.

```bash
TOK=$(python3 -c "import json;print(json.load(open('.storyboard-secrets.json'))['ADMIN_TOKEN'])")
curl -s -H "Authorization: Bearer $TOK" https://<your-board-host>/api/ws/my-studio/scripts
```
