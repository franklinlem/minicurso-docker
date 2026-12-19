# Mini-Curso de Docker — Episódio 4: Volumes e Redes, onde os dados moram

Arquivo de comandos do episódio, para entrar como fonte no Gemini Notebook junto
com o plano do mini-curso e a documentação oficial.

**Testado em 19/12/2026 no frank-note** (Linux): Docker Engine **29.10.2**,
Docker Compose **v5.8.1**, imagem `postgres:19` e a stack do episódio 3.
Todas as saídas abaixo são reais, capturadas nesse teste.

## Cena 1 — O problema: container é descartável, dado não

Container foi feito para ser apagado e recriado. Se o banco guarda os dados
dentro do container, `docker compose down` leva os dados junto. A solução é
separar: o container roda o processo, o **volume** guarda os dados.

## Cena 2 — Volume nomeado no compose.yaml

Duas mudanças no arquivo do episódio 3: declarar o volume no serviço `db` e
declarar o volume no topo do arquivo.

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
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d tarefas"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

Atenção ao caminho: a partir da imagem `postgres:18`, o volume declarado pela
imagem é **`/var/lib/postgresql`** (antes era `/var/lib/postgresql/data`).
Montar no caminho antigo com imagem nova = dados fora do volume, sem erro
óbvio. Conferir sempre a documentação da imagem.

## Cena 3 — A prova: dado sobrevive ao down

```bash
docker compose up -d --build
docker compose exec db psql -U postgres -d tarefas
```

```sql
CREATE TABLE tarefas (id serial PRIMARY KEY, titulo text);
INSERT INTO tarefas (titulo) VALUES ('sobreviver ao down');
SELECT * FROM tarefas;
```

Saída real do teste:

```text
 id |       titulo
----+--------------------
  1 | sobreviver ao down
(1 row)
```

```bash
docker volume ls            # curso-docker-ep4_pgdata
docker compose down         # apaga containers e rede, NÃO o volume
docker compose up -d
docker compose exec db psql -U postgres -d tarefas -c "SELECT * FROM tarefas;"
#  1 | sobreviver ao down   ← o dado continuou lá
```

## Cena 4 — O comando que apaga tudo: down -v

```bash
docker compose down -v      # o -v apaga também os volumes
docker volume ls            # pgdata sumiu
docker compose up -d        # banco nasce vazio de novo
```

No teste, depois do `down -v` e um novo `up`, o `\dt` respondeu
"Did not find any tables." — banco zerado. Regra prática: `down` é rotina,
`down -v` é decisão consciente de apagar os dados. Em produção, nunca sem
backup.

## Cena 5 — Bind mount e backup

Volume nomeado é gerenciado pelo Docker (fica em `/var/lib/docker/volumes`).
**Bind mount** aponta para uma pasta sua: `./dados:/caminho/no/container` —
útil para arquivos que você quer ver/editar do hospedeiro. Para banco, volume
nomeado é o padrão; bind mount de dados do PostgreSQL costuma dar problema de
permissão.

Backup simples, testado:

```bash
mkdir -p backup
docker compose exec -T db pg_dump -U postgres tarefas > backup/tarefas.sql
ls -lh backup/    # tarefas.sql, 2.1K no teste
```

## Cena 6 — Redes: quem fala com quem

O Compose cria uma rede bridge só da stack (`curso-docker-ep4_default` no
teste). Dentro dela, cada serviço resolve pelo nome (episódio 3):

```bash
docker network ls
docker network inspect curso-docker-ep4_default
# api 172.18.0.3/16, db 172.18.0.2/16 no teste
```

Para isolar: declarar duas redes, `frontend` e `backend`; a API entra nas
duas, o banco só na `backend`. Assim, mesmo que outro serviço entre na
`frontend`, ele não alcança o banco. Portas publicadas (`ports`) são a única
porta de entrada de fora — e banco em produção não publica porta nenhuma.

```yaml
services:
  api:
    networks: [frontend, backend]
  db:
    networks: [backend]
    # sem "ports" em produção

networks:
  frontend:
  backend:
```

## Cena 7 — Erros comuns

1. Montar volume no caminho errado (`/var/lib/postgresql/data` em imagem
   nova) → dado fora do volume, some no próximo `down`.
2. `docker compose down -v` por reflexo → apaga o banco junto.
3. Achar que volume é backup → volume protege de apagar container, não de
   apagar volume, disco ou erro humano. Backup é `pg_dump` (ou snapshot)
   guardado fora.
4. Publicar a porta do banco em produção → qualquer um na rede tenta
   conectar; dentro da stack, o nome do serviço basta.
5. Bind mount de dados do banco com permissão errada → PostgreSQL não sobe.

## Cena 8 — Exercício e ponte

Exercício: subir a stack, criar uma tabela, dar `docker compose down`,
subir de novo e conferir o dado; depois fazer o `pg_dump`, dar `down -v`,
subir e restaurar o backup com `psql < backup/tarefas.sql`.

Ponte: "stack com dados persistentes e rede isolada. No próximo episódio, o
dia a dia: depurar container que não sobe, ver logs, entrar no container e
limpar o que o Docker acumula."

## Prompt de foco para o Gemini Notebook

> Episódio 4 do Mini-Curso de Docker para Devs Backend. Mostre o compose.yaml
> com o volume `pgdata` em `/var/lib/postgresql` (alertando a mudança de
> caminho a partir do postgres:18), a prova do dado sobrevivendo ao
> `docker compose down`, o `down -v` apagando tudo, bind mount vs volume
> nomeado, o backup com `pg_dump`, a rede do Compose com DNS por nome de
> serviço e o isolamento frontend/backend sem publicar a porta do banco.
> Pelo menos 70% das telas com código/terminal visível. Termine com o
> exercício de backup/restauração e a ponte para depuração.

Formato Explicativo (não Curta), estilo Clássico, "Revisar notas para a
produção" ligado. Fontes selecionadas: plano do mini-curso, este arquivo e
as páginas oficiais listadas no plano.
