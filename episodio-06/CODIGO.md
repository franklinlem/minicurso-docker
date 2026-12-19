# Mini-Curso de Docker — Episódio 6 (final): Stack pronta para deploy

Arquivo de comandos do episódio, para entrar como fonte no Gemini Notebook junto
com o plano do mini-curso e a documentação oficial.

**Testado em 19/12/2026 no frank-note** (Linux): Docker Engine **29.10.2**,
Docker Compose **v5.8.1**, stack dos episódios 3–5. Todas as saídas abaixo
são reais, capturadas nesse teste.

## Cena 1 — Do "funciona aqui" ao "pronto para produção"

A stack dos episódios anteriores roda. Produção pede cinco ajustes:
restart automático, banco sem porta pública, healthcheck também na API,
limite de memória e log com rotação. Nada de reescrever: é o mesmo
`compose.yaml` com as travas certas, num `compose.prod.yaml`.

## Cena 2 — O compose.prod.yaml completo

```yaml
services:
  api:
    build: ./api
    image: tarefas-api:1.0
    restart: unless-stopped
    ports:
      - "8081:8080"
    environment:
      PORT: "8080"
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8080/saude || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 3
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    mem_limit: 256m
    networks: [frontend, backend]

  db:
    image: postgres:19
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?defina POSTGRES_PASSWORD no .env}
      POSTGRES_DB: tarefas
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d tarefas"]
      interval: 5s
      timeout: 3s
      retries: 10
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    mem_limit: 512m
    networks: [backend]

volumes:
  pgdata:

networks:
  frontend:
  backend:
```

Ponto a ponto:
- **`restart: unless-stopped`** — container volta sozinho depois de reboot
  do servidor ou queda; só não volta se você parar na mão.
- **Banco sem `ports`** — no teste, o `ps` mostrou o db só com `5432/tcp`
  interno, sem porta pública. Quem acessa é a API, pela rede `backend`
  (episódio 4).
- **Healthcheck na API** — `wget` no `/saude`; no teste a API apareceu
  `Up (healthy)`. É o sinal que orquestrador e proxy usam para saber se
  podem mandar tráfego.
- **`mem_limit`** — API 256 MB, banco 512 MB: um vazamento derruba o
  container, não o servidor inteiro.
- **Log com rotação** — `max-size: 10m`, `max-file: 3`: no máximo 30 MB de
  log por container, sem encher o disco em silêncio.
- **`image: tarefas-api:1.0`** — tag versionada: deploy e rollback viram
  troca de tag, não rebuild no escuro. Nunca `latest` em produção.

## Cena 3 — Subindo e conferindo

```bash
docker compose -f compose.prod.yaml config --quiet   # valida sem subir
docker compose -f compose.prod.yaml up -d --build
docker compose -f compose.prod.yaml ps
curl http://localhost:8081/saude
# {"status":"ok"}
```

Saída real do `ps` no teste:

```text
NAME                     IMAGE             STATUS                    PORTS
curso-docker-ep6-api-1   tarefas-api:1.0   Up 12 seconds (healthy)   0.0.0.0:8081->8080/tcp
curso-docker-ep6-db-1    postgres:19       Up 18 seconds (healthy)   5432/tcp
```

## Cena 4 — Segredos e variáveis

Senha de banco nunca no compose nem no Git: `.env` fora do repositório
(episódio 3), `.env.example` versionado como modelo. Em plataforma de
deploy, o mesmo papel é das variáveis de ambiente do painel — o compose
não muda, só a origem do valor.

## Cena 5 — O caminho do deploy (Coolify)

Com a stack nesse formato, deploy vira rotina:
1. Código no GitHub, com `Dockerfile` e `compose.prod.yaml` no repositório.
2. No Coolify: novo recurso a partir do repositório, apontando para o
   compose de produção.
3. Variáveis de ambiente no painel (a senha do banco, a porta).
4. Domínio + HTTPS automático via Traefik, que o Coolify já gerencia.
5. Deploy a cada push ou manual pelo painel; rollback trocando a tag da
   imagem.

É exatamente assim que os serviços reais deste canal rodam — a stack do
mini-curso já nasce no formato que a plataforma espera.

## Cena 6 — Checklist final do mini-curso

- [ ] Imagem pequena, multi-stage, sem root (ep. 2)
- [ ] Compose com healthcheck e `depends_on` por condição (ep. 3)
- [ ] Volume nomeado no caminho certo da imagem (ep. 4)
- [ ] Banco sem porta pública, rede isolada (ep. 4/6)
- [ ] `restart: unless-stopped` (ep. 6)
- [ ] Limite de memória e log com rotação (ep. 6)
- [ ] Segredos fora do Git, `.env.example` versionado (ep. 3/6)
- [ ] Tag de imagem versionada, nunca `latest` (ep. 6)
- [ ] Backup testado, não só configurado (ep. 4/5)

## Cena 7 — Erros comuns

1. Deploy com o compose de desenvolvimento (porta do banco aberta, sem
   restart, sem limite).
2. `latest` em produção — o próximo pull pode trazer outra versão sem
   você perceber.
3. Segredo commitado no Git "só dessa vez".
4. Sem rotação de log: o disco enche meses depois, longe da causa.
5. Backup nunca restaurado — backup que não foi testado é esperança.

## Cena 8 — Encerramento e ponte

Recap da trilha: container e imagem (1), Dockerfile enxuto (2), Compose
(3), volumes e redes (4), depuração e limpeza (5), deploy (6). A API de
tarefas do curso de Go agora roda empacotada, persistente e pronta para
produção — mas ainda guarda os dados em memória. Ponte: "no próximo curso,
PostgreSQL completo: a API passa a gravar de verdade no banco que a gente
aprendeu a subir aqui."

## Prompt de foco para o Gemini Notebook

> Episódio 6, final do Mini-Curso de Docker para Devs Backend. Mostre o
> compose.prod.yaml completo na tela, explicando cada trava de produção:
> restart unless-stopped, banco sem porta pública na rede backend,
> healthcheck da API com wget, mem_limit, rotação de log, tag de imagem
> versionada e segredos fora do Git. Mostre o `ps` real com os dois
> serviços healthy e o banco só com porta interna. Depois o caminho do
> deploy no Coolify em 5 passos e o checklist final do mini-curso. Pelo
> menos 70% das telas com código/terminal visível. Encerre recapitulando
> os 6 episódios e com a ponte para o curso de PostgreSQL.

Formato Explicativo (não Curta), estilo Clássico, "Revisar notas para a
produção" ligado. Fontes selecionadas: plano do mini-curso, este arquivo e
as páginas oficiais listadas no plano.
