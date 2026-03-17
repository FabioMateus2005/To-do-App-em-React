# To-Do App (React + Vite)

Aplicação simples de lista de tarefas feita com **React** e **Vite**.

## Funcionalidades

- **Adicionar tarefas** digitando no campo e clicando em **Adicionar**
- **Remover tarefas** com o botão ❌

## Tecnologias

- **React**
- **Vite**
- **ESLint**

## Como rodar o projeto

### Pré-requisitos

- **Node.js** (recomendado: versão LTS)

### Passo a passo

1) Entre na pasta do projeto:

```bash
cd todo-react
```

2) Instale as dependências:

```bash
npm install
```

3) Rode em modo desenvolvimento:

```bash
npm run dev
```

Depois, abra o endereço que o Vite mostrar no terminal (geralmente `http://localhost:5173`).

## Scripts disponíveis

- **`npm run dev`**: inicia o servidor de desenvolvimento
- **`npm run build`**: gera a build de produção
- **`npm run preview`**: serve a build localmente para pré-visualização
- **`npm run lint`**: roda o ESLint no projeto

## Estrutura (principal)

- **`src/App.jsx`**: componente principal (estado e renderização das tarefas)

## Próximas melhorias (ideias)

- Marcar tarefa como **concluída**
- Persistir tarefas no **localStorage**
- Editar tarefa e adicionar filtros (todas / ativas / concluídas)
