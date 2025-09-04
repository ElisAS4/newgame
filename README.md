# GameStore - Plataforma de Jogos

Uma plataforma completa para venda e distribuição de jogos digitais, com funcionalidades para usuários, desenvolvedores e administradores.

## Funcionalidades

- **Loja de Jogos**: Navegue, pesquise e compre jogos digitais
- **Biblioteca de Jogos**: Acesse e gerencie seus jogos comprados
- **Painel do Desenvolvedor**: Gerencie seus jogos, visualize estatísticas e receitas
- **Upload de Jogos**: Envie novos jogos para a plataforma
- **Painel Administrativo**: Gerencie usuários, desenvolvedores e aprove jogos

## Estrutura do Projeto

```
/
├── entities/
│   ├── Game.json
│   ├── Purchase.json
│   └── Commission.json
│
├── pages/
│   ├── GameStore.js
│   ├── Library.js
│   ├── Developer.js
│   ├── Upload.js
│   └── Admin.js
│
├── components/
│   ├── admin/
│   │   ├── AdminStats.js
│   │   ├── UsersManagement.js
│   │   ├── DevelopersManagement.js
│   │   ├── GamesApproval.js
│   │   └── RevenueReport.js
│   │
│   ├── developer/
│   │   ├── DeveloperStats.js
│   │   └── GamesList.js
│   │
│   ├── store/
│   │   ├── FeaturedGames.js
│   │   ├── GameCard.js
│   │   └── CategoryFilter.js
│   │
│   └── upload/
│       ├── FileUploadZone.js
│       ├── ImageUploadGrid.js
│       └── GamePreview.js
│
└── Layout.js
```

## Tecnologias Utilizadas

- React
- React Router
- Tailwind CSS
- Lucide Icons
- Vite

## Instalação

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/game-store-platform.git
cd game-store-platform
```

2. Instale as dependências:
```bash
pnpm install
```

3. Execute o projeto em modo de desenvolvimento:
```bash
pnpm run dev
```

## Deploy

Este projeto está configurado para deploy na Vercel. Basta conectar seu repositório GitHub à Vercel para deploy automático.

## Licença

MIT

