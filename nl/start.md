# Agent Router gebruiken met Claude Code

## Claude Code installeren

::: code-group

```bash [pnpm]
pnpm install -g @anthropic-ai/claude-code
```

```bash [npm]
npm install -g @anthropic-ai/claude-code
```

```bash [yarn]
yarn global add @anthropic-ai/claude-code
```

:::

## Omgevingsvariabelen configureren

Voer de volgende commando's in uw terminal in om omgevingsvariabelen in te stellen voor het gebruik van AgentRouter's Anthropic API:

::: code-group

```bash [Linux/macOS]
# Stel AgentRouter's API basis-URL in
export ANTHROPIC_BASE_URL=https://agentrouter.org/

# Stel uw AgentRouter API-sleutel in, beschikbaar op https://agentrouter.org/console/token
export ANTHROPIC_AUTH_TOKEN=sk-xxx
export ANTHROPIC_API_KEY=sk-xxx
```

```powershell [Windows PowerShell]
# Stel AgentRouter's API basis-URL in
$env:ANTHROPIC_BASE_URL="https://agentrouter.org/"

# Stel uw AgentRouter API-sleutel in, beschikbaar op https://agentrouter.org/console/token
$env:ANTHROPIC_AUTH_TOKEN="sk-xxx"
$env:ANTHROPIC_API_KEY="sk-xxx"
```

:::

> [!IMPORTANT]
> Zorg ervoor dat u sk-xxx vervangt door het Token dat door AgentRouter wordt verstrekt. U kunt uw API-sleutel ophalen via de [AgentRouter Console](https://agentrouter.org/console/token).


## Direct starten

Nadat u de omgevingsvariabelen heeft geconfigureerd, gebruikt u uw terminal om de projectmap te openen waarmee u wilt werken, en voer vervolgens het volgende commando uit om Claude Code te starten:

```bash
# Navigeer naar projectmap
cd my-project

# Start Claude Code direct
claude
```

::: tip
U kunt de configuratie van omgevingsvariabelen toevoegen aan uw shell-configuratiebestand om handmatige installatie elke keer te voorkomen:

::: code-group

```bash [Linux/macOS]
# Voeg toe aan ~/.bashrc of ~/.zshrc bestand
export ANTHROPIC_BASE_URL=https://agentrouter.org/
export ANTHROPIC_AUTH_TOKEN=sk-xxx
export ANTHROPIC_API_KEY=sk-xxx
```

```powershell [Windows PowerShell]
# Voeg toe aan PowerShell profiel ($PROFILE)
$env:ANTHROPIC_BASE_URL="https://agentrouter.org/"
$env:ANTHROPIC_AUTH_TOKEN="sk-xxx"
$env:ANTHROPIC_API_KEY="sk-xxx"
```

:::
