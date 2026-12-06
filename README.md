# Estrela Grill Churrascaria

Site institucional de página única da Estrela Grill Churrascaria, em Bacaxá, Saquarema (RJ). Apresenta a casa, os cortes, o rodízio, horários e endereço, e direciona a reserva para o WhatsApp.

## Seções do site

A página é composta por componentes React, renderizados em `src/App.jsx`:

- **Intro** e **Header** com navegação por âncoras (Início, A casa, Cortes, Rodízio, Visita)
- **Hero** e **Faixa** (letreiro com os destaques do cardápio)
- **Casa**, **Cortes** e **Rodízio**
- **Visita**: horários, endereço e mapa incorporado
- **Rodapé** e botão fixo de WhatsApp

Textos, horários, endereço e links (Instagram, Linktree, WhatsApp, mapa) ficam centralizados em [`src/data.js`](src/data.js).

## Tecnologias

- [React](https://react.dev/) 19 e [Vite](https://vite.dev/)
- [Motion](https://motion.dev/) para animações (com `reducedMotion="user"`)
- [Lenis](https://lenis.darkroom.engineering/) para rolagem suave
- [lucide-react](https://lucide.dev/) para ícones
- Fontes Cormorant Garamond e Outfit (Google Fonts)

## Como executar

Requer Node.js e npm.

```bash
npm install
npm run dev
```

Scripts disponíveis em `package.json`:

| Comando | Descrição |
|---|---|
| `npm run dev` | Servidor de desenvolvimento do Vite |
| `npm run build` | Build de produção (pasta `dist/`) |
| `npm run preview` | Pré-visualização do build |

## Estrutura

```text
.
├── index.html          # Documento base (lang pt-BR, metadados)
├── public/             # Logo, favicon, fotos e vídeos
└── src/
    ├── App.jsx         # Composição da página
    ├── data.js         # Conteúdo e links
    ├── main.jsx
    ├── index.css
    ├── components/     # Seções e elementos da interface
    └── hooks/          # useLenis
```

## Observações

Este repositório é um fork. Não há testes automatizados nem arquivo de licença no repositório.
