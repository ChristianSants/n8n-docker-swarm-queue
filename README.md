# n8n Docker Swarm Stack

Este projeto disponibiliza uma stack Docker para rodar o [n8n](https://n8n.io/) com PostgreSQL e Redis usando **Docker Swarm**.  

Todas as variáveis sensíveis ficam centralizadas em um arquivo `.env`.

---

## Pré-requisitos

- Docker 20+ com suporte a Swarm  
- Docker Compose compatível com Swarm (`docker-compose.yml`)  
- Acesso à máquina com permissão para rodar comandos Docker  

---

## Inicialização do Swarm

Se estiver começando do zero:

```bash
# Forçar saída de qualquer Swarm existente
docker swarm leave --force

# Inicializar o Swarm
docker swarm init
```

## Build e deploy da stack

Exporta variáveis do .env e deploy

```bash
export $(cat .env) > /dev/null 2>&1; docker stack deploy n8n --with-registry-auth --compose-file=docker-compose.yml
```

## Parar aplicação

```bash
docker stack rm n8n
```

## Acessando o n8n

- Web UI: [http://127.0.0.1:5678](http://127.0.0.1:5678)  
- Autenticação básica configurada via `.env` (`N8N_BASIC_AUTH_USER` e `N8N_BASIC_AUTH_PASSWORD`)

---

## Observações

- Para atualizar a stack após alterar o `.env` ou `docker-compose.yml`:

```bash
export $(cat .env) > /dev/null 2>&1; docker stack deploy n8n --with-registry-auth --compose-file=docker-compose.yml
```

- Para verificar o status dos serviços:
```bash
docker stack services n8n
docker service logs n8n-n8n-web -f
```

- Lembre-se de configurar WEBHOOK_URL no .env para o IP ou domínio público se for usar webhooks externos.