# Sistema de Gestão de Usuários com Node.js, Sequelize e Handlebars

Este projeto é um sistema web completo desenvolvido em **Node.js**, que conecta uma aplicação web a um banco de dados **MySQL** utilizando o ORM **Sequelize**. A aplicação implementa operações CRUD (Create, Read, Update, Delete) para **Usuários** e seus **Endereços**, utilizando **Handlebars** como motor de templates para renderização das páginas HTML.

---

## Funcionalidades

- Cadastro, listagem, edição e exclusão de usuários.
- Cada usuário pode possuir múltiplos endereços relacionados.
- Validação básica dos dados nos formulários.
- Renderização dinâmica das páginas com Handlebars.
- Listagem dos usuários ordenada por data de criação (mais recentes primeiro).
- Interface simples e intuitiva para gerenciar usuários e seus endereços.

---

## Tecnologias Utilizadas

- **Node.js** - ambiente de execução JavaScript no servidor.
- **Express.js** - framework web para criação do servidor e rotas.
- **Sequelize** - ORM para manipulação do banco MySQL de forma simplificada.
- **MySQL** - banco de dados relacional.
- **Handlebars** - motor de templates para gerar HTML dinâmico.
- **JavaScript ES6+**

---

## Como Rodar o Projeto

### Pré-requisitos

- Node.js instalado ([download aqui](https://nodejs.org/))
- MySQL instalado e rodando
- Banco de dados criado para o projeto (exemplo: `project_db`)

### Passos para executar

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/project-sequelize.git
cd project-sequelize
```

2. Instale as dependências:
```bash
npm install
```

3. Configure a conexão com seu banco MySQL em db/conn.js:
```bash
const Sequelize = require('sequelize');

const sequelize = new Sequelize('nome_do_banco', 'usuario', 'senha', {
  host: 'localhost',
  dialect: 'mysql',
  logging: false,
});

module.exports = sequelize;
```

4. Inicie o servidor:
```bash
npm start
```

5. Abra seu navegador e acesse:
```bash
http://localhost:3000
```

## Uso do Sistema

- Na página inicial, veja a lista de usuários cadastrados.

- Clique em "Adicionar Usuário" para criar um novo usuário.

- Acesse a página de detalhes do usuário para visualizar seus endereços.

- Edite informações do usuário ou adicione/remova endereços na página de edição.

- Exclua usuários e endereços conforme necessário.

## Melhorias Futuras

- Autenticação e autorização de usuários.

- Paginação na listagem de usuários.

- Validação mais robusta e feedback para o usuário.

- Interface responsiva para dispositivos móveis.

- Uso de Docker para facilitar o ambiente de desenvolvimento.


## Contribuição

Contribuições são bem-vindas! Para contribuir:

- Fork este repositório.

- Crie uma branch para sua feature (git checkout -b minha-feature).

- Faça commit das suas alterações (git commit -m 'Minha feature').

- Faça push para a branch (git push origin minha-feature).

- Abra um Pull Request.
