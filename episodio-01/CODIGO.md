# Mini-Curso de Docker — Episódio 1: Por que Docker? Container, imagem e primeiros comandos

Arquivo de comandos do episódio, para entrar como fonte no Gemini Notebook junto
com o plano do mini-curso e a documentação oficial.

**Testado em 18/12/2026 no frank-note** (Linux): Docker Engine **29.10.2**,
Docker Compose **v5.8.1**, imagem `postgres:19` (PostgreSQL **19.0**). Todas as
saídas abaixo são reais, capturadas nesse teste; IDs e tempos variam a cada
execução. Usar sempre a tag fixada `postgres:19`, nunca `latest` — `latest`
troca de versão maior sem avisar.

## Cena 1 — O problema: "na minha máquina funciona"

- Analogia: container é a marmita lacrada — a comida vai junto com o tempero,
  a temperatura e o talher. Não depende da cozinha de quem recebe.
- VM carrega um sistema operacional inteiro; container compartilha o kernel do
  hospedeiro e isola só o processo, os arquivos e a rede. Por isso sobe em
  segundos e pesa MB, não GB.
- Imagem = receita congelada (somente leitura). Container = a instância rodando
  a partir da imagem. Da mesma imagem nascem vários containers.

## Cena 2 — Conferir a instalação

```bash
docker --version
docker compose version
docker info --format '{{.ServerVersion}}'
```

Saída real do teste:

```text
Docker version 29.10.2, build 57d3ebd
Docker Compose version v5.8.1
29.10.2
```

Se `docker` pedir `sudo` no Linux, o usuário ainda não está no grupo `docker`
(erro comum nº 1 — ver Cena 7). No Windows/Mac, o Docker Desktop precisa estar
aberto.

## Cena 3 — Primeiro container: hello-world

```bash
docker run hello-world
```

Saída real (primeira vez, com download da imagem):

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pulling fs layer
4f55086f7dd0: Download complete
4f55086f7dd0: Pull complete
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

O que mostrar na tela, na ordem em que acontece: o Docker não acha a imagem
local, baixa do Docker Hub, cria o container, roda, imprime a mensagem e o
container encerra. Imagem baixada uma vez fica no cache local — da segunda vez,
sem download.

## Cena 4 — Imagens e containers: quem é quem

```bash
docker images
docker ps        # só os rodando — o hello-world já encerrou, não aparece
docker ps -a     # todos, inclusive os encerrados
```

Saída real do teste:

```text
$ docker images
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest   8c1bdbe92e92       25.9kB         9.49kB   U

$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED        STATUS                              PORTS     NAMES
59f0207eaba2   hello-world   "/hello"   1 second ago   Exited (0) Less than a second ago             naughty_perlman
```

Ponto didático: container encerrado continua existindo (dá para ver logs e
remover); imagem é o molde, container é a peça. Sem `--name`, o Docker inventa
um nome aleatório — no teste, `naughty_perlman`.

## Cena 5 — Demo: PostgreSQL 19 com um comando

```bash
docker run -d \
  --name pg-curso \
  -e POSTGRES_PASSWORD=curso123 \
  -e POSTGRES_DB=tarefas \
  -p 5433:5432 \
  postgres:19
```

Explicar flag a flag na tela:
- `-d` roda em segundo plano e devolve o terminal;
- `--name` dá nome fixo (sem ele, nome aleatório);
- `-e` passa variável de ambiente — `POSTGRES_PASSWORD` é obrigatória nesta
  imagem, sem ela o container nem sobe (erro comum nº 3);
- `POSTGRES_DB=tarefas` já cria o banco `tarefas` na primeira subida;
- `-p 5433:5432` publica a porta: 5433 no hospedeiro → 5432 dentro do
  container. Porta do hospedeiro é escolha nossa (5433 evita choque com um
  PostgreSQL já instalado na máquina);
- `postgres:19` fixa a versão maior. Nada de `latest`.

Na primeira vez ele baixa a imagem (no teste: 186 MB de conteúdo, 715 MB em
disco) e imprime o ID do container. Aviso de produção para narrar: senha em
texto puro no comando é só para o laboratório do curso; em produção, segredo
fora do comando e da imagem (episódio 6 retoma).

