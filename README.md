# Template Vue + shadcn/ui

Um template limpo e essencial para projetos Vue.js com shadcn/ui, contendo apenas os componentes mais utilizados.

## 🚀 Componentes Incluídos

Este template inclui apenas os componentes essenciais do shadcn/ui:

- **Button** - Botões com diferentes variantes
- **Input** - Campos de entrada de texto
- **Label** - Rótulos para formulários
- **Textarea** - Área de texto multilinha
- **Card** - Cartões com header, content, footer
- **Badge** - Etiquetas e badges
- **Separator** - Separadores visuais
- **Dialog** - Modais e diálogos
- **Checkbox** - Caixas de seleção
- **Switch** - Interruptores toggle
- **Progress** - Barras de progresso

## 📦 Instalação

1. Clone este repositório
2. Instale as dependências:

```bash
npm install
```

3. Execute o projeto:

```bash
npm run dev
```

## 🎨 Adicionando Mais Componentes

Para adicionar outros componentes do shadcn/ui, use o comando:

```bash
npx shadcn-vue@latest add [component-name]
```

Exemplos:

```bash
npx shadcn-vue@latest add alert
npx shadcn-vue@latest add avatar
npx shadcn-vue@latest add table
npx shadcn-vue@latest add tabs
```

## 🛠️ Tecnologias

- **Vue 3** - Framework JavaScript
- **Vite** - Build tool
- **Tailwind CSS** - Framework CSS
- **shadcn/ui** - Biblioteca de componentes
- **Radix Vue** - Primitivos acessíveis

## 📁 Estrutura do Projeto

```
src/
├── components/
│   └── ui/           # Componentes shadcn/ui essenciais
├── assets/           # Recursos estáticos
├── lib/              # Utilitários
├── App.vue           # Componente principal
└── main.js           # Ponto de entrada
```

## 🎯 Próximos Passos

1. Personalize o tema no `tailwind.config.js`
2. Adicione os componentes que precisar
3. Configure seu roteamento
4. Implemente suas funcionalidades

## 📝 Licença

MIT License - veja o arquivo LICENSE para detalhes.
