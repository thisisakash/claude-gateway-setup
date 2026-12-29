# claude-gateway-setup

Config files I use to point Claude Code, Codex CLI and OpenCode at my LiteLLM gateway on the VPS
(Claude, GPT and a couple of local models behind one key).

## Claude Code

```
cp settings.json ~/.claude/settings.json
claude
```

or with the env file:

```
set -a; . ./.env; set +a
claude --model claude-sonnet-5-6
```

## Codex CLI

```
cp config.toml ~/.codex/config.toml
```

(`OPENAI_API_KEY` is in `.env`.)

## OpenCode

```
cp opencode.json ~/.config/opencode/opencode.json
opencode
```

## Direct API

```
curl http://212.227.28.252:4000/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"
```
