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
