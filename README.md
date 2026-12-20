# Fraud Platform

Detecção de fraude em transações financeiras em tempo real: microsserviços orientados a eventos (Kafka), modelo XGBoost servido via FastAPI, autenticação JWT e auditoria imutável em PostgreSQL.

**Stack:** NestJS · FastAPI · Kafka · XGBoost · PostgreSQL · Docker Compose · Prometheus/Grafana · MLflow · GitHub Actions

**O que ele faz:** uma transação entra pelo API Gateway (JWT), é publicada no Kafka, o `ml-serving` calcula o score de fraude e o `audit-service` grava o resultado. Fluxo completo testado de ponta a ponta.

**Resultado do modelo:** <!-- PREENCHA: dataset (Credit Card Fraud, Kaggle), precision, recall, AUC-PR -->

---

## Arquitetura

```
Cliente ──▶ API Gateway (NestJS :3000) ──▶ Auth Service (NestJS :3002)
                    │ publica
                    ▼
            Kafka: transactions.raw
                    │ consome
                    ▼
            ML Serving (FastAPI :8000, XGBoost + Scaler)
                    │ publica
                    ▼
            Kafka: transactions.predictions
                    │ consome
                    ▼
            Audit Service (NestJS :3003) ──▶ PostgreSQL (audit_logs)
```

Infraestrutura de apoio: PostgreSQL, MongoDB, Redis, Zookeeper, MLflow, Prometheus, Grafana e Kafka UI, todos via `docker-compose.yml`.
Tópicos: `transactions.raw`, `transactions.features`, `transactions.predictions`, `transactions.dead-letter`.

| Serviço | Tecnologia | Porta | Função |
|---|---|---|---|
| api-gateway | NestJS | 3000 | Recebe transações, valida JWT, publica no Kafka |
| auth-service | NestJS | 3002 | Login (bcrypt) e emissão de JWT |
| audit-service | NestJS | 3003 | Consome predições, persiste e expõe consultas |
| ml-serving | FastAPI | 8000 | Predição de fraude (HTTP e Kafka) |

## Como rodar

Pré-requisitos: Docker e Docker Compose, ~10 GB livres e as portas 3000, 3001, 3002, 3003, 5433, 6379, 8000, 8080, 9090, 27017 e 29092 livres.

Gere o par de chaves RS256 (a chave privada nunca deve ser commitada) e os hashes das senhas de teste:

```bash
mkdir -p keys
openssl genrsa -out keys/private.pem 2048
openssl rsa -in keys/private.pem -pubout -out keys/public.pem
node -e "require('bcrypt').hash('suasenha',10).then(console.log)"
```

Depois de copiar o `.env.example` (comando abaixo), coloque os hashes no `.env` (`ADMIN_PASSWORD_HASH`, `ANALYST_PASSWORD_HASH`, `VIEWER_PASSWORD_HASH`), escapando cada `$` como `$$`.

```bash
cp .env.example .env      # ajuste os valores; nunca commite o .env real
docker compose up --build -d
docker compose ps         # kafka-setup sai com Exited (0): é o esperado
```

Atalhos: `make up`, `make down`, `make logs`, `make ps`.

### Testando o fluxo

```bash
# 1. Login
curl -s -X POST http://localhost:3002/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"<senha-de-teste-do-.env>"}'

# 2. Enviar transação
curl -s -X POST http://localhost:3000/transactions \
  -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" \
  -d '{"amount": 15000, "merchant": "Loja Teste", "location": "Porto Alegre"}'

# 3. Conferir a predição
curl -s http://localhost:3003/audit/stats
curl -s "http://localhost:3003/audit?limit=5"
```

## Segurança

| Controle | Estado |
|---|---|
| Autenticação JWT entre gateway e auth-service | Implementado (RS256: o auth-service assina com a chave privada e o gateway verifica com a pública) |
| Hash de senha | bcrypt; os hashes dos usuários de teste vêm de variáveis de ambiente (`ADMIN/ANALYST/VIEWER_PASSWORD_HASH`), não ficam no código |
| Segredos fora do código | `.env` ignorado pelo git; `.env.example` só com valores de exemplo |
| Endpoint de predição na AWS (`aws-free/`) | Exige a chave `x-api-key` (resposta 401 sem ela) |
| Usuários de teste | Em memória, **somente para desenvolvimento** |
| Proteção da branch `main` e secret scanning | Planejado |

### Auditoria de segurança

Antes de tornar o repositório público, fiz uma auditoria de segurança e corrigi o que encontrei: um endpoint sem autenticação, dados de infraestrutura no repositório e hashes de senha fixos no código. O relato completo, com o que ainda está em aberto, está neste post (em inglês): https://dev.to/carolzolet/i-audited-my-own-fraud-detection-project-before-making-it-public-here-is-what-i-found-1d5m

## Status e roadmap

**Funcionando (testado ponta a ponta):** gateway, auth, audit, ml-serving, stack de 14 serviços no Compose, pipeline de eventos no Kafka.

**Próximos passos:**
- [ ] Feature Service com Redis (cálculo de features em tempo real)
- [ ] Explicabilidade com SHAP no `ml-serving`
- [ ] Usuários persistidos
- [ ] Integrar ou separar as trilhas `aws-free/` (Lambda + Cognito + DynamoDB) e GKE (`terraform/`, `k8s/`)
- [ ] Validar o CI/CD (`.github/workflows/deploy.yml`)
- [ ] MongoDB e Redis ainda sobem, mas nenhum serviço grava neles

## Estrutura

```
api-gateway/  auth-service/  audit-service/   # NestJS
ml-serving/                                   # FastAPI + modelos
docker/                                       # init.sql, Prometheus, Grafana
notebooks/                                    # EDA e treino
k8s/  terraform/  aws-free/                   # trilhas de deploy alternativas
```

> Dataset: [Credit Card Fraud Detection (Kaggle)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). Baixe em `notebooks/data/`, ele não é versionado.
