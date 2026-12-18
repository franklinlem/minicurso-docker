# Mini-Curso de Docker — Episódio 2: Dockerfile na prática, empacotando a API em Go

Arquivo de comandos do episódio, para entrar como fonte no Gemini Notebook junto
com o plano do mini-curso e a documentação oficial.

**Testado em 18/12/2026 no frank-note** (Linux): Docker Engine **29.10.2**,
imagem base `golang:1.27-alpine` no estágio de build e `alpine:3.22` no
estágio final. Todas as saídas abaixo são reais, capturadas nesse teste; IDs e
tempos variam a cada execução. O projeto empacotado é a API de tarefas do
episódio 17 do Curso Completo de Go
(https://github.com/franklinlem/curso-completo-go).

## Cena 1 — O problema: rodar a imagem dos outros não basta

No episódio 1 rodamos `hello-world` e `postgres:19`, imagens prontas. Agora a
imagem é nossa: o Dockerfile é a receita que transforma o código da API numa
imagem que qualquer máquina roda igual.

## Cena 2 — O Dockerfile ingênuo (e o tamanho dele)

Primeiro, o jeito errado — um estágio só, com o compilador dentro da imagem
final:

```dockerfile
FROM golang:1.27-alpine
WORKDIR /app
COPY . .
RUN go build -o /api ./cmd/api
CMD ["/api"]
```

```bash
docker build -f Dockerfile.ingenuo -t tarefas-api:ingenua .
docker images tarefas-api
```

Saída real do teste:

```text
IMAGE                 ID             DISK USAGE   CONTENT SIZE   EXTRA
tarefas-api:1.0       989fd83abd40       30.6MB         10.2MB
tarefas-api:ingenua   16ced6b1a362        535MB          108MB
```

535 MB para entregar um binário de ~11 MB: o compilador, o cache de módulos e
o código-fonte vão junto para produção sem necessidade. É isso que o
multi-stage resolve.

## Cena 3 — O Dockerfile certo, linha a linha

```dockerfile
# Build em dois estágios: compila com o Go completo e
# entrega só o binário numa imagem mínima.
FROM golang:1.27-alpine AS build
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# CGO desligado = binário estático, roda em qualquer Linux.
RUN CGO_ENABLED=0 go build -o /api ./cmd/api

FROM alpine:3.22
RUN adduser -D app
USER app
COPY --from=build /api /api
EXPOSE 8080
CMD ["/api"]
```

Explicar na tela, instrução a instrução:
- `FROM ... AS build` abre o estágio de compilação e dá nome a ele;
- `WORKDIR` define a pasta de trabalho (cria se não existir);
- `COPY go.mod go.sum ./` + `RUN go mod download` **antes** do código: camada
  de dependências separada, reaproveitada no cache (Cena 5);
- `COPY . .` traz o código-fonte (o contexto de build — Cena 6);
- `CGO_ENABLED=0` gera binário estático, sem depender de biblioteca do sistema;
- o segundo `FROM alpine:3.22` começa uma imagem nova e limpa — nada do
  estágio de build vem junto, exceto o que o `COPY --from=build` trouxer;
- `adduser -D app` + `USER app`: o processo roda sem root dentro do container;
- `EXPOSE 8080` documenta a porta (quem publica é o `-p` do `docker run`);
- `CMD ["/api"]` é o comando padrão ao subir o container.

## Cena 4 — Build, run e conferência

```bash
docker build -t tarefas-api:1.0 .
docker images tarefas-api
docker run -d --name api-curso -p 8081:8080 tarefas-api:1.0
curl http://localhost:8081/saude
docker exec api-curso id
docker ps --filter name=api-curso
```

Saídas reais do teste:

```text
$ curl http://localhost:8081/saude
{"status":"ok"}

$ docker exec api-curso id
uid=1000(app) gid=1000(app) groups=1000(app)

$ docker ps --filter name=api-curso
CONTAINER ID   IMAGE             COMMAND   CREATED         STATUS         PORTS                                         NAMES
1d15f6ea7186   tarefas-api:1.0   "/api"    3 seconds ago   Up 2 seconds   0.0.0.0:8081->8080/tcp, [::]:8081->8080/tcp   api-curso
```

Imagem final: **30,6 MB em disco (10,2 MB de conteúdo)** contra os 535 MB da
ingênua. `docker history tarefas-api:1.0` mostra de onde vem cada pedaço:
Alpine 8,97 MB + binário 11,3 MB + usuário 41 kB.

## Cena 5 — Cache de camadas: por que a ordem importa

Alterar uma linha do código e reconstruir:

```bash
docker build -t tarefas-api:1.0 .
```

No teste, as camadas de dependências vieram do cache (`CACHED` no
`go mod download`) e só a compilação rodou de novo. Se o `COPY . .` viesse
antes do `go mod download`, qualquer alteração no código invalidaria a camada
das dependências e baixaria tudo outra vez. Regra: o que muda pouco vai
primeiro no Dockerfile.

## Cena 6 — .dockerignore: o contexto de build

Tudo que está na pasta vai para o daemon como contexto, mesmo o que o
Dockerfile nunca copia. Teste real: um arquivo de 20 MB na pasta fez o
contexto pular para **20,01 MB**; com um `.dockerignore` simples, caiu para
**516 B**:

```text
# .dockerignore
lixo.bin
*.md
.git
```

Na prática: `.git`, arquivos de teste, binários locais e segredos fora do
contexto — build mais rápido e nada sensível vazando para dentro da imagem.

## Cena 7 — CMD vs ENTRYPOINT

`CMD` é o comando **padrão**, substituível na linha de comando — teste real:

```bash
docker run --rm tarefas-api:1.0 echo "CMD substituido"
# saída: CMD substituido
```

`ENTRYPOINT` é o executável **fixo**: o que vier depois do nome da imagem
vira argumento dele. Para a nossa API, `CMD` basta; `ENTRYPOINT` faz sentido
quando a imagem é uma ferramenta (ex.: `ENTRYPOINT ["psql"]`). Forma exec
(`["/api"]`, com colchetes) sempre: sem shell no meio, o processo recebe os
sinais (SIGTERM) direto — é o que permite o desligamento gracioso da API.

## Cena 8 — Erros comuns, exercício e ponte

Erros comuns do episódio:
1. Imagem gigante → estágio único com compilador dentro; multi-stage resolve
   (535 MB → 30,6 MB no teste).
2. Build lento a cada alteração → `COPY . .` antes das dependências, cache
   invalidado sempre; dependências primeiro.
3. Rodar como root → esquecer o `USER`; conferir com `docker exec <nome> id`.
4. Segredo dentro da imagem → senha/chave copiada no `COPY . .` fica no
   histórico das camadas para sempre; segredo entra por variável de ambiente
   na hora de rodar (episódio 6 retoma).

Exercício para o espectador: trocar a tag da imagem para `tarefas-api:1.1`,
reconstruir e conferir com `docker history` o que mudou; depois rodar com
`docker run --rm tarefas-api:1.1 echo oi` e explicar por que a API não subiu.

Ponte: "a API está empacotada, mas ela ainda guarda as tarefas na memória e o
banco do episódio 1 está solto. No próximo episódio, o Docker Compose sobe os
dois juntos com um comando só."

## Prompt de foco para o Gemini Notebook

> Episódio 2 do Mini-Curso de Docker para Devs Backend. Mostre o Dockerfile
> completo na tela e explique instrução a instrução, na ordem das cenas do
> arquivo de comandos: o Dockerfile ingênuo e os 535 MB, o multi-stage linha
> a linha, build e run com o `curl /saude`, cache de camadas, .dockerignore,
> CMD vs ENTRYPOINT e os 4 erros comuns. Pelo menos 70% das telas com
> código/terminal visível; nada de narrar conceito sem o Dockerfile ou o
> comando na tela. Termine com o exercício da tag 1.1 e a ponte para o
> Docker Compose.

Formato Explicativo (não Curta), estilo Clássico, "Revisar notas para a
produção" ligado. Fontes selecionadas: plano do mini-curso, este arquivo e
as páginas oficiais listadas no plano.
