# EvoluServices Developer

Documentação técnica da EvoluServices, construída com [Docusaurus 3](https://docusaurus.io/).

## Requisitos

- Node.js 24 LTS
- npm 11 ou superior

Com o NVM instalado, use a versão definida em `.nvmrc`:

```bash
nvm install
nvm use
```

## Instalação

```bash
npm install
```

## Desenvolvimento local

```bash
npm start
```

O site será iniciado em `http://localhost:3000/evoluservices-developer/` com atualização automática durante o desenvolvimento.

## Build de produção

```bash
npm run build
```

Os arquivos estáticos serão gerados no diretório `build`.

Para validar o resultado localmente:

```bash
npm run serve
```

## Publicação no GitHub Pages

Usando SSH:

```bash
USE_SSH=true npm run deploy
```

Usando HTTPS:

```bash
GIT_USER=<usuario-do-github> npm run deploy
```

O comando gera o site e publica os arquivos na branch `gh-pages`.
