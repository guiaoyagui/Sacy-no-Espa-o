# Site Tecnologias SACY

## 🚀 Sobre o Projeto

Site moderno e responsivo desenvolvido para a **Tecnologias SACY**, uma plataforma avançada de pesquisa com IA Generativa.

## 🛠️ Tecnologias Utilizadas

- **Next.js 15.5.4** (App Router)
- **React 19.1.0**
- **TypeScript**
- **Tailwind CSS 4.x**
- **Poppins** (Google Fonts)

## 📁 Estrutura do Projeto

```
sacy-website/
├── src/
│   ├── app/
│   │   ├── layout.tsx       # Layout principal com configuração de fontes
│   │   ├── page.tsx         # Página principal com todas as seções
│   │   └── globals.css      # Estilos globais e configuração Tailwind
│   └── components/
│       ├── Header.tsx       # Navegação fixa no topo
│       ├── ServiceCard.tsx  # Cards de serviços
│       ├── Tabs.tsx         # Sistema de tabs interativas
│       └── Footer.tsx       # Rodapé com design arredondado
├── public/
│   ├── image21.png          # Imagem de fundo (lua)
│   ├── LAPS2.PNG            # Referência de design
│   └── Lps.PNG              # Referência de design
└── tailwind.config.ts       # Configuração do Tailwind CSS
```

## 🎨 Componentes Principais

### Header
- Navegação responsiva
- Menu mobile com animação
- Botão de pesquisa com hover effect

### Hero Section
- Imagem de fundo lunar
- Título impactante
- Botões de call-to-action
- Indicador de scroll animado

### Services Section
- Grid responsivo (1-2-4 colunas)
- 4 cards de serviços:
  - Gestão de Conhecimento
  - IA Generativa
  - Precisão de Busca
  - Missões Profundas
- Efeitos hover com transições suaves

### Tabs Section
- Sistema de tabs interativas
- 3 tipos de pesquisa:
  - Exploratória
  - Objetivas
  - Aprofundamento
- Animação fadeIn no conteúdo

### Footer
- Design com topo arredondado
- Grid de 3 colunas responsivo
- Formulário de inscrição
- Links de navegação

## 🚀 Como Executar

### Desenvolvimento
```bash
cd sacy-website
pnpm install
pnpm dev
```

Acesse: http://localhost:3000

### Build de Produção
```bash
pnpm build
pnpm start
```

### Exportação Estática
```bash
pnpm build
# Os arquivos estáticos estarão em /out
```

## 🎯 Funcionalidades

✅ Design responsivo (mobile-first)
✅ Navegação suave entre seções
✅ Sistema de tabs interativas
✅ Animações e transições suaves
✅ Otimizado para SEO
✅ Performance otimizada com Next.js
✅ Tipagem completa com TypeScript

## 📱 Responsividade

- **Mobile**: Layout em coluna única
- **Tablet**: Grid de 2 colunas
- **Desktop**: Grid de 4 colunas

## 🎨 Paleta de Cores

- **Fundo**: #0a0a0a (preto)
- **Texto**: #ffffff (branco)
- **Accent**: Gradientes de cinza
- **Overlay**: rgba(0,0,0,0.5)

## 📄 Licença

© 2025 Tecnologias SACY — Todos os direitos reservados.
