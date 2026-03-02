# 🚀 Guia Completo de n8n para Desenvolvedores
### Do Fundamento ao Avançado — Stack: Java · Spring · Angular · PostgreSQL

> **Para quem é este guia?** Desenvolvedor júnior com base em Java/Spring e PostgreSQL que precisa dominar n8n rapidamente para uso em produção.

---

## 📋 Índice

1. [Fundamentos](#1-fundamentos)
   - 1.1 O que é o n8n?
   - 1.2 Conceitos-chave
   - 1.3 Arquitetura interna
   - 1.4 Casos de uso reais
   - 1.5 Comparação com Zapier e Make
2. [Setup e Configuração](#2-setup-e-configuração)
   - 2.1 Instalação via Docker
   - 2.2 Configuração de variáveis de ambiente
   - 2.3 Primeiro acesso à interface
3. [Primeiro Fluxo de Trabalho](#3-primeiro-fluxo-de-trabalho)
   - 3.1 Anatomia de um workflow
   - 3.2 Hands-on: Hello World Workflow
   - 3.3 Executando e debugando
4. [Integração com PostgreSQL](#4-integração-com-postgresql)
   - 4.1 Configurando credenciais
   - 4.2 CRUD básico com nodes Postgres
   - 4.3 Cenário real: sincronização de dados
5. [Integração com APIs REST](#5-integração-com-apis-rest)
   - 5.1 Node HTTP Request
   - 5.2 Autenticação (Bearer, Basic, OAuth2)
   - 5.3 Cenário real: webhook + API externa + banco
6. [Tópicos Avançados](#6-tópicos-avançados)
   - 6.1 Tratamento de erros
   - 6.2 Expressões e transformação de dados
   - 6.3 Sub-workflows
   - 6.4 Boas práticas de performance
7. [Referência Rápida](#7-referência-rápida)

---

## 1. Fundamentos

### 📌 Resumo Executivo
> n8n é uma plataforma de automação de fluxos de trabalho (workflow automation) self-hosted e open-source. Ele conecta sistemas, APIs e bancos de dados usando uma interface visual de nós (nodes) encadeados. Para o desenvolvedor, é como montar um pipeline de dados sem escrever uma aplicação inteira — mas com poder de código quando necessário.

---

### 1.1 O que é o n8n?

n8n (pronuncia-se "n-eight-n" ou "nodemation") é uma ferramenta de automação que permite conectar aplicações e serviços por meio de fluxos visuais. Diferente de Zapier e Make (antigo Integromat), o n8n é **open-source**, pode ser **self-hosted** e permite escrever **JavaScript/TypeScript** diretamente nos nodes.

**Por que isso importa para você?**
- Você já conhece JavaScript — poderá usar expressões e código nativo
- Pode rodar em seu próprio servidor (sem dependência de SaaS)
- Integra-se perfeitamente com PostgreSQL e APIs Spring Boot

---

### 1.2 Conceitos-Chave

```
┌─────────────────────────────────────────────────────────────────┐
│                        WORKFLOW (Fluxo)                         │
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │ TRIGGER  │───▶│  NODE 1  │───▶│  NODE 2  │───▶│  NODE N  │  │
│  │(Gatilho) │    │(Ação/Op) │    │(Ação/Op) │    │(Resultado)│  │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘  │
│       │                                                         │
│  Inicia o fluxo      Cada node processa e passa dados ao próximo│
└─────────────────────────────────────────────────────────────────┘
```

| Conceito | Definição | Analogia para Dev Java |
|---|---|---|
| **Workflow** | Conjunto de nodes conectados que executam uma tarefa | Uma classe de serviço com múltiplos métodos encadeados |
| **Node** | Unidade de trabalho — lê, processa ou envia dados | Um método de serviço (@Service) |
| **Trigger** | Node inicial que dispara o workflow | Um @Scheduled ou @RestController endpoint |
| **Connection** | Ligação entre nodes que transporta dados | Retorno de método passado ao próximo |
| **Item** | Unidade de dado que percorre o fluxo | Um objeto/DTO |
| **Credential** | Configuração segura de autenticação | application.properties / secrets |
| **Expression** | Código JS inline para transformar dados | Expressões lambda / stream().map() |
| **Execution** | Uma rodada completa de execução do workflow | Uma thread de processamento |

---

### 1.3 Arquitetura Interna

```
┌────────────────────────────────────────────────────────────────────┐
│                          n8n Core                                  │
│                                                                    │
│  ┌──────────────┐    ┌─────────────────┐    ┌──────────────────┐  │
│  │   Interface  │    │  Execution       │    │  Credentials     │  │
│  │   Web (Vue)  │    │  Engine          │    │  Manager         │  │
│  │   :5678      │    │  (Node.js)       │    │  (Encrypted)     │  │
│  └──────┬───────┘    └────────┬────────┘    └──────────────────┘  │
│         │                    │                                     │
│  ┌──────▼───────────────────▼──────────────────────────────────┐  │
│  │                    SQLite / PostgreSQL                       │  │
│  │          (Armazena workflows, execuções, credenciais)        │  │
│  └──────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
          │
          ▼ Conecta-se a sistemas externos
┌─────────────────────────────────────────────────┐
│  PostgreSQL · Spring API · Slack · Email · etc   │
└─────────────────────────────────────────────────┘
```

**Componentes principais:**
- **Interface Web**: UI visual rodando em `:5678` para construir e monitorar workflows
- **Execution Engine**: Motor Node.js que executa os workflows
- **Credentials Manager**: Armazena credenciais criptografadas
- **Banco interno**: Por padrão SQLite; em produção, troque por PostgreSQL

---

### 1.4 Casos de Uso Reais

Exemplos conectados à sua stack:

```
CENÁRIO 1: Notificação de novos registros
  PostgreSQL (novo registro) ──▶ Filtro de dados ──▶ Email / Slack

CENÁRIO 2: Sincronização de sistemas
  Webhook (Spring Boot envia) ──▶ Transformação ──▶ API externa

CENÁRIO 3: ETL automatizado
  API REST (busca dados) ──▶ Processar/limpar ──▶ PostgreSQL (salva)

CENÁRIO 4: Relatório agendado
  Cron (toda segunda) ──▶ Query PostgreSQL ──▶ Gerar CSV ──▶ Email
```

---

### 1.5 Comparação: n8n vs Zapier vs Make

| Critério | n8n | Zapier | Make (Integromat) |
|---|---|---|---|
| **Código aberto** | ✅ Sim | ❌ Não | ❌ Não |
| **Self-hosted** | ✅ Sim | ❌ Não | ❌ Não |
| **Código customizado** | ✅ JS/TS nativo | ⚠️ Limitado | ⚠️ Limitado |
| **Preço** | Gratuito (self-hosted) | Pago após limite | Pago após limite |
| **Curva de aprendizado** | Média | Baixa | Média |
| **Integrações prontas** | ~400+ | ~6000+ | ~1500+ |
| **Debug/logs** | ✅ Detalhado | ⚠️ Básico | ✅ Bom |
| **Webhooks** | ✅ Nativo | ✅ Sim | ✅ Sim |
| **Adequado para devs** | ✅ Ótimo | ⚠️ Limitado | ✅ Bom |

> **Conclusão:** Para o seu cenário (self-hosted, PostgreSQL, Spring, controle total), n8n é a escolha certa.

---

## 2. Setup e Configuração

### 📌 Resumo Executivo
> A forma mais rápida de subir o n8n é via Docker. Em menos de 5 minutos você terá o ambiente funcional. Para produção, configure PostgreSQL como banco interno do n8n e defina variáveis de ambiente adequadas.

---

### 2.1 Instalação via Docker

**Opção A — Desenvolvimento rápido (SQLite):**

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

**Opção B — Produção com Docker Compose (PostgreSQL):**

Crie um arquivo `docker-compose.yml`:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    container_name: n8n-postgres
    restart: always
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: n8n-pass
      POSTGRES_DB: n8n
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n"]
      interval: 5s
      timeout: 5s
      retries: 5

  n8n:
    image: docker.n8n.io/n8nio/n8n
    container_name: n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      # Banco interno do n8n
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=n8n-pass
      # Segurança
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=admin
      # Configurações gerais
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=http://localhost:5678/
      # Timezone
      - GENERIC_TIMEZONE=Europe/Luxembourg
      - TZ=Europe/Luxembourg
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres_data:
  n8n_data:
```

```bash
# Subir os serviços
docker-compose up -d

# Ver logs
docker-compose logs -f n8n

# Parar
docker-compose down
```

---

### 2.2 Variáveis de Ambiente Importantes

```bash
# ─── BANCO DE DADOS INTERNO ─────────────────────────────
DB_TYPE=postgresdb                    # sqlite | postgresdb | mysqldb
DB_POSTGRESDB_HOST=postgres
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=senha

# ─── SEGURANÇA ──────────────────────────────────────────
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=senha
N8N_ENCRYPTION_KEY=chave_32_chars_aleatoria   # IMPORTANTE em produção

# ─── EXECUÇÕES ──────────────────────────────────────────
EXECUTIONS_DATA_SAVE_ON_SUCCESS=all          # all | none
EXECUTIONS_DATA_SAVE_ON_ERROR=all
EXECUTIONS_DATA_MAX_AGE=720                  # horas para manter histórico

# ─── TIMEZONE ───────────────────────────────────────────
GENERIC_TIMEZONE=America/Sao_Paulo
TZ=America/Sao_Paulo
```

---

### 2.3 Primeiro Acesso à Interface

1. Acesse `http://localhost:5678`
2. Crie sua conta de proprietário (primeira vez)
3. Explore os painéis principais:

```
┌─────────────────────────────────────────────────────┐
│  n8n Interface                                      │
│                                                     │
│  [Workflows] [Credentials] [Executions] [Settings] │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │              Canvas (Editor)                 │   │
│  │                                              │   │
│  │   [+] Adicionar Node                         │   │
│  │                                              │   │
│  │   ○ Node ──────────────────▶ ○ Node         │   │
│  │                                              │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  [▶ Execute Workflow]  [Save]  [Activate]           │
└─────────────────────────────────────────────────────┘
```

---

## 3. Primeiro Fluxo de Trabalho

### 📌 Resumo Executivo
> Um workflow é composto por um Trigger + uma cadeia de nodes. Dados fluem como arrays de "items" entre nodes. Você pode inspecionar cada saída clicando no node após execução.

---

### 3.1 Anatomia de um Workflow

Cada node recebe e retorna um array de **items**. Pense assim:

```javascript
// Estrutura de um item no n8n
{
  "json": {              // Dados principais (sempre aqui)
    "id": 1,
    "nome": "João",
    "email": "joao@email.com"
  },
  "binary": {}           // Arquivos binários (quando aplicável)
}
```

**Fluxo de dados entre nodes:**

```
Node A retorna:                  Node B recebe:
[                                [
  { json: { id: 1 } },   ──▶      { json: { id: 1 } },
  { json: { id: 2 } },             { json: { id: 2 } },
]                                ]
```

> ⚠️ **Importante:** Por padrão, se o node A retorna 3 items, o Node B executa 3 vezes (uma para cada item). Isso é chamado de **item-level processing**.

---

### 3.2 Hands-on: Hello World Workflow

**Objetivo:** Criar um workflow que responde a um webhook com dados transformados.

**Passo 1 — Adicionar Trigger (Webhook):**
- Clique em `+` no canvas
- Busque por **Webhook**
- Configure:
  - HTTP Method: `GET`
  - Path: `hello-world`
- Copie a URL de teste gerada

**Passo 2 — Adicionar Node de Transformação (Set):**
- Conecte um node **Set** ao Webhook
- Configure campos:
  ```
  Nome do campo: mensagem
  Valor: Hello World! Hora atual: {{ $now.toISO() }}
  
  Nome do campo: recebido_de
  Valor: {{ $json.headers["user-agent"] }}
  ```

**Passo 3 — Adicionar Resposta (Respond to Webhook):**
- Conecte um node **Respond to Webhook**
- Configure:
  - Respond With: `All Incoming Items`

**Resultado esperado** ao chamar `GET http://localhost:5678/webhook-test/hello-world`:

```json
[
  {
    "mensagem": "Hello World! Hora atual: 2024-01-15T10:30:00.000Z",
    "recebido_de": "curl/7.81.0"
  }
]
```

---

### 3.3 Executando e Debugando

```
┌──────────────────────────────────────────────────────────────┐
│  MODO TESTE vs MODO PRODUÇÃO                                  │
│                                                              │
│  Teste:      /webhook-test/seu-path  ← Use durante dev      │
│  Produção:   /webhook/seu-path       ← Ativo após Activate  │
│                                                              │
│  Para ativar: toggle "Inactive" → "Active" no topo          │
└──────────────────────────────────────────────────────────────┘
```

**Como debugar:**
1. Execute o workflow no modo teste
2. Clique em qualquer node após execução
3. Veja o painel lateral com Input/Output de cada item
4. Use o painel **Executions** para ver histórico

**Dica:** O botão `Pinned Data` permite fixar dados de teste para não precisar reacionar triggers externos toda vez.

---

## 4. Integração com PostgreSQL

### 📌 Resumo Executivo
> O node Postgres do n8n permite SELECT, INSERT, UPDATE, DELETE e execução de queries SQL arbitrárias. Configure uma credencial uma vez e reutilize em todos os workflows.

---

### 4.1 Configurando Credenciais PostgreSQL

1. Vá em **Credentials** → **Add Credential**
2. Busque **Postgres**
3. Preencha:

```
Host:        seu-host-postgres        (ex: localhost ou postgres)
Port:        5432
Database:    nome_do_banco
User:        usuario
Password:    senha
SSL:         Disable (dev) / Allow (prod)
```

4. Clique em **Test Connection** → **Save**

---

### 4.2 CRUD Básico com Node Postgres

**SELECT — Buscar registros:**

```
Node: Postgres
Operação: Execute Query
Query:
  SELECT id, nome, email, created_at
  FROM usuarios
  WHERE ativo = true
  ORDER BY created_at DESC
  LIMIT 100
```

**SELECT com parâmetros dinâmicos (seguro contra SQL injection):**

```
Node: Postgres
Operação: Execute Query
Query:
  SELECT * FROM pedidos
  WHERE cliente_id = $1
  AND status = $2
  AND created_at >= $3

Query Parameters:
  {{ $json.cliente_id }}
  {{ $json.status }}
  {{ $json.data_inicio }}
```

> ✅ **Sempre use parâmetros posicionais ($1, $2...) para valores dinâmicos.** Nunca concatene strings na query — risco de SQL injection.

**INSERT:**

```
Node: Postgres
Operação: Insert
Table: usuarios
Columns: nome, email, created_at
Valores (do item anterior):
  nome: {{ $json.nome }}
  email: {{ $json.email }}
  created_at: {{ $now.toISO() }}
```

**UPDATE:**

```
Node: Postgres
Operação: Update
Table: usuarios
Update Key: id
Columns: nome, email, updated_at
```

**DELETE:**

```
Node: Postgres
Operação: Execute Query
Query:
  DELETE FROM sessoes
  WHERE expires_at < NOW()
  RETURNING id
```

---

### 4.3 Cenário Real: ETL Agendado

**Objetivo:** Todo dia às 08h, buscar pedidos com status "pendente" criados ontem e inserir em uma tabela de relatório.

```
┌──────────────┐     ┌─────────────────┐     ┌──────────────┐     ┌──────────────────┐
│  Cron Trigger│────▶│ Postgres (SELECT)│────▶│  Código JS   │────▶│ Postgres (INSERT) │
│  Todo dia 8h │     │ pedidos pendentes│     │  (Transforma)│     │  relatorio_diario │
└──────────────┘     └─────────────────┘     └──────────────┘     └──────────────────┘
```

**Node 1 — Cron Trigger:**
```
Cron Expression: 0 8 * * *
(Executa todo dia às 08:00)
```

**Node 2 — Postgres SELECT:**
```sql
SELECT
  p.id,
  p.numero_pedido,
  c.nome AS cliente,
  p.valor_total,
  p.status,
  p.created_at
FROM pedidos p
JOIN clientes c ON c.id = p.cliente_id
WHERE p.status = 'pendente'
  AND p.created_at::date = CURRENT_DATE - INTERVAL '1 day'
ORDER BY p.valor_total DESC
```

**Node 3 — Code (Transformação JS):**
```javascript
// Transforma e enriquece os dados
const items = $input.all();

return items.map(item => {
  const pedido = item.json;
  
  return {
    json: {
      pedido_id: pedido.id,
      numero: pedido.numero_pedido,
      cliente: pedido.cliente,
      valor: pedido.valor_total,
      valor_formatado: `R$ ${Number(pedido.valor_total).toFixed(2)}`,
      data_referencia: new Date().toISOString().split('T')[0],
      prioridade: pedido.valor_total > 1000 ? 'ALTA' : 'NORMAL'
    }
  };
});
```

**Node 4 — Postgres INSERT:**
```
Operação: Insert
Table: relatorio_diario
Columns: pedido_id, numero, cliente, valor, valor_formatado, data_referencia, prioridade
```

---

## 5. Integração com APIs REST

### 📌 Resumo Executivo
> O node **HTTP Request** é o mais versátil do n8n. Ele suporta todos os métodos HTTP, múltiplos tipos de autenticação e permite inspecionar cada request/response durante debug.

---

### 5.1 Node HTTP Request — Configurações Essenciais

**Configuração básica:**

```
Method:  GET | POST | PUT | PATCH | DELETE
URL:     https://api.exemplo.com/endpoint
         (pode usar expressões: {{ $json.base_url }}/users)

Headers:
  Content-Type: application/json
  Accept: application/json

Body (para POST/PUT):
  JSON: {
    "nome": "{{ $json.nome }}",
    "email": "{{ $json.email }}"
  }
```

**Opções avançadas importantes:**
```
✅ Retry on Failure: 3 tentativas, intervalo 1000ms
✅ Continue on Fail: útil para processar arrays com erros parciais
✅ Response Format: JSON (padrão) | Text | File
✅ Timeout: 10000ms (10 segundos recomendado)
```

---

### 5.2 Autenticação

**Bearer Token (JWT — comum em APIs Spring Boot):**
```
Authentication: Header Auth
Name: Authorization
Value: Bearer {{ $credentials.minha_api.token }}

// Ou diretamente:
Value: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Basic Auth:**
```
Authentication: Basic Auth
User: usuario
Password: senha
(n8n faz o encode em Base64 automaticamente)
```

**OAuth2 (APIs Google, Microsoft, etc.):**
```
1. Crie Credential do tipo OAuth2
2. Preencha Client ID, Client Secret, Auth URL, Token URL
3. Clique em "Connect" e autorize no browser
4. n8n gerencia renovação de token automaticamente
```

**API Key personalizada:**
```
Authentication: Header Auth
Name: X-API-Key
Value: {{ $credentials.minha_api.apiKey }}
```

---

### 5.3 Cenário Real: Webhook → API Externa → PostgreSQL

**Contexto:** Sua API Spring Boot recebe um pedido, envia para o n8n via webhook, que enriquece com dados de uma API externa (ex: validação de CEP) e salva no banco.

```
Spring Boot          n8n Workflow
   │                    │
   │  POST /webhook      │
   │  { pedido_id,       │
   │    cep: "01310-100"}│
   └──────────────────▶ Webhook Trigger
                         │
                         ▼
                     HTTP Request
                  (ViaCEP: busca endereço)
                  GET https://viacep.com.br/ws/
                        {{ $json.cep }}/json/
                         │
                         ▼
                      Code Node
                  (mescla dados do pedido
                   com dados do endereço)
                         │
                         ▼
                    Postgres INSERT
                  (salva pedido completo)
                         │
                         ▼
                  Respond to Webhook
                  (retorna 200 + dados)
                         │
   Spring Boot ◀──────────┘
   (recebe resposta)
```

**Node 1 — Webhook Trigger:**
```
Method: POST
Path: pedido-enriquecimento
Response Mode: Response Node (aguarda o último node)
```

**Node 2 — HTTP Request (ViaCEP):**
```
Method: GET
URL: https://viacep.com.br/ws/{{ $json.body.cep }}/json/
Headers: Accept: application/json
```

**Node 3 — Code (Mescla dados):**
```javascript
const webhookData = $('Webhook').item.json.body;
const enderecoData = $input.item.json;

// Verifica se CEP é válido
if (enderecoData.erro) {
  throw new Error(`CEP ${webhookData.cep} não encontrado`);
}

return {
  json: {
    pedido_id: webhookData.pedido_id,
    cep: webhookData.cep,
    logradouro: enderecoData.logradouro,
    bairro: enderecoData.bairro,
    cidade: enderecoData.localidade,
    estado: enderecoData.uf,
    endereco_completo: `${enderecoData.logradouro}, ${enderecoData.bairro}, ${enderecoData.localidade} - ${enderecoData.uf}`,
    enriquecido_em: new Date().toISOString()
  }
};
```

**Node 4 — Postgres INSERT:**
```sql
INSERT INTO pedidos_enderecos
  (pedido_id, cep, logradouro, bairro, cidade, estado, endereco_completo, enriquecido_em)
VALUES
  ($1, $2, $3, $4, $5, $6, $7, $8)
ON CONFLICT (pedido_id)
DO UPDATE SET
  endereco_completo = EXCLUDED.endereco_completo,
  enriquecido_em = EXCLUDED.enriquecido_em
```

**Node 5 — Respond to Webhook:**
```
Respond With: JSON
JSON:
{
  "sucesso": true,
  "pedido_id": "{{ $('Code').item.json.pedido_id }}",
  "endereco": "{{ $('Code').item.json.endereco_completo }}"
}
```

---

## 6. Tópicos Avançados

### 📌 Resumo Executivo
> Com o básico dominado, é hora de escrever workflows robustos: tratamento de erros que não derrubam o fluxo, expressões avançadas para transformar dados e boas práticas para manter performance em produção.

---

### 6.1 Tratamento de Erros

**Estratégia 1 — Continue on Fail:**
```
Em qualquer node → Settings → "On Error": Continue
→ O workflow continua, e o node seguinte recebe:
  { "error": "mensagem do erro" }
→ Use um node IF logo após para verificar
```

**Estratégia 2 — Error Workflow:**
```
1. Crie um workflow separado chamado "Error Handler"
2. Configure com Trigger: "On Error"
3. Em cada workflow importante, defina Settings → Error Workflow
4. O Error Handler recebe contexto completo do erro
```

**Exemplo de Error Handler workflow:**
```javascript
// Code node no Error Handler
const erro = $json;

return {
  json: {
    workflow: erro.workflow.name,
    node: erro.execution.lastNodeExecuted,
    mensagem: erro.execution.error.message,
    timestamp: new Date().toISOString(),
    dados_entrada: JSON.stringify(erro.execution.error.context)
  }
};

// Conecte a seguir:
// → Slack (notifica o time)
// → Postgres (salva log de erro)
// → Email (alerta crítico)
```

**Estratégia 3 — Try/Catch em Code node:**
```javascript
try {
  const resultado = await complexOperation();
  return { json: { sucesso: true, data: resultado } };
} catch (error) {
  return { json: { 
    sucesso: false, 
    erro: error.message,
    fallback_data: {}
  }};
}
```

**Estratégia 4 — Node IF para validação:**
```
Node IF:
  Condição 1: {{ $json.status }} igual a "erro"
  
  → Saída TRUE (caminho de erro):
    → Notificação + Log
  
  → Saída FALSE (caminho feliz):
    → Continua processamento normal
```

---

### 6.2 Expressões e Transformação de Dados

**Sintaxe básica:**
```javascript
// Acessar dado do item atual
{{ $json.campo }}
{{ $json.objeto.propriedade }}
{{ $json.array[0] }}

// Acessar item de outro node pelo nome
{{ $('Nome do Node').item.json.campo }}

// Acessar todos os items de outro node
{{ $('Nome do Node').all() }}

// Data/hora
{{ $now }}                          // DateTime atual
{{ $now.toISO() }}                  // "2024-01-15T10:30:00.000Z"
{{ $now.toFormat('dd/MM/yyyy') }}   // "15/01/2024"
{{ $today }}                        // Só a data
```

**Transformações comuns:**
```javascript
// String
{{ $json.nome.toUpperCase() }}
{{ $json.nome.toLowerCase() }}
{{ $json.nome.trim() }}
{{ $json.texto.replace('antigo', 'novo') }}
{{ [$json.nome, $json.sobrenome].join(' ') }}

// Número
{{ Number($json.valor).toFixed(2) }}
{{ Math.round($json.valor) }}
{{ parseInt($json.id_string) }}

// Condicional (ternário)
{{ $json.ativo ? 'Ativo' : 'Inativo' }}
{{ $json.valor > 100 ? 'Alto' : 'Normal' }}

// Verificação de nulo
{{ $json.campo ?? 'valor padrão' }}
{{ $json.objeto?.propriedade ?? '' }}

// Data
{{ new Date($json.data_string).toISOString() }}
{{ $now.minus({days: 1}).toISO() }}   // ontem
{{ $now.plus({hours: 2}).toISO() }}   // daqui 2h
```

**No Code Node — Manipulação de arrays:**
```javascript
// Filtrar items
const items = $input.all();

const ativos = items.filter(item => item.json.ativo === true);
return ativos;

// Transformar (map)
return items.map(item => ({
  json: {
    id: item.json.id,
    nome_upper: item.json.nome.toUpperCase(),
    processado_em: new Date().toISOString()
  }
}));

// Agrupar (reduce para relatório)
const total = items.reduce((acc, item) => {
  return acc + Number(item.json.valor);
}, 0);

return [{ json: { total, quantidade: items.length } }];

// Ordenar
return items.sort((a, b) => b.json.valor - a.json.valor);
```

**Node Set — Modo avançado:**
```javascript
// Para transformações rápidas sem Code node
// Use "Add Expression" em cada campo

Nome:    {{ $json.first_name + ' ' + $json.last_name }}
Email:   {{ $json.email.toLowerCase() }}
Status:  {{ $json.score >= 7 ? 'aprovado' : 'reprovado' }}
```

---

### 6.3 Sub-Workflows (Workflows Reutilizáveis)

Crie workflows "helpers" que podem ser chamados por outros workflows:

```
Workflow Principal
│
├── Busca dados do PostgreSQL
├── Para cada registro:
│   └── Chama Sub-workflow "Enviar Email" ◀─── Reutilizável!
│       (recebe: destinatario, assunto, corpo)
│
└── Finaliza e gera relatório
```

**Como criar um Sub-workflow:**
1. Crie novo workflow
2. Adicione Trigger: **Execute Workflow Trigger**
3. Construa a lógica
4. No workflow principal, use node **Execute Workflow**:
   ```
   Source: By ID ou By Name
   Workflow: [nome do sub-workflow]
   Wait for Sub-Workflow: ✅ (aguarda resposta)
   ```

---

### 6.4 Boas Práticas de Performance e Organização

**1. Nomeie nodes descritivamente:**
```
❌ Set, Set1, Set2
✅ "Formatar dados cliente", "Calcular total", "Preparar resposta"
```

**2. Use Sticky Notes para documentação:**
- Clique direito no canvas → Add Sticky Note
- Documente propósito do workflow, decisões de design, alertas

**3. Limite de items em loops:**
```javascript
// Se processar muitos items, use paginação
// No Code node, processe em lotes:
const BATCH_SIZE = 50;
const items = $input.all();
const lote = items.slice(0, BATCH_SIZE);
// Use Loop Over Items node para percorrer tudo
```

**4. Desative execuções de teste em produção:**
```
Settings → Executions → Save Manual Executions: OFF
(economiza espaço em banco em produção)
```

**5. Organize com pastas:**
- Crie pastas por domínio: `/financeiro`, `/clientes`, `/notificacoes`

**6. Use variáveis de ambiente para configurações:**
```
Em vez de hardcodar URLs e valores:
{{ $env.API_BASE_URL }}
{{ $env.MAX_RETRIES }}

Configure em: Settings → Variables (n8n Cloud/v1.0+)
Ou via variáveis de ambiente do Docker
```

**7. Cuidado com rate limits de APIs:**
```
Node: HTTP Request
Settings: 
  ✅ Batch Size: 10 (processa 10 por vez)
  ✅ Batch Interval: 1000ms (aguarda 1s entre lotes)
```

**8. Monitore o painel de execuções:**
```
/executions → Verifique execuções com erro regularmente
Configure alertas de erro via Error Workflow
```

**9. Backup de workflows:**
```bash
# Exporte todos os workflows via CLI
docker exec n8n n8n export:workflow --all --output=/backup/workflows.json

# Ou individualmente pela UI: 
# Workflow → Menu (⋮) → Download
```

**10. Padrão de nomenclatura de workflows:**
```
[DOMINIO] Descrição da ação - Trigger
Ex:
  [PEDIDOS] Enriquecer endereço - Webhook POST
  [RELATORIO] Gerar resumo diário - Cron 08h
  [CLIENTES] Sincronizar com CRM - Cron horário
```

---

## 7. Referência Rápida

### 7.1 Nodes Mais Usados

| Node | Uso |
|---|---|
| **Webhook** | Receber chamadas HTTP externas |
| **Schedule Trigger** | Executar em intervalos (cron) |
| **HTTP Request** | Chamar APIs REST externas |
| **Postgres** | SELECT, INSERT, UPDATE, DELETE |
| **Code** | JavaScript customizado |
| **Set** | Definir/transformar campos |
| **IF** | Lógica condicional (true/false) |
| **Switch** | Múltiplos caminhos (switch/case) |
| **Loop Over Items** | Iterar sobre arrays |
| **Merge** | Combinar dados de múltiplos nodes |
| **Execute Workflow** | Chamar sub-workflows |
| **Respond to Webhook** | Retornar resposta ao caller |
| **Wait** | Pausar execução (delay/webhook) |
| **Error Trigger** | Capturar erros de outros workflows |

---

### 7.2 Expressões de Data (Luxon)

```javascript
$now                                    // DateTime atual
$today                                  // Data atual (sem hora)
$now.toISO()                            // ISO 8601
$now.toFormat('dd/MM/yyyy HH:mm')       // Formatado
$now.plus({ days: 7 })                  // Daqui 7 dias
$now.minus({ hours: 2 })                // 2 horas atrás
$now.startOf('day')                     // Início do dia
$now.endOf('month')                     // Fim do mês
DateTime.fromISO($json.data)            // Parse de string ISO
$now.diff(DateTime.fromISO($json.data)) // Diferença entre datas
```

---

### 7.3 Atalhos de Teclado no Editor

| Atalho | Ação |
|---|---|
| `Ctrl + S` | Salvar workflow |
| `Ctrl + Z` | Desfazer |
| `Ctrl + A` | Selecionar todos os nodes |
| `Ctrl + C / V` | Copiar/Colar nodes |
| `Ctrl + D` | Duplicar node selecionado |
| `Del` | Deletar node selecionado |
| `Ctrl + Enter` | Executar workflow |
| `Scroll` | Zoom in/out |
| `Espaço + Drag` | Mover o canvas |
| `F2` | Renomear node selecionado |

---

### 7.4 Estrutura de Projeto Recomendada

```
n8n Workspace/
│
├── 📁 Produção/
│   ├── [PEDIDOS] Processar novo pedido - Webhook
│   ├── [PEDIDOS] Status diário - Cron
│   ├── [CLIENTES] Sincronizar CRM - Cron
│   └── [NOTIF] Alertas de erro - Error Trigger
│
├── 📁 Helpers/
│   ├── [UTIL] Enviar email template
│   ├── [UTIL] Notificar Slack
│   └── [UTIL] Log no banco
│
└── 📁 Desenvolvimento/
    ├── [DEV] Teste de integração Postgres
    └── [DEV] Sandbox API externa
```

---

### 7.5 Checklist de Workflow Pronto para Produção

```
✅ Workflow tem nome descritivo no padrão [DOMINIO] Ação - Trigger
✅ Sticky Note explica propósito e decisões importantes
✅ Error Workflow configurado (Settings → Error Workflow)
✅ Credenciais usam nomes padronizados (não "Untitled")
✅ Queries SQL usam parâmetros ($1, $2) — sem concatenação
✅ HTTP Requests têm timeout configurado (10s)
✅ HTTP Requests têm "Retry on Fail" ativado
✅ Nodes de produção testados com dados reais
✅ Workflow ativado (toggle Active)
✅ Primeira execução monitorada no painel Executions
```

---

## 🎯 Próximos Passos Recomendados

1. **Semana 1:** Setup + Hello World + integração básica PostgreSQL
2. **Semana 2:** Webhook da sua API Spring Boot → n8n → resposta
3. **Semana 3:** Cenário ETL completo + tratamento de erros
4. **Semana 4:** Sub-workflows + monitoramento + documentação

---

## 📚 Recursos Adicionais

- **Documentação oficial:** https://docs.n8n.io
- **Templates prontos:** https://n8n.io/workflows
- **Fórum da comunidade:** https://community.n8n.io
- **Referência de expressões:** https://docs.n8n.io/code/expressions
- **Node Postgres:** https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.postgres

---

*Guia elaborado para desenvolvedor com stack Java · Spring · PostgreSQL · Angular — versão n8n 1.x*
