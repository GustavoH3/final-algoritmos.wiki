# Trabalho Final AEP II

## Descrição do Projeto
Criar um sistema para gestão de transporte de carga, envolvendo o controle de clientes, motoristas, produtos e viagens. O sistema deverá permitir o cadastro e a gestão desses elementos, incluindo informações sobre carga transportada e a relação entre clientes e motoristas. A organização em classes e a hierarquia de herança devem ser planejadas pelos alunos, que devem aplicar os conceitos de **encapsulamento**, **herança**, **polimorfismo** e **abstração**.

---

## Estrutura Inicial
Ao iniciar, o sistema deve apresentar os seguintes menus:

1. **Gerenciar Cliente**
2. **Gerenciar Motorista**
3. **Gerenciar Produto**
4. **Gerenciar Viagens**

---

## Funcionalidades por Menu

### Menu Gerenciar Cliente/Motorista/Produto
Cada menu deve conter o seguinte submenu:
- **Listar Entidades**
- **Cadastrar Entidade**
- **Editar Entidade**
- **Remover Entidade**

#### Edição de Entidades
- Apresentar as opções:
  - **Buscar Entidade por ID**
  - **Buscar Entidade por Nome**
- Exibir o cadastro da primeira ocorrência encontrada ou uma mensagem de erro caso não encontre nenhuma entidade.
- A edição de uma entidade deve ser idêntica ao cadastro, sempre sobrescrevendo as informações da entidade.

---

### Menu Gerenciar Viagens
Este menu deve conter as seguintes opções:
- **Iniciar Viagem (Cadastrar uma viagem)**
- **Finalizar Viagem (Editar uma viagem com status Finalizada)**

#### Regras para Operações
- Ambas as operações devem exibir a lista de viagens e solicitar o **ID** ou a **Descrição** da viagem para proceder com a operação.

---

## Estrutura das Entidades

### Cliente
- **ID** (gerenciado pelo sistema)
- **Nome**
- **CPF**
- **Cidade**

### Motorista
- **ID** (gerenciado pelo sistema)
- **Nome**
- **CPF**
- **CNH**
- **Cidade**

### Produto
- **ID** (gerenciado pelo sistema)
- **Nome**
- **Quantidade**

### Viagem
- **Descrição**
- **Cidade Origem**
- **Cidade Destino**
- **Lista de Produtos**
- **Motorista**
- **Cliente**
- **Status** [Iniciada, Finalizada]

---

## Regras de Negócio

1. Para **iniciar uma viagem**, o usuário deve informar:
   - Uma **descrição**
   - Um **motorista**
   - Um **cliente**
   - **Ao menos um produto**

2. Um **motorista** só pode assumir uma viagem por vez.
   - Não é permitido iniciar uma nova viagem para um motorista que já esteja em uma viagem com status "Iniciada".

---

## Entrega
Enviar a relação de alunos por grupo para o email: **angelocavallet@unochapeco.edu.br** com o assunto:  
**“Grupo de trabalho final AEP II”**
