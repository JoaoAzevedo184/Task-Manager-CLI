# 📝 Task Manager CLI

Uma interface de linha de comando (CLI) para gerenciamento de tarefas pessoais, desenvolvida para exercitar os fundamentos de **TypeScript**, tipagem estática e validação de dados em tempo de execução.

## 🚀 Tecnologias Utilizadas

- **TypeScript**: Linguagem principal para tipagem estática e segurança de código.
- **Commander.js**: Framework para criação de comandos e argumentos na CLI.
- **Zod**: Validação de esquemas e garantia de integridade dos dados (Runtime type safety).
- **Chalk**: Estilização e cores no terminal para melhor experiência do usuário (UX).
- **fs-extra**: Manipulação simplificada de arquivos JSON para persistência de dados.
- **ts-node**: Execução direta de arquivos TypeScript durante o desenvolvimento.

## 📋 Funcionalidades

- [ ] **Adicionar Tarefas**: Criação de tarefas com título, prioridade e data de vencimento.
- [ ] **Listagem**: Visualização formatada com cores baseadas no status e prioridade.
- [ ] **Persistência**: Salvamento automático em um arquivo `tasks.json` local.
- [ ] **Validação**: Garantia de que nenhuma tarefa seja criada com dados inválidos via Zod.
- [ ] **Marcar como Concluída**: (Próximo passo) Alterar o status de uma tarefa via ID.
- [ ] **Remoção**: (Próximo passo) Excluir tarefas do registro.

## 📂 Estrutura do Projeto

```text
src/
├── commands/     # Definição das ações da CLI (add, list, etc)
├── core/         # Lógica de negócio e regras da aplicação
├── infra/        # Persistência de dados (leitura/escrita de arquivos)
├── schemas/      # Definições de esquemas Zod
├── types/        # Interfaces e Types globais do TypeScript
└── index.ts      # Ponto de entrada da aplicação

```

## ⚙️ Instalação e Execução

### Pré-requisitos

* Node.js instalado (versão 16 ou superior)
* NPM ou Yarn

### Passo a Passo

1. **Clone o repositório:**
```bash
git clone [https://github.com/seu-usuario/task-manager-cli.git](https://github.com/seu-usuario/task-manager-cli.git)
cd task-manager-cli

```


2. **Instale as dependências:**
```bash
npm install

```


3. **Execute o projeto via ts-node:**
```bash
# Adicionar uma tarefa
npx ts-node src/index.ts add "Estudar TypeScript" --priority high

# Listar tarefas
npx ts-node src/index.ts list

```



## 🛠️ Aprendizados (Foco em TypeScript)

Este projeto foi construído focando em:

1. **Interfaces vs Types**: Quando usar cada um na definição de modelos.
2. **Generic Promises**: Tipagem de funções assíncronas no acesso ao sistema de arquivos.
3. **Zod Inference**: Como extrair tipos do TypeScript a partir de esquemas de validação, evitando duplicidade de código (DRY - Don't Repeat Yourself).

---

Desenvolvido por [Seu Nome] - Estudante de Sistemas de Informação.