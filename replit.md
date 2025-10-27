# 📋💬 Plataforma Dual: Formulários Premium + WhatsApp Dashboard

## Overview

This project is a comprehensive "Dual Platform" offering premium form creation and a WhatsApp management dashboard. It aims to provide businesses with a robust tool for lead qualification, customer interaction, and data analysis. The form builder features a drag-and-drop interface, scoring system, and custom completion pages. The integrated WhatsApp dashboard allows for direct communication, media sharing, and lead status visualization. The platform is designed for seamless lead tracking from initial contact to conversion, offering automatic qualification based on form responses. It is built for scalability and easy deployment across various cloud providers.

## User Preferences

I prefer concise and direct answers. Focus on the most impactful solutions and avoid overly verbose explanations. I appreciate an iterative development approach where features are built and reviewed incrementally. Please ask for confirmation before making significant changes to the core architecture or introducing new external dependencies. I prefer to use `npm` as the package manager. For styling, I prefer Tailwind CSS and shadcn/ui components.

## System Architecture

The system is a full-stack application built with a React frontend and an Express.js backend.

### UI/UX Decisions
- **Design System:** Utilizes shadcn/ui components for a consistent and modern look.
- **Styling:** Tailwind CSS is used for utility-first styling.
- **Visuals:** Features a luxurious color palette (deep purple + gold), glassmorphism effects, sophisticated shadows, and smooth animations (fadeIn, slideUp, scaleIn, glow).
- **Responsiveness:** Designed with a mobile-first approach.
- **Form Builder:** Drag-and-drop interface for intuitive form creation and question ordering.
- **WhatsApp Interface:** Chat interface with visual badges for lead status and quick actions.

### Technical Implementations
- **Frontend:**
    - **Framework:** React 18.3.1 with TypeScript 5.8.3.
    - **Build Tool:** Vite 5.4.19 (configured with `allowedHosts: true` for dynamic Replit domains and `@vitejs/plugin-react` to avoid bus errors).
    - **Routing:** Wouter 3.7.1.
    - **State Management:** React Query 5.83.0.
    - **Form Handling:** React Hook Form 7.61.1 with Zod 3.25.76 for validation.
    - **Drag-and-Drop:** @dnd-kit 6.3.1.
- **Backend:**
    - **Runtime:** Node.js 20.19.3.
    - **Framework:** Express 5.1.0.
    - **Database ORM:** Drizzle ORM 0.44.6.
    - **File Upload:** Multer 2.0.2.
    - **Real-time Communication:** `ws` 8.18.3 for WebSocket functionality.
- **Database:**
    - **Primary Database:** PostgreSQL.
    - **Schema:** Managed by Drizzle ORM with 6 core tables (`forms`, `form_submissions`, `completion_pages`, `form_templates`, `app_settings`, `configurations_whatsapp`).
    - **Lead Qualification System:** Introduces 4 new tables (`leads`, `lead_historico`, `formulario_links`, and updates to `form_submissions`) to track, score, and qualify leads automatically. This includes features like unique trackable links, lead scoring (Hot/Warm/Cold), and historical auditing of interactions.
- **API:**
    - **Type:** REST API with 23 documented routes covering Forms, Submissions, Templates, Completion Pages, Settings, Upload, and WhatsApp functionalities.

### Feature Specifications
- **Form Platform:**
    - Drag-and-drop form editor.
    - Scoring and qualification system for form responses.
    - 4 pre-built templates.
    - Visual design editor.
    - Customizable completion pages.
    - Analytics dashboard.
    - Shareable public links.
- **WhatsApp Platform:**
    - Conversation list and chat interface.
    - Support for sending text, images, audio, and video.
    - Audio recording and drag-and-drop media upload.
    - Demonstration mode for testing.
    - Persistent configuration stored in PostgreSQL.
    - Integration with Evolution API for core WhatsApp functionalities.
- **Lead Qualification:**
    - Comprehensive lead tracking from first WhatsApp contact to conversion.
    - Automatic lead scoring and status (approved/rejected/pending) based on form submissions.
    - Generation of unique, trackable form links for each lead.
    - Visual lead status badges directly within the WhatsApp chat interface.
    - Dashboards for consolidated lead data, KPIs, conversion rates, and average scores.

### 🔄 Real-Time Synchronization System (Implemented - October 27, 2025)

The platform now features **automatic real-time synchronization** between form submissions and WhatsApp lead status:

#### How It Works:
1. **Dual Database Sync** (`server/services/leadSync.ts`):
   - When a form submission is created (Supabase or PostgreSQL), leads are synchronized to **BOTH** databases
   - Ensures WhatsApp Dashboard always has up-to-date lead information
   - Supports both Supabase (cloud) and PostgreSQL (local) configurations

2. **Frontend Polling** (`client/src/whatsapp-platform/pages/Index.tsx`):
   - Updates lead status every **10 seconds** automatically
   - Fetches `/api/leads/whatsapp-status` endpoint
   - Zero user interaction needed - fully automatic

3. **UI Updates**:
   - When `leadsMap` changes, conversations are recalculated automatically
   - Lead status badges update in real-time without page refresh
   - Changes visible within 10 seconds of form completion

