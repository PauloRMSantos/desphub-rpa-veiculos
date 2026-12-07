# DespHub RPA — Microsserviço de Consulta Veicular

Microsserviço em Go que automatiza **consultas de veículos no portal do
DETRAN-RS** (via login gov.br) e entrega **dados veiculares normalizados** ao
backend do ERP DespHub através de uma API REST simples.

Faz parte do **DespHub**, um ERP para despachantes de trânsito. O acesso gov.br do
próprio despachante é usado para consultar o portal oficial — os mesmos dados
públicos que qualquer pessoa pode consultar no site do DETRAN-RS com placa +
RENAVAM — e o serviço devolve tudo como JSON limpo e consistente, para que o
backend/front nunca precisem fazer scraping.

| | |
|---|---|
| **Linguagem** | Go 1.26 |
| **Runtime** | Binário único estático (sem CGO) · imagem Docker (Alpine) |
| **Portal** | DETRAN-RS |
| **Interface** | REST/JSON, consumida pelo backend Spring Boot do DespHub |

> **Contrato de integração** (endpoints, DTOs, códigos de status): [`docs/INTEGRATION.md`](docs/INTEGRATION.md).

---

## O que ele faz

1. Autentica no portal usando a sessão **gov.br** do despachante (o login é feito
   por um humano em um navegador real — credenciais nunca são automatizadas).
2. Chama a API JSON do DETRAN-RS para um veículo (placa + RENAVAM).
3. **Normaliza** o payload bruto em um contrato único e limpo: cadastro,
   licenciamento, impostos (IPVA), débitos, restrições e características especiais
   (ex.: *"recuperado de sinistro"*).
4. Mascara os dados pessoais do proprietário (LGPD) antes de devolver, quando
   habilitado.

---

## Tecnologias

