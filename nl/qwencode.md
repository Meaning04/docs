# Agent Router gebruiken met Qwen Code


## Qwen Code installeren

::: code-group

```bash [pnpm]
pnpm install -g @qwen-code/qwen-code
```

```bash [npm]
npm install -g @qwen-code/qwen-code
```

```bash [yarn]
yarn global add @qwen-code/qwen-code
```

:::

## Omgevingsvariabelen configureren

Voer de volgende commando's in uw terminal in om omgevingsvariabelen in te stellen ([Tutorial voor omgevingsvariabelen](https://www.java.com/en/download/help/path.html)) voor het gebruik van AgentRouter's OpenAI API:

::: code-group

```bash [Linux/macOS]
# Stel uw AgentRouter API-sleutel in, beschikbaar op https://agentrouter.org/console/token
export OPENAI_API_KEY="sk-xxx"
# Stel AgentRouter's API basis-URL in
export OPENAI_BASE_URL="https://agentrouter.org/v1"  # Optioneel
export OPENAI_MODEL="gpt-5" # Optioneel, modelnaam
```

```powershell [Windows PowerShell]
# Stel uw AgentRouter API-sleutel in, beschikbaar op https://agentrouter.org/console/token
$env:OPENAI_API_KEY="sk-xxx"
# Stel AgentRouter's API basis-URL in
$env:OPENAI_BASE_URL="https://agentrouter.org/v1"  # Optioneel
$env:OPENAI_MODEL="gpt-5" # Optioneel, modelnaam
```

:::

> [!IMPORTANT]
> Zorg ervoor dat u sk-xxx vervangt door het Token dat door AgentRouter wordt verstrekt. U kunt uw API-sleutel ophalen via de [AgentRouter Console](https://agentrouter.org/console/token).


## Direct starten

Nadat u de omgevingsvariabelen heeft geconfigureerd, gebruikt u uw terminal om de projectmap te openen waarmee u wilt werken, en voer vervolgens het volgende commando uit om Qwen Code te starten:

```bash
# Navigeer naar projectmap
cd my-project

# Start Qwen Code direct
qwen
```

::: tip
U kunt de configuratie van omgevingsvariabelen toevoegen aan uw shell-configuratiebestand om handmatige installatie elke keer te voorkomen:

::: code-group

```bash [Linux/macOS]
# Voeg toe aan ~/.bashrc of ~/.zshrc bestand
# Stel uw AgentRouter API-sleutel in, beschikbaar op https://agentrouter.org/console/token
export OPENAI_API_KEY="sk-xxx"
# Stel AgentRouter's API basis-URL in
export OPENAI_BASE_URL="https://agentrouter.org/v1"  # Optioneel
export OPENAI_MODEL="gpt-5" # Optioneel, modelnaam
```

```powershell [Windows PowerShell]
# Voeg toe aan PowerShell profiel ($PROFILE)
# Stel uw AgentRouter API-sleutel in, beschikbaar op https://agentrouter.org/console/token
$env:OPENAI_API_KEY="sk-xxx"
# Stel AgentRouter's API basis-URL in
$env:OPENAI_BASE_URL="https://agentrouter.org/v1"  # Optioneel
$env:OPENAI_MODEL="gpt-5" # Optioneel, modelnaam
```

:::
