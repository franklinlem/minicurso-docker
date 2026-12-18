# Mini-Curso de Docker — Episódio 3: Docker Compose, API + PostgreSQL juntos

Arquivo de comandos do episódio, para entrar como fonte no Gemini Notebook junto
com o plano do mini-curso e a documentação oficial.

**Testado em 18/12/2026 no frank-note** (Linux): Docker Engine **29.10.2**,
Docker Compose **v5.8.1**, imagem `postgres:19` e a API de tarefas do episódio
17 do Curso Completo de Go, empacotada no episódio 2. Todas as saídas abaixo
são reais, capturadas nesse teste.

Nota honesta para narrar: neste episódio a API e o banco sobem juntos, mas a
API ainda guarda as tarefas em memória — a ligação de verdade com o PostgreSQL
é o projeto do Curso Completo de PostgreSQL. Aqui o assunto é orquestrar a
stack.

## Cena 1 — O problema: dois `docker run` não escalam

Episódio 1: um comando gigante para o banco. Episódio 2: build + run para a
API. Com dois serviços já são três comandos com flags que ninguém lembra, na
ordem certa, toda vez. O Compose declara a stack inteira num arquivo e sobe
tudo com um comando.

## Cena 2 — O compose.yaml, linha a linha

```yaml
services:
  api:
    build: ./api
    ports:
      - "8081:8080"
    environment:
      PORT: "8080"
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:19
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?defina POSTGRES_PASSWORD no .env}
      POSTGRES_DB: tarefas
    ports:
      - "5433:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d tarefas"]
      interval: 5s
      timeout: 3s
      retries: 10
```

Explicar na tela:
- `services` é a lista da stack; cada serviço vira um container;
- `build: ./api` constrói a imagem a partir do Dockerfile da pasta (o do
  episódio 2); `image: postgres:19` usa imagem pronta, tag fixada;
- `ports` é o `-p` do episódio 1, declarado;
- `environment` é o `-e`; `${POSTGRES_PASSWORD:?...}` lê do arquivo `.env` e
  **falha na hora** se a variável não existir — segredo fora do YAML e fora
  do Git (o `.env` entra no `.gitignore`; o repo traz um `.env.example`);
- `healthcheck` com `pg_isready` pergunta ao banco "aceita conexão?";
- `depends_on` com `condition: service_healthy`: a API só sobe depois que o
  healthcheck do banco passar. Sem a condição, o Compose só garante a ordem
  de partida dos containers — e container de pé não é banco pronto (o mesmo
  cuidado dos logs no episódio 1).

Arquivo `.env` ao lado do compose.yaml:

```text
POSTGRES_PASSWORD=curso123
```

## Cena 3 — Subir a stack com um comando

```bash
docker compose config --quiet   # valida o YAML antes de subir
docker compose up -d --build
docker compose ps
curl http://localhost:8081/saude
```

Saída real do teste:

```text
Container curso-docker-ep3-db-1 Starting
Container curso-docker-ep3-db-1 Started
Container curso-docker-ep3-db-1 Waiting
Container curso-docker-ep3-db-1 Healthy
Container curso-docker-ep3-api-1 Starting
Container curso-docker-ep3-api-1 Started

NAME                     IMAGE                  COMMAND                  SERVICE   CREATED          STATUS                   PORTS
curso-docker-ep3-api-1   curso-docker-ep3-api   "/api"                   api       10 seconds ago   Up 3 seconds             0.0.0.0:8081->8080/tcp, [::]:8081->8080/tcp
curso-docker-ep3-db-1    postgres:19            "docker-entrypoint.s…"   db        10 seconds ago   Up 9 seconds (healthy)   0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp

{"status":"ok"}
```

Mostrar o `Waiting` → `Healthy` → API subindo: é o `depends_on` com
healthcheck trabalhando. Nomes dos containers seguem o padrão
`<projeto>-<serviço>-1`.

## Cena 4 — Logs e comandos do dia a dia

```bash
docker compose logs -f          # todos os serviços, prefixados
docker compose logs api         # só um serviço
docker compose exec db pg_isready -U postgres -d tarefas
docker compose restart api
docker compose down             # para e remove containers e a rede
```

Saída real dos logs no teste (prefixo por serviço):

```text
api-1  | 2026/12/18 16:23:00 API em http://localhost:8080
api-1  | ... "GET http://localhost:8081/saude HTTP/1.1" ... 200 16B
db-1   | ... database system is ready to accept connections
```

## Cena 5 — A rede do Compose e o DNS entre containers

O Compose cria uma rede só para a stack, e cada serviço é alcançável pelo
**nome do serviço**. Teste real, de dentro do container da API:

```bash
docker compose exec api getent hosts db
# 172.18.0.2        db  db
```

Ou seja: quando a API for conectar no banco, o endereço é `db:5432` — nada de
IP, nada de `localhost` (dentro do container, `localhost` é ele mesmo; erro
clássico de quem está começando). As portas publicadas (8081, 5433) são só
para acessar de fora, da máquina hospedeira.

## Cena 6 — Erros comuns

1. Esquecer o `.env` → o Compose falha antes de subir qualquer coisa, com a
   mensagem que a gente declarou no `${...:?mensagem}`. Erro cedo e claro,
   em vez de banco subindo sem senha.
2. `depends_on` sem `condition: service_healthy` → a API sobe junto com o
   container do banco e quebra ao conectar num banco que ainda está
   inicializando.
3. Conectar em `localhost:5432` de dentro da API → dentro do container,
   `localhost` é o próprio container; o banco é `db:5432`.
4. Porta ocupada no hospedeiro (8081/5433 já em uso) → mesmo erro do
   episódio 1; trocar o lado esquerdo do `ports`.

Noções de `profiles`: serviços com `profiles: ["ferramentas"]` só sobem com
`docker compose --profile ferramentas up` — útil para ferramentas que não
fazem parte da stack principal. Só mencionar; o episódio 6 retoma se precisar.

## Cena 7 — Exercício e ponte

Exercício para o espectador: adicionar um terceiro serviço `adminer`
(imagem `adminer`, porta 8082:8080) ao compose.yaml, subir a stack e abrir a
interface web conectando no servidor `db` — reparando que o nome do serviço
funciona também para ele.

Ponte: "a stack sobe e desce com um comando, mas se eu der `docker compose
down`, o que acontece com os dados do banco? No próximo episódio: volumes e
redes — onde os dados moram."

## Prompt de foco para o Gemini Notebook

> Episódio 3 do Mini-Curso de Docker para Devs Backend. Mostre o compose.yaml
> completo na tela e explique linha a linha, na ordem das cenas do arquivo de
> comandos: o problema dos dois `docker run`, services/build/image/ports/
> environment, o `.env` com a variável obrigatória, healthcheck com
> `pg_isready` e `depends_on` com `service_healthy`, o `up -d --build` com
> Waiting → Healthy, logs prefixados, o DNS pelo nome do serviço (`db:5432`)
> e os 4 erros comuns. Pelo menos 70% das telas com código/terminal visível;
> nada de narrar conceito sem o YAML ou o comando na tela. Termine com o
> exercício do Adminer e a ponte para volumes.

Formato Explicativo (não Curta), estilo Clássico, "Revisar notas para a
produção" ligado. Fontes selecionadas: plano do mini-curso, este arquivo e
as páginas oficiais listadas no plano.
