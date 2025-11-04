# Agent Router gebruiken met Codex

## Codex installeren

::: code-group

```bash [pnpm]
pnpm install -g @openai/codex
```

```bash [npm]
npm install -g @openai/codex
```

```bash [yarn]
yarn global add @openai/codex
```

:::

## Omgevingsvariabelen configureren

1. Bezoek https://agentrouter.org/console/token om uw API-sleutel te verkrijgen
2. Stel de systeemomgevingsvariabele in met de naam `AGENT_ROUTER_TOKEN` en de waarde die u zojuist heeft verkregen ([Tutorial voor omgevingsvariabelen](https://www.java.com/en/download/help/path.html))
3. Maak het bestand `~/.codex/config.toml` aan en voeg de volgende configuratie toe:

```toml
model = "gpt-5"
model_provider = "openai-chat-completions"
preferred_auth_method = "apikey"


[model_providers.openai-chat-completions]
name = "OpenAI using Chat Completions"
base_url = "https://agentrouter.org/v1"
env_key = "AGENT_ROUTER_TOKEN"
wire_api = "chat"
query_params = {}
stream_idle_timeout_ms = 300000

```

4. Maak het bestand `~/.codex/auth.json` aan en voeg de volgende code toe:

```json
{
 "OPENAI_API_KEY":"Vervang dit door uw API KEY"
}
```

## Direct starten

Nadat u de omgevingsvariabelen heeft geconfigureerd, gebruikt u uw terminal om de projectmap te openen waarmee u wilt werken, en voer vervolgens het volgende commando uit om Codex te starten:

```bash
# Navigeer naar projectmap
cd my-project

# Start OpenAI Codex direct
codex
```


## Codex gebruiken in VSCode


1. Volg de bovenstaande instructies om Codex te installeren en omgevingsvariabelen en configuratiebestanden te configureren.

2. Open VSCode en installeer de [Codex extensie](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt).

3. Ga naar instellingen en klik op het pictogram in de rechterbovenhoek om over te schakelen naar JSON-configuratiemodus

![](../img/codex-config.png)

4. Voeg de volgende configuratie-items toe:


```json
"chatgpt.apiBase": "https://agentrouter.org/v1",
"chatgpt.config": {
    "pepreferred_auth_method": "api_key",
    "model_provider": "openai-chat-completions"
}
```

![](../img/codex-config2.png)


5. Klik op het Codex-pictogram om te beginnen met gebruiken...

