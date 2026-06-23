# 🎵 Music AI

Plataforma completa para criar, aprender e monetizar músicas com Inteligência Artificial.

## 🚀 Funcionalidades

- **Website/Landing Page** - Página de apresentação profissional
- **Ebook Gratuito** - Guia completo de música com IA
- **Curso Online** - 5 módulos com 20+ aulas
- **SaaS** - Gerador de músicas com ElevenLabs AI
- **Comunidade** - Discord integrado
- **Gamificação** - Conquistas, pontos e rankings
- **Pagamentos** - Stripe para assinaturas

## 🛠️ Tech Stack

- **Frontend:** Next.js 14, Tailwind CSS
- **Backend:** Supabase (Auth + Database)
- **Pagamentos:** Stripe
- **IA:** ElevenLabs API
- **Deploy:** Vercel
- **Comunidade:** Discord

## 📦 Como Rodar

```bash
# Instalar dependências
npm install

# Configurar variáveis de ambiente
cp .env.local.example .env.local
# Preencher as variáveis (veja abaixo)

# Rodar em desenvolvimento
npm run dev
```

## 🔧 Variáveis de Ambiente

Copie o arquivo `.env.local` e preencha:

```env
# Supabase (obter em supabase.com)
NEXT_PUBLIC_SUPABASE_URL=sua_url_aqui
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua_anon_key_aqui

# Stripe (obter em stripe.com)
STRIPE_SECRET_KEY=sua_stripe_secret_key
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=sua_stripe_publishable_key

# ElevenLabs (obter em elevenlabs.io)
ELEVENLABS_API_KEY=sua_api_key_aqui

# App
NEXT_PUBLIC_URL=http://localhost:3000
```

## 🚀 Deploy

```bash
# Deploy no Vercel
npm i -g vercel
vercel login
vercel
```

Ou conecte o repositório ao Vercel para deploy automático.

## 📁 Estrutura

```
music-ai/
├── src/
│   ├── app/              # Rotas Next.js
│   │   ├── api/          # API Routes
│   │   ├── achievements/ # Página de conquistas
│   │   ├── community/    # Página da comunidade
│   │   ├── course/       # Página do curso
│   │   ├── dashboard/    # Dashboard do usuário
│   │   ├── ebook/        # Página do ebook
│   │   ├── generator/    # Gerador de músicas
│   │   ├── login/        # Página de login
│   │   └── pricing/      # Página de preços
│   ├── components/       # Componentes React
│   ├── data/             # Dados estáticos
│   └── lib/              # Utilitários
├── public/               # Arquivos estáticos
├── supabase/             # Migrações do banco
└── vercel.json           # Configuração do Vercel
```

## 📄 Licença

MIT
