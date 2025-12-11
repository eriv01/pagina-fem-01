# 47 Receitas da Saúde Feminina

Página de vendas profissional para o eBook "47 Receitas da Saúde Feminina" - Um guia completo de receitas naturais para saúde íntima feminina.

## 🎯 Sobre o Projeto

Este é um projeto React moderno e responsivo construído com:
- **React 19** - Framework frontend
- **Tailwind CSS 4** - Estilização
- **Vite** - Build tool
- **TypeScript** - Type safety
- **Framer Motion** - Animações suaves
- **Lucide Icons** - Ícones profissionais

## 📋 Estrutura do Projeto

```
pagina_fem/
├── client/
│   ├── public/
│   │   └── images/          # Imagens do projeto
│   ├── src/
│   │   ├── components/      # Componentes React
│   │   ├── pages/           # Páginas
│   │   ├── lib/             # Utilidades
│   │   ├── App.tsx          # Componente raiz
│   │   ├── main.tsx         # Entry point
│   │   └── index.css        # Estilos globais
│   └── index.html
├── server/                   # Backend (placeholder)
├── shared/                   # Tipos compartilhados
├── package.json
├── vite.config.ts
├── tsconfig.json
└── tailwind.config.ts
```

## 🚀 Como Fazer Deploy no Vercel

### Pré-requisitos
- Conta no GitHub
- Conta no Vercel (gratuita)

### Passo 1: Preparar o Repositório GitHub

1. Crie um novo repositório no GitHub (ex: `47-receitas-saude-feminina`)
2. Clone este projeto localmente ou use o GitHub Desktop
3. Faça o push para o repositório:

```bash
git init
git add .
git commit -m "Initial commit: Sales page for 47 Receitas"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/47-receitas-saude-feminina.git
git push -u origin main
```

### Passo 2: Conectar ao Vercel

1. Acesse [vercel.com](https://vercel.com)
2. Clique em **"New Project"**
3. Selecione **"Import Git Repository"**
4. Cole a URL do seu repositório GitHub
5. Clique em **"Import"**

### Passo 3: Configurar o Projeto no Vercel

Na tela de configuração:
- **Framework Preset:** Vite
- **Root Directory:** `./` (deixe como está)
- **Build Command:** `pnpm build` (ou `npm run build`)
- **Output Directory:** `dist`
- **Install Command:** `pnpm install` (ou `npm install`)

### Passo 4: Variáveis de Ambiente (Opcional)

Se precisar adicionar variáveis de ambiente:
1. Vá para **Settings > Environment Variables**
2. Adicione as variáveis necessárias
3. Clique em **"Save"**

### Passo 5: Deploy

Clique em **"Deploy"** e aguarde. Seu site estará online em poucos minutos!

## 🔗 Conectar Domínio Customizado

Após o deploy inicial:

1. Vá para **Settings > Domains**
2. Clique em **"Add Domain"**
3. Digite seu domínio (ex: `seusite.com.br`)
4. Siga as instruções para configurar os registros DNS

## 🛠️ Desenvolvimento Local

### Instalação

```bash
# Instalar dependências
pnpm install
# ou
npm install
```

### Rodar o Servidor de Desenvolvimento

```bash
pnpm dev
# ou
npm run dev
```

Acesse `http://localhost:5173` no seu navegador.

### Build para Produção

```bash
pnpm build
# ou
npm run build
```

### Preview da Build

```bash
pnpm preview
# ou
npm run preview
```

## 📝 Customizações

### Alterar Cores
Edite as variáveis de cor em `client/src/index.css`:
- `--primary`: Cor principal (Sage Green)
- `--accent`: Cor de destaque (Terracota)
- `--secondary`: Cor secundária (Dusty Rose)

### Adicionar Imagens
Coloque as imagens em `client/public/images/` e referencie com `/images/nome-da-imagem.jpg`

### Modificar Conteúdo
- **Hero:** `client/src/components/Hero.tsx`
- **Oferta:** `client/src/components/Offer.tsx`
- **FAQ:** `client/src/components/FAQ.tsx`
- **Depoimentos:** `client/src/components/Testimonials.tsx`

## 🔐 Segurança

- Nunca commit `.env` ou `.env.local`
- Use variáveis de ambiente para dados sensíveis
- Mantenha as dependências atualizadas

## 📱 Responsividade

O projeto é 100% mobile-first e responsivo. Teste em diferentes tamanhos de tela:
- Mobile: 320px - 768px
- Tablet: 768px - 1024px
- Desktop: 1024px+

## 🎨 Design System

O projeto segue a filosofia **"Soft Botanical Minimalism"** com:
- Paleta de cores naturais e suaves
- Tipografia elegante (Playfair Display + Lato)
- Espaçamento generoso
- Animações sutis

## 📊 Performance

- Otimizado para Core Web Vitals
- Imagens comprimidas
- Code splitting automático
- Lazy loading de componentes

## 🤝 Suporte

Para dúvidas sobre o deploy no Vercel, consulte:
- [Documentação Vercel](https://vercel.com/docs)
- [Documentação Vite](https://vitejs.dev)
- [Documentação React](https://react.dev)

## 📄 Licença

MIT - Sinta-se livre para usar este projeto como base para seus próprios projetos.

---

**Desenvolvido com ❤️ para mulheres que buscam saúde natural.**
