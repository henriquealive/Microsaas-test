
# Micro SaaS - Gestão de Obras e Serviços

Versão: 1.0.2

Este sistema é um Micro SaaS completo para gestão de obras, comunicação com clientes e relatórios técnicos, composto por:

- 📦 Backend Node.js + Express + MongoDB
- 🖥️ Frontend Admin (React + Tailwind) com páginas de Posts, Comentários e Usuários
- 🔔 Integração com Twilio WhatsApp e Firebase Push
- 📷 Upload de imagens com miniatura
- 📁 Gerenciamento de documentos, timeline da obra, feed interativo

---

## 🚀 Como executar localmente

### 1. Clonar o projeto

```bash
unzip micro_saas_full_v1.0.2_connected.zip
cd micro_saas_full_v1.0.2/api
```

### 2. Instalar dependências do backend

```bash
npm install
```

### 3. Iniciar o backend

Certifique-se de que o MongoDB está rodando localmente ou configure sua URI no arquivo `.env`.

```bash
npm run dev
```

> O backend será iniciado em `http://localhost:3001`

### 4. Rodar o frontend admin

Em outro terminal:

```bash
cd ../dashboard
npm install
npm run dev
```

> O painel administrativo será acessado via `http://localhost:5173`

---

## 🔧 Variáveis de Ambiente (.env exemplo para o backend)

```
PORT=3001
MONGO_URI=mongodb://localhost:27017/micro_saas
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=your_twilio_number
```

---

## ✅ Funcionalidades principais

- Autenticação para empresas e clientes
- Upload de documentos e imagens
- Timeline do projeto com histórico visual
- Notificações via WhatsApp e Push
- Feed de conteúdos com comentários
- Dashboard administrativo com CRUD

---

## 🧪 Testes

```bash
npm run test
```

---

## 📦 Deploy

Pode ser facilmente hospedado em:
- Backend: Render, Railway, Vercel (functions)
- Frontend: Vercel, Netlify, GitHub Pages
- MongoDB: Atlas

---

Desenvolvido para escritórios de arquitetura, engenharia e design que buscam profissionalização e engajamento contínuo com seus clientes.
