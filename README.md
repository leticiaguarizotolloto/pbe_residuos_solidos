# Monitoramento de Resíduos Sólidos

## Sobre o projeto

Projeto desenvolvido como atividade prática da disciplina de Programação Back-End (PBE).

O sistema tem como objetivo auxiliar a Prefeitura de Amparo no monitoramento de pontos de descarte irregular de resíduos sólidos, permitindo registrar e gerenciar locais onde foram identificados descartes de lixo, entulho e resíduos eletrônicos.

A aplicação permite o gerenciamento de ocorrências e usuários, facilitando a organização e o acompanhamento das informações.

## Tecnologias utilizadas

- Node.js
- Express
- JavaScript
- MySQL
- Thunder Client

## Funcionalidades

### Ocorrências
- Cadastro de ocorrências de descarte irregular.
- Listagem de ocorrências cadastradas.
- Atualização de ocorrências.
- Exclusão de ocorrências.
- Consulta de informações dos registros.
- Resumo das ocorrências.

### Usuários
- Cadastro de usuários.
- Listagem de usuários.
- Atualização de usuários.
- Exclusão de usuários.
- Login de usuários.

## Estrutura do projeto

```text
pbe_residuos_solidos/
│
├── db/
│   └── script.sql
│
├── docs/
│   ├── atualizar_ocorrencia.png
│   ├── atualizar_usuario.png
│   ├── cadastrar_ocorrencia.png
│   ├── cadastrar_usuarios.png
│   ├── diagrama.png
│   ├── excluir_ocorrencia.png
│   ├── excluir_usuario.png
│   ├── listar_ocorrencia.png
│   ├── listar_usuarios.png
│   ├── login_usuario.png
│   └── resumo.png
│
├── src/
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## Modelo Entidade-Relacionamento

Diagrama utilizado para representar a estrutura e o relacionamento das entidades do banco de dados.

![Diagrama do banco de dados](./docs/diagrama.png)

## Prints da aplicação

### Cadastro de ocorrência

![Cadastro de ocorrência](./docs/cadastrar_ocorrencia.png)

### Listagem de ocorrências

![Listagem de ocorrências](./docs/listar_ocorrencia.png)

### Atualização de ocorrência

![Atualização de ocorrência](./docs/atualizar_ocorrencia.png)

### Exclusão de ocorrência

![Exclusão de ocorrência](./docs/excluir_ocorrencia.png)

### Resumo das ocorrências

![Resumo](./docs/resumo.png)

### Cadastro de usuário

![Cadastro de usuário](./docs/cadastrar_usuarios.png)

### Listagem de usuários

![Listagem de usuários](./docs/listar_usuarios.png)

### Atualização de usuário

![Atualização de usuário](./docs/atualizar_usuario.png)

### Exclusão de usuário

![Exclusão de usuário](./docs/excluir_usuario.png)

### Login de usuário

![Login de usuário](./docs/login_usuario.png)

## Banco de dados

O projeto utiliza o MySQL para armazenar as informações das ocorrências e dos usuários.

O script de criação e configuração do banco de dados está disponível na pasta `db`, no arquivo `script.sql`.

## Como executar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/leticiaguarizotolloto/pbe_residuos_solidos.git
```

2. Acesse a pasta do projeto:

```bash
cd pbe_residuos_solidos
```

3. Instale as dependências:

```bash
npm install
```

4. Execute o script SQL no MySQL para criar o banco de dados.

5. Inicie o servidor:

```bash
npm start
```
