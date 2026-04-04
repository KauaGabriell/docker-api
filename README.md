# 🐳 docker-api

<p align="left">
  <img src="https://img.shields.io/badge/TypeScript-5.5.4-3178C6?style=flat&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-18-339933?style=flat&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-latest-2496ED?style=flat&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-latest-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Licença-ISC-yellow?style=flat" />
</p>

API REST desenvolvida com TypeScript e Node.js, containerizada com Docker e orquestrada via Docker Compose com banco de dados PostgreSQL.

---

## 📌 Sobre o Projeto

Este projeto é uma API de exemplo construída para demonstrar a configuração e execução de uma aplicação Node.js com TypeScript dentro de containers Docker. A stack inclui um container para a aplicação e outro para o banco de dados PostgreSQL, ambos orquestrados pelo Docker Compose. O objetivo central é praticar o fluxo de containerização de APIs backend, desde a escrita do `Dockerfile` até a definição dos serviços no `docker-compose.yml`.

---

## 🎯 Objetivo

Praticar a containerização de aplicações Node.js com TypeScript utilizando Docker e Docker Compose, incluindo a integração com um banco de dados PostgreSQL em ambiente isolado.

---

## 🚀 Tecnologias Utilizadas

| Tecnologia | Versão | Função |
|---|---|---|
| TypeScript | 5.5.4 | Linguagem principal com tipagem estática |
| Node.js | 18 (Alpine 3.20) | Runtime JavaScript para execução da API |
| tsx | 4.16.2 | Execução e watch de arquivos TypeScript em desenvolvimento |
| Docker | latest | Containerização da aplicação |
| Docker Compose | 3.9 | Orquestração dos serviços (API + banco de dados) |
| PostgreSQL | bitnami/postgresql:latest | Banco de dados relacional |

---

## 🧪 Conceitos Praticados

* **Docker**: Criação de `Dockerfile` multi-etapa, uso de imagem base `node:18-alpine3.20`, exposição de portas e definição de comando de inicialização
* **Docker Compose**: Declaração de múltiplos serviços, mapeamento de portas, variáveis de ambiente, volumes persistentes e dependência entre serviços (`depends_on`)
* **TypeScript**: Configuração do `tsconfig.json`, compilação com `tsc` e execução em modo watch com `tsx`
* **Node.js**: Estruturação de servidor HTTP e separação entre ambiente de desenvolvimento e produção

---

## ⚙️ Pré-requisitos

Antes de começar, certifique-se de ter instalado:

* Docker `>= 24.x` e Docker Compose `>= 2.x` — para execução via containers (recomendado)
* Node.js `>= 18.x` e npm — apenas para execução local sem Docker
* Git

---

## ▶️ Como Executar

### Opção 1 — Com Docker Compose (recomendado)

```bash
# 1. Clone o repositório
git clone https://github.com/KauaGabriell/docker-api.git
cd docker-api

# 2. Suba os containers (API + PostgreSQL)
docker compose up --build
```

A aplicação estará disponível em `http://localhost:3333`.
O banco de dados PostgreSQL estará acessível em `localhost:5432`.

### Opção 2 — Localmente (sem Docker)

```bash
# 1. Clone o repositório
git clone https://github.com/KauaGabriell/docker-api.git
cd docker-api

# 2. Instale as dependências
npm install

# 3. Configure as variáveis de ambiente do banco de dados conforme necessário

# 4. Inicie o ambiente de desenvolvimento
npm run dev
```

A aplicação estará disponível em `http://localhost:3333`.

---

## 📜 Scripts Disponíveis

| Script | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor em modo de desenvolvimento com hot-reload via `tsx watch` |
| `npm run build` | Compila o TypeScript para JavaScript na pasta `dist/` |
| `npm start` | Inicia o servidor a partir do build de produção (`dist/server.js`) |

---

## 📁 Estrutura de Pastas

```
docker-api/
├── src/
│   └── server.ts         # Ponto de entrada da aplicação
├── .dockerignore          # Arquivos ignorados pelo contexto de build do Docker
├── .gitignore             # Arquivos ignorados pelo Git
├── Dockerfile             # Definição da imagem Docker da aplicação
├── docker-compose.yml     # Orquestração dos serviços (API + PostgreSQL)
├── tsconfig.json          # Configuração do compilador TypeScript
└── package.json           # Dependências e scripts do projeto
```

---

## ⚠️ Observações

- As credenciais do PostgreSQL definidas no `docker-compose.yml` (`POSTGRES_USER: postgres`, `POSTGRES_PASSWORD: postgres`, `POSTGRES_DB: api`) são apenas para ambiente de desenvolvimento local. Não utilize essas credenciais em produção.
- O volume `database` é criado automaticamente pelo Docker Compose para persistir os dados do PostgreSQL entre reinicializações dos containers.
- A porta da aplicação (`3333`) é mapeada do container para o host via `docker-compose.yml`.

---

## 📝 Licença

Este projeto está sob a licença ISC. Consulte o arquivo `package.json` para mais detalhes.

---

Desenvolvido por [KauaGabriell](https://github.com/KauaGabriell)
