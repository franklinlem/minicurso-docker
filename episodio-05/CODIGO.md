# Mini-Curso de Docker — Episódio 5: Depuração e limpeza no dia a dia

Arquivo de comandos do episódio, para entrar como fonte no Gemini Notebook junto
com o plano do mini-curso e a documentação oficial.

**Testado em 19/12/2026 no frank-note** (Linux): Docker Engine **29.10.2**,
Docker Compose **v5.8.1**, stack dos episódios 3–4. Todas as saídas abaixo
são reais, capturadas nesse teste.

## Cena 1 — O roteiro de depuração em 4 perguntas

Container não subiu ou está estranho? Antes de sair apagando tudo:
1. Ele está de pé? `docker compose ps`
2. O que ele disse? `docker compose logs`
3. Como ele está por dentro? `docker compose exec` / `docker inspect`
4. Quanto ele consome? `docker stats`

## Cena 2 — ps e logs, as duas primeiras paradas

```bash
docker compose ps
docker compose logs -f
docker compose logs --tail 50 api
docker compose logs --since 10m db
```

No teste, `ps` mostrou a API `Up` e o banco `Up (healthy)` — status e
healthcheck de relance. Nos logs, cada linha vem prefixada pelo serviço, e
`--since`/`--tail` evitam despejar o histórico inteiro no terminal.

## Cena 3 — Container que morre: exit code e restart

Simulação testada de um container que quebra na partida:

```bash
docker run -d --name quebra --restart on-failure:3 alpine:3.22 \
  sh -c "echo erro fatal simulado; exit 1"
docker ps -a --filter name=quebra
docker logs quebra
docker inspect quebra --format "exit={{.State.ExitCode}} restarts={{.RestartCount}}"
```

Saída real: status `Exited (1)`, o log repetido 4 vezes (partida + 3
retentativas) e `exit=1 restarts=3`. Lições:
- `docker ps` sem `-a` esconde container morto — para depurar, `ps -a`;
- exit code 1 = erro da aplicação; 137 = morto por falta de memória (OOM)
  ou `docker kill`; 0 = terminou normal;
- `restart: on-failure:3` no Compose evita loop infinito de reinício;
  `restart: unless-stopped` é o padrão sensato em produção.

## Cena 4 — Entrar no container e inspecionar

```bash
docker compose exec api sh
id                      # uid=1000(app) — sem root, como no episódio 2
wget -qO- http://localhost:8080/saude
docker inspect curso-docker-ep4-db-1 \
  --format "status={{.State.Status}} health={{.State.Health.Status}} restarts={{.RestartCount}}"
# status=running health=healthy restarts=0
```

`exec` roda um comando novo dentro do container de pé — não confundir com
`docker attach`, que gruda no processo principal. Imagem mínima (Alpine)
não tem bash nem curl: `sh` e `wget` resolvem; se precisar de mais
ferramentas, `docker run --rm -it --network <rede> alpine sh` como
container de depuração descartável, sem sujar a imagem da aplicação.

## Cena 5 — Consumo: docker stats

```bash
docker stats --no-stream
```

Saída real do teste: API com **4,8 MiB** de RAM e 0% de CPU; PostgreSQL com
**30,3 MiB**. É aqui que se descobre container vazando memória ou comendo
CPU — e o argumento para limites no Compose (`mem_limit`, `cpus`) em
produção.

## Cena 6 — Limpeza: o que o Docker acumula

```bash
docker system df
```

Saída real do teste no frank-note:

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          5         2         745.8MB   35kB (0%)
Containers      2         2         24.58kB   0B (0%)
Local Volumes   5         1         146.1MB   97.45MB (66%)
Build Cache     30        0         1.202GB   1.172GB
```

O vilão silencioso é o **build cache**: 1,2 GB acumulados só de builds dos
episódios. Comandos de limpeza, do seguro ao agressivo:

```bash
docker container prune        # containers parados
docker image prune            # imagens dangling (sem tag)
docker builder prune          # build cache
docker volume prune           # volumes não usados — CUIDADO: pode apagar dado
docker system prune           # tudo acima (sem volumes)
docker system prune -a --volumes   # o nuclear: só sabendo o que faz
```

Regra: rodar `docker system df` antes e depois; `volume prune` e
`--volumes` só com certeza de que nenhum volume ali guarda dado importante
(episódio 4).

## Cena 7 — Erros comuns

1. Apagar e recriar tudo no primeiro erro, sem ler o log — perde a pista.
2. `docker ps` sem `-a` e concluir que o container "sumiu".
3. Confundir exit 137 (OOM) com erro da aplicação.
4. `docker system prune -a --volumes` em servidor com banco — apaga volume
   de dado junto.
5. Instalar ferramentas de depuração na imagem de produção em vez de usar
   container descartável na mesma rede.

## Cena 8 — Exercício e ponte

Exercício: quebrar a stack de propósito (trocar a senha do `.env` com o
volume já criado, por exemplo), diagnosticar só com `ps`, `logs` e
`inspect`, e corrigir sem apagar o volume. Depois, `docker system df`,
limpar o build cache e medir de novo.

Ponte: "stack depurável e máquina limpa. No episódio final: deixar a stack
pronta para deploy — variáveis, restart, limites e o caminho para o
Coolify."

## Prompt de foco para o Gemini Notebook

> Episódio 5 do Mini-Curso de Docker para Devs Backend. Mostre o roteiro de
> depuração em 4 perguntas com os comandos na tela: `docker compose ps`,
> `logs` com `--tail`/`--since`, container que morre com exit code e
> `restart: on-failure:3`, `exec` dentro do container mínimo (sh/wget, sem
> root), `inspect` com health/restarts, `docker stats` com o consumo real
> da API e do PostgreSQL, e a limpeza com `docker system df` revelando o
> build cache de 1,2 GB e os comandos prune do seguro ao nuclear. Pelo
> menos 70% das telas com terminal visível. Termine com o exercício de
> quebrar e diagnosticar e a ponte para o deploy.

Formato Explicativo (não Curta), estilo Clássico, "Revisar notas para a
produção" ligado. Fontes selecionadas: plano do mini-curso, este arquivo e
as páginas oficiais listadas no plano.
