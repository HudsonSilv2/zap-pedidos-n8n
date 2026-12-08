# ZAP_PEDIDOS — n8n WhatsApp Order Bot

Agente de atendimento de pedidos via WhatsApp usando n8n (self-hosted), Evolution API e Claude (Anthropic).

## Fluxo

```
Evolution API → Webhook → Filtrar fromMe → Agente IA (OpenAI) → Enviar WhatsApp (Evolution API)
```

1. **Webhook** — recebe mensagens do Evolution API
2. **Filtrar fromMe** — ignora mensagens enviadas pelo próprio bot (evita loop)
3. **Agente IA** — GPT-4o-mini com system prompt de atendente de delivery
4. **Enviar WhatsApp** — POST para Evolution API com a resposta gerada

## Pré-requisitos

- Docker + Docker Compose
- Chave de API da Anthropic (console.anthropic.com)
- Instância do Evolution API rodando (local ou cloud)

## Setup

```bash
# 1. Clone o repositório
git clone <repo-url>
cd zap-pedidos-n8n

# 2. Configure as variáveis de ambiente
cp .env.example .env
# Edite .env com suas chaves

# 3. Suba o n8n
docker compose up -d

# 4. Acesse o n8n
# http://localhost:5678
# Usuário/senha: conforme .env (padrão: admin / admin123)
```

## Importar o workflow

1. Abra o n8n em `http://localhost:5678`
2. Menu → **Workflows** → **Import from File**
3. Selecione `workflows/zap_pedidos.json`
4. Não há credencial a configurar no n8n — a chave é lida do `ANTHROPIC_API_KEY` via `$env`
5. Ative o workflow (toggle no canto superior direito)

## Configurar o Evolution API

Aponte o webhook da sua instância para a URL do n8n:

```
http://<seu-host>:5678/webhook/zap-pedidos
```

Exemplo com curl:
```bash
curl -X POST "$EVOLUTION_API_URL/webhook/set/$EVOLUTION_INSTANCE" \
  -H "apikey: $EVOLUTION_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "http://localhost:5678/webhook/zap-pedidos",
    "webhook_by_events": false,
    "webhook_base64": false,
    "events": ["MESSAGES_UPSERT"]
  }'
```

## Variáveis de ambiente

| Variável | Descrição |
|---|---|
| `N8N_USER` | Usuário admin do n8n |
| `N8N_PASSWORD` | Senha admin do n8n |
| `ANTHROPIC_API_KEY` | Chave da Anthropic (Claude) |
| `EVOLUTION_API_URL` | URL base do Evolution API |
| `EVOLUTION_API_KEY` | Chave de autenticação do Evolution API |
| `EVOLUTION_INSTANCE` | Nome da instância WhatsApp |

## Cardápio configurado

| Item | Preço |
|---|---|
| X-Burguer | R$ 25,00 |
| X-Bacon | R$ 32,00 |
| Frango Grelhado | R$ 28,00 |
| Batata Frita (P) | R$ 10,00 |
| Batata Frita (G) | R$ 15,00 |
| Refrigerante | R$ 7,00 |
| Suco Natural | R$ 9,00 |

Tempo de entrega: **30–45 minutos**

Para alterar o cardápio, edite o system prompt no nó **Agente IA** dentro do workflow.