#### Pipeline Flow:
```
Form Submission → Lead Sync (Supabase + PostgreSQL) → 
Frontend Polling (10s) → LeadsMap Updated → 
Conversations Refreshed → Status Badges Update
```

#### Manual Sync (for old data):
If you have existing submissions in Supabase that need to be synced:
```bash
curl -X POST http://localhost:5000/api/leads/sync-from-supabase
```

#### Status Badge Types:
- 🔴 **"Não fez formulário"** - No submission found
- 🟡 **"Formulário incompleto"** - Started but not finished
- 🔵 **"Formulário completo"** - Completed, pending review
- 🟢 **"Aprovado"** - Passed qualification (score threshold met)
- 🟠 **"Não Aprovado"** - Failed qualification (score below threshold)

## External Dependencies

- **Database:** PostgreSQL
- **WhatsApp Integration:** Evolution API (configured via `/whatsapp/settings`)
- **Optional Dual Database:** Supabase (configured via `/configuracoes`)
- **Package Manager:** NPM (with `--legacy-peer-deps` for dependency conflict resolution)

## Replit Setup Instructions

### ✅ Initial Setup (Completed - October 27, 2025)
1. ✅ Dependencies installed with `npm install --legacy-peer-deps` (557 packages)
2. ✅ PostgreSQL database connected via Replit (DATABASE_URL configured)
3. ✅ Database schema synchronized with `npm run db:push` - all 9 tables created
4. ✅ .gitignore updated with Node.js, TypeScript, and Replit patterns
5. ✅ Server workflow configured on port 5000 with webview output
6. ✅ Vite configured for Replit proxy (`allowedHosts: true`, host: `0.0.0.0`)
7. ✅ Application verified and running successfully
   - Forms platform operational at `/` (Lead Qualification System)
   - WhatsApp dashboard operational at `/whatsapp` (demo mode)
   - Server logs: "✅ Server is ready!"
8. ✅ Deployment configured with autoscale target
   - Build command: `npm run build`
   - Run command: `npm start`

### 🎯 Quick Start Guide
Para começar a usar a plataforma imediatamente:
1. **Acesse a aplicação**: A aplicação já está rodando em port 5000
2. **Configurar WhatsApp** (opcional):
   - Vá em `/whatsapp/settings`
   - Preencha as credenciais da Evolution API
   - Clique em "Testar Conexão" e depois "Salvar"
3. **Criar formulários**: Acesse `/` e comece a criar formulários

### ⚠️ IMPORTANTE: Problema de Conexão WhatsApp

**ERRO COMUM**: "Erro na Conexão" ou "Erro ao tentar conexão"

**CAUSA**: As tabelas do banco de dados não existem. Isso acontece quando:
- O projeto é importado pela primeira vez do GitHub
- O banco de dados foi recriado
- A migração não foi executada

**SOLUÇÃO RÁPIDA** (Execute estes comandos no terminal):
```bash
# 1. Verificar se o banco existe
env | grep DATABASE_URL

# 2. Se o DATABASE_URL existe, criar as tabelas
npm run db:push

# 3. Reiniciar o servidor
# Clique em "Stop" e depois "Run" no Replit
```

**VERIFICAÇÃO**: Após executar os comandos:
1. Acesse `/whatsapp/settings`
2. Preencha suas credenciais
3. Clique em "Salvar Configurações"
4. Se salvar sem erros = ✅ Problema resolvido!

### 🗄️ Database Setup Details

#### Tabelas Criadas Automaticamente
O comando `npm run db:push` cria 9 tabelas:

**Core Tables (Formulários):**
1. `forms` - Formulários criados
2. `form_submissions` - Respostas dos usuários
3. `completion_pages` - Páginas de finalização customizadas
4. `form_templates` - Templates pré-configurados
5. `app_settings` - Configurações globais (Supabase)

**WhatsApp Tables:**
6. `configurations_whatsapp` - **CRÍTICA** - Armazena suas credenciais da Evolution API

**Lead Tracking Tables:**
7. `leads` - Rastreamento de leads
8. `lead_historico` - Histórico de interações
9. `formulario_links` - Links únicos de formulários

#### Como Verificar se as Tabelas Existem
Execute no terminal:
```bash
# Verificar conexão do banco
echo $DATABASE_URL

# Se retornar uma URL, o banco existe
# Se não retornar nada, o banco não foi criado
```

### 🚀 Running the Application
- **Servidor**: Rodando automaticamente na porta 5000
- **Formulários**: Acesse `/`
- **WhatsApp Dashboard**: Acesse `/whatsapp`
- **Configurações WhatsApp**: Acesse `/whatsapp/settings`
- **Configurações Gerais**: Acesse `/configuracoes`

### 🔧 Environment Variables
- `DATABASE_URL` - Auto-configurado pelo Replit ao criar o banco
- `NODE_ENV` - Opcional: "production" para deploy

### 📚 Documentação Adicional
- **INICIO_RAPIDO.md** - Guia passo a passo para novos usuários
- **TROUBLESHOOTING.md** - Soluções para problemas comuns
- **CONFIGURACAO_EVOLUTION_API.md** - Guia completo da Evolution API
- **README.md** - Documentação técnica completa