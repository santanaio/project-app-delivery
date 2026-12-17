<p align="center">
  <img src="https://cdn.simpleicons.org/react/8B5CF6" width="96" alt="App de Delivery">
</p>

<h1 align="center">App de Delivery</h1>

<p align="center">

![linguagem](https://img.shields.io/badge/linguagem-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![stack](https://img.shields.io/badge/stack-React-087EA4?logo=react&logoColor=white)
![stack](https://img.shields.io/badge/stack-Express-000000?logo=express&logoColor=white)
![stack](https://img.shields.io/badge/stack-Sequelize-52B0E7?logo=sequelize&logoColor=white)
![stack](https://img.shields.io/badge/stack-MySQL-4479A1?logo=mysql&logoColor=white)
![status](https://img.shields.io/badge/status-concluído-2EA44F)

</p>

> Plataforma full stack de delivery de bebidas, com áreas para cliente, vendedor e administrador.

> [!NOTE]
> Projeto desenvolvido durante o curso de Desenvolvimento Web da [Trybe](https://www.betrybe.com/). Veja todos os projetos do curso em [trybe-learning](https://github.com/antonioclp/trybe-learning).

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Front-end | React 17, React Router |
| Back-end | Node.js, Express, Sequelize, JWT |
| Banco de dados | MySQL 8 |

## Estrutura

| Diretório | Descrição |
| --- | --- |
| `front-end/` | Aplicação React |
| `back-end/` | API REST em Express + Sequelize |

## Rotas da API

### Usuários

| Método | Rota | Descrição |
| --- | --- | --- |
| POST | `/login` | Autentica um usuário |
| POST | `/register` | Cadastra um usuário |
| POST | `/users` | Busca um usuário existente |
| GET | `/users/:id` | Busca um usuário pelo id |
| POST | `/validateUsers` | Valida o token de um usuário |

### Produtos e vendas

| Método | Rota | Descrição |
| --- | --- | --- |
| GET | `/products` | Lista os produtos |
| POST | `/products` | Cadastra um produto |
| GET | `/sales` | Lista as vendas |
| POST | `/sales` | Registra uma venda |
| POST | `/customer/orders` | Cria um pedido do cliente |
| GET | `/customer/orders/:id` | Busca um pedido do cliente |

## Requisitos

- Node.js 16 ou superior
- Docker e Docker Compose (MySQL)

## Como executar

```bash
git clone https://github.com/antonioclp/project-app-delivery.git
cd project-app-delivery
```

Back-end:

```bash
cd back-end
docker compose up -d
npm install
npm run db:reset
npm run dev
```

Front-end, em outro terminal:

```bash
cd front-end
npm install
npm start
```

## Autoria

Projeto desenvolvido em equipe:

- [Antonio Santana](https://github.com/antonioclp)
- [Francesco Oviedo](https://github.com/francescooviedo)
- [Juan Pablo](https://github.com/TheKibe)
- [Pedro Jorge](https://github.com/PedroJoMa)
- [Jonathan Verdeli](https://github.com/verdeli)
