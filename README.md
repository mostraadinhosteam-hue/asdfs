# 🌱 Sistema de Monitoramento de Estufa

![Status](https://img.shields.io/badge/status-active-success.svg)
![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

Sistema completo de monitoramento de estufa com integração Bluetooth para sensores Labdisc, desenvolvido com React, TypeScript e Tailwind CSS.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação e Configuração](#-instalação-e-configuração)
- [Deploy na Vercel](#-deploy-na-vercel)
- [Como Usar](#-como-usar)
- [Credenciais de Acesso](#-credenciais-de-acesso)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Solução de Problemas](#-solução-de-problemas)
- [Contribuindo](#-contribuindo)
- [Licença](#-licença)

---

## 🎯 Sobre o Projeto

Este sistema permite monitorar em tempo real sensores de estufa conectados via Bluetooth (Labdisc). Inclui:

- ✅ Autenticação de usuários
- ✅ Monitoramento de sensores em tempo real
- ✅ Conexão Bluetooth com dispositivo Labdisc
- ✅ Tutorial integrado de configuração
- ✅ PWA (instalável como app)
- ✅ Modo escuro/claro
- ✅ Acessibilidade (leitura de voz)
- ✅ Alertas personalizáveis
- ✅ Dashboard responsivo

---

## 🚀 Funcionalidades

### Autenticação
- Login seguro com níveis de acesso (admin, operador, visitante)
- Proteção de rotas
- Sessão persistente

### Monitoramento
- **Temperatura** - Monitoramento em tempo real
- **Umidade** - Controle de umidade do ar e solo
- **Luminosidade** - Medição de luz ambiente
- **CO₂** - Níveis de dióxido de carbono
- **pH do Solo** - Análise de acidez
- **E mais sensores...**

### Conectividade
- Conexão Bluetooth com Labdisc
- Tutorial passo a passo para emparelhamento
- Reconexão automática
- Indicador de status

### Interface
- Design moderno e responsivo
- Modo escuro/claro
- Gráficos e visualizações
- Alertas visuais e sonoros

---

## 🛠️ Tecnologias Utilizadas

### Frontend
- **React 18** - Biblioteca UI
- **TypeScript** - Tipagem estática
- **Vite** - Build tool
- **Tailwind CSS** - Estilização
- **Shadcn/UI** - Componentes
- **Wouter** - Roteamento
- **TanStack Query** - Gerenciamento de estado

### Backend
- **Express.js** - Servidor
- **In-Memory Storage** - Armazenamento local

### PWA
- **Service Worker** - Cache offline
- **Web Manifest** - Instalação
- **Web Bluetooth API** - Conectividade

---

## 📦 Pré-requisitos

Antes de começar, você precisa ter instalado:

- **Node.js** 18+ ([Download](https://nodejs.org/))
- **Git** ([Download](https://git-scm.com/))
- Conta no **GitHub** ([Criar conta](https://github.com/signup))
- Conta na **Vercel** ([Criar conta](https://vercel.com/signup))

---

## 💻 Instalação e Configuração

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/sistema-estufa.git
cd sistema-estufa
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Execute em desenvolvimento

```bash
npm run dev
```

O app estará disponível em: **http://localhost:5000**

### 4. Build para produção

```bash
npm run build
```

Os arquivos compilados estarão em: `dist/public`

---

## 🌐 Deploy na Vercel

### Opção 1: Deploy via GitHub (Recomendado)

#### Passo 1: Enviar para GitHub

```bash
# Inicializar repositório (se ainda não fez)
git init

# Adicionar arquivos
git add .

# Fazer commit
git commit -m "feat: primeiro commit do sistema de estufa"

# Adicionar repositório remoto (substitua pela sua URL)
git remote add origin https://github.com/SEU-USUARIO/sistema-estufa.git

# Enviar para GitHub
git branch -M main
git push -u origin main
```

#### Passo 2: Conectar na Vercel

1. Acesse [vercel.com](https://vercel.com) e faça login
2. Clique em **"Add New Project"**
3. Selecione **"Import Git Repository"**
4. Escolha seu repositório `sistema-estufa`
5. Configure:
   - **Framework Preset:** `Vite`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist/public`
   - **Install Command:** `npm install`
6. Clique em **"Deploy"**

#### Passo 3: Aguarde o deploy

- O processo leva 2-3 minutos
- Quando aparecer os confetes 🎉, está pronto!
- Sua URL será algo como: `https://sistema-estufa.vercel.app`

### Opção 2: Deploy via Vercel CLI

```bash
# Instalar CLI
npm install -g vercel

# Login
vercel login

# Deploy (preview)
vercel

# Deploy (produção)
vercel --prod
```

### Opção 3: Upload Direto (Sem GitHub)

1. Faça build do projeto: `npm run build`
2. Na Vercel, clique em **"Add New Project"**
3. Selecione **"Upload Files"**
4. Arraste a pasta `dist/public`
5. Clique em **"Deploy"**

---

## 📱 Como Usar

### Login

1. Acesse o sistema
2. Use uma das credenciais abaixo
3. Clique em **"Entrar"**

### Conectar Bluetooth

1. No dashboard, clique em **"Conectar Dispositivo"**
2. Siga o tutorial integrado:
   - Ligue o Labdisc
   - Ative o Bluetooth no computador
   - Selecione o dispositivo na lista
   - Aguarde a conexão

### Monitorar Sensores

1. Após conectado, os dados aparecerão automaticamente
2. Configure alertas se necessário
3. Visualize gráficos e histórico

### Instalar como PWA

**No celular:**
1. Abra o site no navegador
2. Toque em "Adicionar à Tela Inicial"
3. Use como app nativo

**No desktop:**
1. Abra o site no Chrome/Edge
2. Clique no ícone de instalação na barra de URL
3. Clique em "Instalar"

---

## 🔐 Credenciais de Acesso

Use uma destas credenciais para login:

| Usuário  | Senha         | Nível      |
|----------|---------------|------------|
| admin    | greenhouse123 | Administrador |
| ADM      | ADM           | Administrador |
| operator | monitor456    | Operador   |
| guest    | view789       | Visitante  |

---

## 📁 Estrutura do Projeto

```
sistema-estufa/
├── client/                 # Frontend React
│   ├── src/
│   │   ├── components/    # Componentes reutilizáveis
│   │   ├── pages/         # Páginas da aplicação
│   │   ├── hooks/         # Custom hooks
│   │   ├── lib/           # Utilitários
│   │   ├── contexts/      # Contextos React
│   │   └── App.tsx        # Componente principal
│   └── public/            # Arquivos estáticos
│       ├── icons/         # Ícones PWA
│       ├── manifest.json  # Manifest PWA
│       └── sw.js          # Service Worker
│
├── server/                # Backend Express
│   ├── index.ts           # Servidor principal
│   ├── routes.ts          # Rotas API
│   └── storage.ts         # Interface de dados
│
├── shared/                # Código compartilhado
│   └── schema.ts          # Schemas de validação
│
├── package.json           # Dependências
├── vite.config.ts         # Config Vite
├── tailwind.config.ts     # Config Tailwind
└── README.md              # Este arquivo
```

---

## 🐛 Solução de Problemas

### Erro: "Build failed"

**Solução:**
```bash
# Limpar cache
rm -rf node_modules dist
npm install
npm run build
```

### Erro: "Bluetooth não funciona"

**Soluções:**
- ✅ Use **Chrome** ou **Edge** (Firefox não suporta Web Bluetooth)
- ✅ Acesse via **HTTPS** (obrigatório para Bluetooth)
- ✅ Verifique se o Bluetooth está ativo no computador
- ✅ Certifique-se de que o Labdisc está ligado e próximo

### Erro: "Página em branco após deploy"

**Soluções:**
1. Pressione **F12** e veja o Console
2. Verifique se o **Output Directory** está correto: `dist/public`
3. Confirme que o build gerou arquivos em `dist/public/`

### Erro: "Rotas não funcionam"

**Soluções:**
1. Verifique se o arquivo `_redirects` está em `client/public/`
2. Confirme que o `vercel.json` tem as rewrites corretas
3. No Vercel Dashboard, vá em Settings → General → verifique a configuração

### Erro ao fazer push no GitHub

**Solução:**
Use um **Personal Access Token** em vez da senha:
1. GitHub → Settings → Developer settings → Personal access tokens
2. Generate new token (classic)
3. Marque: `repo`
4. Copie o token
5. Use como senha no terminal

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Fork o projeto
2. Crie uma branch: `git checkout -b minha-feature`
3. Commit suas mudanças: `git commit -m 'feat: adiciona nova feature'`
4. Push para a branch: `git push origin minha-feature`
5. Abra um Pull Request

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👨‍💻 Autor

Desenvolvido com ❤️ para monitoramento inteligente de estufas.

**Tecnologias:** React · TypeScript · Tailwind CSS · Vite · Express · Web Bluetooth

---

## 🌟 Agradecimentos

- [Shadcn/UI](https://ui.shadcn.com/) - Componentes UI
- [Lucide Icons](https://lucide.dev/) - Ícones
- [Vercel](https://vercel.com/) - Hospedagem
- Comunidade Open Source

---

## 📞 Suporte

Se você encontrar problemas ou tiver dúvidas:

1. Verifique a seção [Solução de Problemas](#-solução-de-problemas)
2. Abra uma [Issue](https://github.com/SEU-USUARIO/sistema-estufa/issues)
3. Entre em contato

---

<div align="center">

**⭐ Se este projeto foi útil, considere dar uma estrela no GitHub! ⭐**

</div>