## Cena 6 — Ver, acompanhar e conectar

```bash
docker ps
docker logs pg-curso
docker logs -f pg-curso   # acompanhar ao vivo; Ctrl+C sai sem parar o container
```

Saída real do `docker ps` no teste:

```text
CONTAINER ID   IMAGE         COMMAND                  CREATED         STATUS         PORTS                                         NAMES
22e33d0bcf64   postgres:19   "docker-entrypoint.s…"   6 seconds ago   Up 2 seconds   0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp   pg-curso
```

Nos logs, procurar a linha `database system is ready to accept connections` —
é o sinal de que o banco aceita conexão (o container "de pé" não basta; na
primeira subida a linha aparece duas vezes: uma na inicialização e outra na
subida definitiva).

Conectar sem instalar nada no hospedeiro, usando o `psql` de dentro do
container:

```bash
docker exec -it pg-curso psql -U postgres -d tarefas
```

Dentro do `psql`:

```sql
SELECT version();
CREATE TABLE tarefas (id serial PRIMARY KEY, titulo text);
INSERT INTO tarefas (titulo) VALUES ('aprender Docker');
SELECT * FROM tarefas;
\q
```

Saída real do teste:

```text
PostgreSQL 19.0 (Debian 19.0-2.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
CREATE TABLE
INSERT 0 1
 id |     titulo
----+-----------------
  1 | aprender Docker
(1 row)
```

## Cena 7 — Parar, remover e os 3 erros comuns

```bash
docker stop pg-curso
docker start pg-curso
docker rm -f pg-curso
docker ps -a
```

No teste, `stop`/`start` funcionaram e o banco voltou a aceitar conexão em
segundos. Remover o container apaga os dados dele — gancho direto para o
episódio 4 (volumes). Nota técnica para não ensinar errado: da imagem
`postgres:18` em diante, o diretório de dados mudou e o volume declarado é
`/var/lib/postgresql` (antes era `/var/lib/postgresql/data`). No episódio 4,
montar o volume em `/var/lib/postgresql`, não no caminho antigo.

Erros comuns do episódio:
1. `permission denied` ao falar com o daemon no Linux → usuário fora do grupo
   `docker` (ou Docker Desktop parado no Windows/Mac).
2. Porta ocupada — reproduzido no teste subindo um segundo banco na mesma
   5433:

   ```text
   docker: Error response from daemon: failed to set up container networking:
   ... Bind for :::5433 failed: port is already allocated
   ```

   Correção: trocar o lado esquerdo do `-p` (ex.: 5434:5432).
3. Container sobe e morre na hora → `docker logs <nome>` mostra o motivo.
   No PostgreSQL, o clássico é esquecer o `POSTGRES_PASSWORD` — saída real:

   ```text
   Error: Database is uninitialized and superuser password is not specified.
          You must specify POSTGRES_PASSWORD to a non-empty value for the
   superuser.
   ```

## Cena 8 — Exercício e ponte

Exercício para o espectador: subir um segundo PostgreSQL chamado `pg-teste`
na porta 5434, conectar com `psql`, criar uma tabela e depois remover o
container — reparando que os dois bancos coexistem sem se enxergar.

Ponte: "a gente rodou a imagem dos outros. No próximo episódio, a gente
empacota a nossa API de tarefas do curso de Go com um Dockerfile."

## Prompt de foco para o Gemini Notebook

> Episódio 1 do Mini-Curso de Docker para Devs Backend. Mostre cada comando
> completo na tela antes de explicar, na ordem das cenas do arquivo de
> comandos: o problema, container vs VM, imagem vs container, hello-world,
> `docker images`/`ps`, a demo do PostgreSQL 19 flag a flag, logs, conexão
> com `psql`, stop/rm e os 3 erros comuns. Pelo menos 70% das telas com
> terminal/comando visível; nada de narrar conceito sem o comando na tela.
> Termine com o exercício do `pg-teste` e a ponte para o Dockerfile.

Formato Explicativo (não Curta), estilo Clássico, "Revisar notas para a
produção" ligado. Fontes selecionadas: plano do mini-curso, este arquivo e
as páginas oficiais listadas no plano.
