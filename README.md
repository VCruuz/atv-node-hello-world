# hello-world-node

Aplicação simples em Node.js que retorna um Hello World.

## Rodando localmente

```
npm start
```

Acesse http://localhost:3000

## Rodando com Docker

```
docker build -t hello-world-node .
docker run -p 3000:3000 hello-world-node
```

## Deploy

A cada push na branch `main`, o GitHub Actions testa a aplicação, gera a imagem Docker e publica no GitHub Container Registry (`ghcr.io`).
