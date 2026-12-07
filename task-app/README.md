# Task App

Uma aplicação simples de lista de tarefas, criada para praticar Vue 3, TypeScript e Tailwind CSS.

## Funcionalidades

- Adicionar tarefas com validação para impedir títulos vazios.
- Marcar tarefas como concluídas.
- Remover tarefas.
- Filtrar a lista por todas, pendentes ou concluídas.
- Exibir o progresso das tarefas concluídas.
- Animar a entrada e a remoção de tarefas.

> As tarefas são mantidas somente na memória da aplicação. Ao recarregar a página, a lista é reiniciada.

## Tecnologias

- Vue 3 com Composition API e `<script setup>`
- TypeScript
- Tailwind CSS 4
- Vite

## Como executar

É necessário ter Node.js e npm instalados.

```sh
npm install
npm run dev
```

O Vite exibirá no terminal o endereço local para abrir no navegador.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento. |
| `npm run build` | Verifica os tipos TypeScript e gera a versão de produção. |
| `npm run preview` | Serve localmente a versão de produção gerada. |

## Estrutura principal

```text
src/
├── components/
│   ├── FilterButton.vue
│   ├── TaskForm.vue
│   └── TaskList.vue
├── App.vue
├── main.ts
├── style.css
└── types.ts
```

## Referência de estudo

O projeto acompanha conceitos apresentados no curso [Modern Vue.js Crash Course | with TypeScript + script setup + Composition API](https://www.youtube.com/watch?v=5oKpoqmUj64).