- **Go 1.26** — servidor `net/http` da biblioteca padrão, logs estruturados em JSON com `log/slog`.
- **[chromedp](https://github.com/chromedp/chromedp)** — Chrome DevTools Protocol, usado para conectar a um navegador real e capturar a sessão gov.br (sem automação de credenciais).
- **[godotenv](https://github.com/joho/godotenv)** — carrega o `.env` em desenvolvimento (variáveis de ambiente reais têm prioridade em produção).
- **[google/uuid](https://github.com/google/uuid)** — correlação de logs por `jobId` em cada requisição.
- **Docker** (multi-stage, Alpine) + **docker-compose**, e uma unit **systemd** para VPS sem Docker.

### Arquitetura

Projeto em camadas, isoladas por interfaces — a navegação (frágil, específica do
portal) fica separada do parsing (puro, testável) e do domínio:

```
cmd/rpa              entrypoint do servidor HTTP
cmd/desphub-login    utilitário que captura o token gov.br e o injeta (modo token)

internal/api         handlers REST
internal/query       orquestração de domínio — status, anonimização
internal/model       o contrato público (DTOs de request/response)
internal/portals/
  detranrs/          login no navegador + client da API JSON + parser
internal/browser     fábrica de sessão chromedp (exec local + attach remoto)
internal/config      configuração 12-factor por ambiente
internal/logger      slog JSON + correlação por jobId
internal/pii         anonimização de PII (LGPD)

fixtures/            JSON real (anonimizado) usado pelos testes do parser
docker/              Dockerfiles (completo c/ Chromium; mínimo modo-token para VPS)
deploy/              docker-compose + unit systemd + templates de env
scripts/             start-chrome.sh (abre o Chrome dedicado de depuração)
docs/                guia de integração
```

- **O parsing nunca toca a rede** — `ParseVehicle(raw []byte)` é uma função pura,
  totalmente testada contra fixtures reais (anonimizados) do portal.
- **Valores monetários** são sempre devolvidos como **strings decimais**
  (`"1234.56"`) para mapear com segurança em `BigDecimal` no backend.

---

## Modos de login

O login gov.br exige um navegador real e, eventualmente, um humano. Defina
`LOGIN_MODE`:

- **`manual`** (local / desenvolvimento): o serviço **conecta-se** a um Chrome que
  você abre com depuração remota (`scripts/start-chrome.sh`) e captura o token.
- **`token`** (produção / VPS): o serviço roda **headless, sem navegador**. A
  sessão gov.br é capturada em outro lugar e injetada via
  `POST /api/detran/session/token`.

---

## Como executar

A configuração vem do ambiente; em desenvolvimento o serviço carrega um `.env`
local automaticamente. Copie o template primeiro:

```bash
cp .env.example .env     # depois ajuste os valores
```

### Local (modo manual)

```bash
bash scripts/start-chrome.sh                 # abre o Chrome dedicado de depuração
LOGIN_MODE=manual PORT=8090 go run ./cmd/rpa
```

Health check e uma consulta:

```bash
curl -s localhost:8090/health

curl -s -X POST localhost:8090/api/detran/queries \
  -H 'content-type: application/json' \
  -d '{"plate":"ABC1D23","renavam":"123456789","types":["REGISTRATION","DEBTS","RESTRICTIONS","LICENSING"]}'
```

### Com Docker (recomendado para a VPS)

O backend e o RPA compartilham uma rede Docker privada; o RPA **não** é publicado
na internet — apenas o backend o alcança em `http://desphub-rpa:8080`.

```bash
echo "SESSION_TOKEN_APIKEY=$(openssl rand -hex 32)" > deploy/.env
docker compose -f deploy/docker-compose.yml up -d --build
docker compose -f deploy/docker-compose.yml logs -f desphub-rpa
```

### Em uma VPS sem Docker (systemd)

Faça cross-compile e rode o binário estático como serviço:

```bash
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o desphub-rpa ./cmd/rpa
scp desphub-rpa deploy/desphub-rpa.* user@vps:/tmp/
```

Os passos de instalação estão documentados em [`deploy/desphub-rpa.service`](deploy/desphub-rpa.service).

---

## API

Contrato completo em [`docs/INTEGRATION.md`](docs/INTEGRATION.md).

| Método | Rota | Finalidade |
|--------|------|------------|
| `GET`  | `/health` | Verificação de disponibilidade |
| `POST` | `/api/detran/queries` | Consulta um veículo |
| `POST` | `/api/detran/session/token` | Injeta a sessão gov.br capturada (protegido por `X-Api-Key`) |
| `GET`  | `/api/detran/session` | Status da sessão (`connected`, `expiresAt`) |
| `POST` | `/api/detran/session/reconnect` | Força um novo login manual (modo manual) |

---

## Configuração

| Variável | Padrão | Descrição |
|----------|--------|-----------|
| `PORT` | `8080` | Porta HTTP |
| `BIND_HOST` | `127.0.0.1` | Endereço de bind (`0.0.0.0` dentro do container) |
| `LOGIN_MODE` | *(vazio)* | `manual` (dev) ou `token` (prod) |
| `SESSION_TOKEN_APIKEY` | — | Protege o endpoint de injeção de token |
| `ANONYMIZE_PII` | `true` | Mascara o CPF do proprietário nas respostas (LGPD) |
| `DETRANRS_URL` | *(API oficial)* | Sobrescreve a URL base da API do DETRAN-RS |
| `CHROME_DEBUG_URL` | `http://localhost:9222` | Chrome remoto (modo manual) |
| `NAV_TIMEOUT` | `45s` | Timeout de navegação |
| `LOG_LEVEL` | `info` | `debug` · `info` · `warn` · `error` |

Veja [`.env.example`](.env.example) para a lista completa.

---

## Testes

```bash
go test ./...                          # testes unitários (parser com fixtures)
go vet ./...
go test -tags e2e ./internal/browser   # smoke real com chromedp (abre o portal)
```

O parser é coberto por testes que rodam contra respostas reais e **anonimizadas**
do portal em [`fixtures/`](fixtures/).

---

## LGPD e segurança

- Credenciais e tokens do gov.br **nunca são logados** nem devolvidos aos chamadores.
- A placa é mascarada nos logs; o CPF do proprietário é mascarado nas respostas
  quando `ANONYMIZE_PII=true`.
- O serviço é **apenas interno** (sem porta pública); o endpoint de injeção de
  token é protegido por `X-Api-Key`.
- `.env` e sessões de navegador persistidas estão no `.gitignore`.

> Os dados obtidos são de consulta pública no portal oficial do DETRAN-RS com placa
> + RENAVAM — este serviço automatiza o trabalho legítimo de um despachante
> habilitado, e a anonimização é aplicada como higiene de LGPD.

---

<sub>Parte do projeto **DespHub** · módulo `github.com/paulorosantos/desphub-rpa`</sub>
