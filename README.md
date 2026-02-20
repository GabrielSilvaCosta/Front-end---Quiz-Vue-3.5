# Frontend Quiz

Landing page de seleção de assunto para um quiz de front-end, desenvolvida com **Vue 3** e **Vite**.

## O que fizemos com Vue 3

- **Projeto Vue 3 atualizado** – Uso de Vue 3.5 com Composition API (`<script setup>`), sem Options API.
- **Vite 6** – Build e dev server com Vite; HMR e builds rápidos.
- **Componentes reutilizáveis** – Tela principal (`QuizScreen`) e ícones em componentes Vue (`.vue`).
- **Estado reativo** – `ref(false)` no `App.vue` para o tema (light/dark) e `v-model:dark-mode` para comunicação pai ↔ filho.
- **Eventos** – `defineEmits(['update:darkMode', 'select'])` para alternar tema e seleção de assunto.
- **Renderização dinâmica** – `v-for` nos cards de assunto e `<component :is="...">` para ícones e ícone do tema (sol/lua).
- **CSS escopado e variáveis** – `scoped` nos estilos e variáveis CSS (ex.: `--bg`, `--card`) para temas e responsividade.
- **Acessibilidade** – `aria-label`, `aria-hidden` e foco visível nos botões onde faz sentido.

## Funcionalidades

- **Tema claro/escuro** – Botão no canto superior direito alterna entre Light e Dark; cores e transição definidas no CSS.
- **Quatro assuntos** – Cards clicáveis para HTML, CSS, JavaScript e Accessibility, cada um com ícone e label.
- **Layout responsivo** – Grid em telas grandes; conteúdo empilhado e centralizado em telas menores.
- **Design alinhado ao Figma** – Cores, tipografia (Inter, Inria Serif, Inria Sans) e estrutura baseadas no layout do design.

## Tecnologias

- [Vue 3](https://vuejs.org/)
- [Vite](https://vitejs.dev/)
- [@vitejs/plugin-vue](https://github.com/vitejs/vite-plugin-vue)

## Como rodar

```bash
# Instalar dependências
npm install

# Desenvolvimento (com hot reload)
npm run dev

# Build para produção
npm run build

# Preview do build
npm run preview
```

## Estrutura do projeto

```
├── index.html
├── package.json
├── vite.config.js
├── public/
│   └── favicon.svg
└── src/
    ├── main.js           # Entrada da app Vue
    ├── App.vue            # Raiz: estado do tema e QuizScreen
    └── components/
        ├── QuizScreen.vue # Tela principal (hero + cards + header)
        └── icons/
            ├── IconHtml.vue
            ├── IconCss.vue
            ├── IconJs.vue
            ├── IconAccessibility.vue
            ├── IconSun.vue
            └── IconMoon.vue
```

## Próximos passos sugeridos

- Conectar o evento `@select` do `QuizScreen` a uma rota ou tela de perguntas do quiz.
- Persistir a preferência de tema (ex.: `localStorage`) e aplicar na inicialização.
- Adicionar Vue Router para navegação entre landing e quiz.
