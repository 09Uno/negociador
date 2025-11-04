# Negociador AI 🤖

Sistema de chat com IA usando RAG (Retrieval-Augmented Generation) para negociação inteligente.

## 📐 Arquitetura

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  Frontend       │─────▶│  .NET Backend    │─────▶│  Python AI API  │
│  (Angular 18)   │      │  (ASP.NET 8)     │      │  (FastAPI)      │
└─────────────────┘      └──────────────────┘      └─────────────────┘
                                   │
                         ┌─────────▼─────────┐
                         │   SQLite Local    │
                         │   (Desenvolvimento)│
                         └───────────────────┘
```

## 🚀 Começando

### ⚡ Início Super Rápido (Recomendado)

**Windows:**
```powershell
.\start-dev.ps1
```

**Linux/Mac:**
```bash
chmod +x start-dev.sh
./start-dev.sh
```

Este script **inicia tudo automaticamente** em um comando! 🎉

📖 Ver: [START_HERE.md](START_HERE.md) para mais detalhes.

---

### 📋 Setup Manual (se preferir)

#### Pré-requisitos

- **.NET 8 SDK**
- **Python 3.11+**
- **Node.js 18+**
- **SQLite3** (opcional, para visualização do banco)

### 1️⃣ Configurar Backend .NET

```bash
cd negociador_backend/dotnet_modules

# Instalar dependências
dotnet restore

# Inicializar banco de dados
# Windows:
.\init-db.ps1

# Linux/Mac:
chmod +x init-db.sh
./init-db.sh

# OU usar Entity Framework:
dotnet ef database update

# Executar
dotnet run
```

O backend estará disponível em:
- `http://localhost:5145`
- `http://localhost:8080`

### 2️⃣ Configurar Python AI API

```bash
cd negociador_backend/python_modules

# Criar ambiente virtual
python -m venv venv

# Ativar ambiente virtual
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Instalar dependências
pip install -r requirements.txt

# Configurar variáveis de ambiente
cp .env.example .env
# Editar .env e adicionar sua OPENAI_API_KEY

# Executar
python main.py
```

A API Python estará disponível em:
- `http://localhost:8000`
- Documentação interativa: `http://localhost:8000/docs`

### 3️⃣ Configurar Frontend

```bash
cd negociador-frontend/assistant-ai

# Instalar dependências
npm install

# Executar em modo desenvolvimento
npm start
```

O frontend estará disponível em:
- `http://localhost:4200`

## 🔧 Configuração

### Backend .NET

Edite `negociador_backend/dotnet_modules/appsettings.Development.json`:

```json
{
    "ConnectionStrings": {
        "DefaultConnection": "Data Source=negociador.db"
    },
    "Security": {
        "MasterKey": "sua-chave-secreta",
        "PrivateKey": "sua-chave-privada-jwt",
        "OpenAIKey": "sk-..."
    },
    "PythonService": {
        "BaseUrl": "http://localhost:8000",
        "TimeoutSeconds": 30,
        "MaxRetries": 3
    }
}
```

### Python API

Edite `negociador_backend/python_modules/.env`:

```env
# OpenAI
OPENAI_API_KEY=sk-proj-...

# Database
DATABASE_URL=sqlite:///./negociador.db

# Storage
BASE_CHAT_PATH=../dotnet_modules/Storage/chats
BASE_UPLOAD_PATH=../dotnet_modules/Storage/uploads

# Server
PYTHON_HOST=0.0.0.0
PYTHON_PORT=8000
ENVIRONMENT=development
```

## 📦 Estrutura do Projeto

```
negociador/
├── negociador_backend/
│   ├── dotnet_modules/          # Backend .NET
│   │   ├── Controllers/         # Controllers da API
│   │   ├── Services/           # Lógica de negócio
│   │   ├── Repositories/       # Acesso a dados
│   │   ├── Models/             # Entidades
│   │   ├── Data/               # Configuração do BD
│   │   ├── Storage/            # Arquivos e histórico
│   │   └── Program.cs
│   │
│   └── python_modules/         # API Python de IA
│       ├── main.py             # Servidor FastAPI
│       ├── requirements.txt    # Dependências
│       └── .env               # Configurações
│
└── negociador-frontend/
    └── assistant-ai/           # Frontend Angular
        ├── src/
        └── package.json
```

## 🧪 Endpoints Principais

### Backend .NET (http://localhost:5145)

- `POST /api/auth/login` - Login
- `POST /api/auth/register` - Registro
- `GET /api/assistant` - Listar assistentes
- `POST /api/conversation/create` - Criar conversa
- `POST /api/conversation/message` - Enviar mensagem

### Python API (http://localhost:8000)

- `GET /` - Health check
- `GET /health` - Status detalhado
- `POST /chat` - Chat com IA
- `POST /train` - Treinar assistente com documentos
- `POST /chat-with-files` - Chat com upload de arquivos

## 🔄 Melhorias Implementadas

### ✅ Python Moderno

- **OpenAI SDK 1.55+**: API moderna e assíncrona
- **LangChain 0.3+**: RAG com embeddings atualizados
- **FastAPI**: Documentação automática e validação
- **SQLAlchemy 2.0**: ORM assíncrono

### ✅ Banco de Dados Portátil

- **SQLite** para desenvolvimento local
- **PostgreSQL** para produção
- Schema unificado
- Scripts de inicialização

### ✅ Comunicação .NET ↔ Python

- **Retry com exponential backoff**
- **Health checks**
- **Timeout configurável**
- **Logging estruturado**

### ✅ Processamento de Documentos

- PDF, DOCX, XLSX
- Análise de imagens com GPT-4 Vision
- Chunking inteligente
- Embeddings otimizados

## 🐛 Troubleshooting

### Python API não inicia

```bash
# Verificar se a porta 8000 está disponível
netstat -ano | findstr :8000  # Windows
lsof -i :8000                 # Linux/Mac

# Reinstalar dependências
pip install -r requirements.txt --upgrade
```

### Banco de dados não inicializa

```bash
# Remover banco existente
rm negociador.db

# Recriar
dotnet ef database update
```

### Erro de conexão .NET ↔ Python

1. Verificar se o Python API está rodando: `curl http://localhost:8000/health`
2. Verificar configuração em `appsettings.Development.json`
3. Verificar logs do .NET e Python

## 📚 Tecnologias

### Backend .NET
- ASP.NET Core 8
- Entity Framework Core
- Dapper
- JWT Authentication
- SQLite / PostgreSQL

### Python AI API
- FastAPI 0.115+
- OpenAI 1.55+
- LangChain 0.3+
- SQLAlchemy 2.0
- PyMuPDF, python-docx, openpyxl

### Frontend
- Angular 18
- Angular Material
- TypeScript

## 📝 Licença

Proprietary

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

## 🔐 Segurança

⚠️ **IMPORTANTE**: Nunca commite credenciais reais!

- Use `.env` para variáveis sensíveis
- Adicione `.env` ao `.gitignore`
- Use User Secrets no .NET em produção
- Rotacione chaves regularmente
