# Mini-Curso de Docker para Devs Backend

Comandos e código de todos os episódios do mini-curso gratuito do canal [@franklem_](https://www.youtube.com/@franklem_) no YouTube.

**Playlist completa:** https://www.youtube.com/playlist?list=PLJvLFXRtIFog

Docker sem teoria solta: tudo em cima de uma API backend real — a API de tarefas do
[Curso Completo de Go](https://github.com/franklinlem/curso-completo-go) — e do PostgreSQL,
preparando o terreno para o Curso Completo de PostgreSQL, o próximo da trilha do canal
(Rust → Go → Docker → PostgreSQL).

Versões-alvo: **Docker Engine 29.10.x** e **Docker Compose v5.8.x** (plugin, comando
`docker compose` com espaço). Laboratório em Linux, com notas para Docker Desktop no
Windows/Mac. Os comandos de cada episódio são testados antes da publicação do vídeo.

Cada pasta `episodio-XX` traz o arquivo `CODIGO.md` com todos os comandos mostrados no
vídeo, as saídas reais de cada um e os erros comuns do episódio. As pastas são criadas
conforme os episódios saem.

## Episódios

| # | Episódio | Vídeo | Código |
|---|----------|-------|--------|
| 1 | Por que Docker? Container, imagem e primeiros comandos | [assistir](https://www.youtube.com/watch?v=UatFbvZuKWc) | [episodio-01](episodio-01/) |
| 2 | Dockerfile na prática: empacotando a API em Go | [assistir](https://www.youtube.com/watch?v=dNesO1nUgkM) | [episodio-02](episodio-02/) |
| 3 | Docker Compose: API + PostgreSQL juntos | [assistir](https://www.youtube.com/watch?v=mZdEcamPRW4) | [episodio-03](episodio-03/) |
| 4 | Volumes e redes: onde os dados moram | [assistir](https://www.youtube.com/watch?v=zLRS8EIiIBE) | [episodio-04](episodio-04/) |
| 5 | Docker no dia a dia: depuração e limpeza | [assistir](https://www.youtube.com/watch?v=qVpx1RU3WNY) | [episodio-05](episodio-05/) |
| 6 | Stack pronta para deploy | [assistir](https://www.youtube.com/watch?v=ez-AKcy9aZw) | [episodio-06](episodio-06/) |

## Pré-requisitos

- Linux com Docker Engine instalado pelo repositório oficial (episódio 1 mostra a
  instalação), ou Docker Desktop no Windows/Mac.
- Noções de terminal. Go não é obrigatório: a API usada nas demos já vem pronta do
  curso de Go.

## Licença

MIT — veja [LICENSE](LICENSE).
