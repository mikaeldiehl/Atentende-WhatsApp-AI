# 🤖 Atendente WhatsApp com IA — n8n + Groq + Twilio

Automação de atendimento no WhatsApp usando **n8n**, **Groq (LLaMA 3.3 70B)** e **Twilio Sandbox**. O bot recebe mensagens, processa com inteligência artificial e responde automaticamente em português — tudo com ferramentas gratuitas.

---

## 📸 Demonstração

### Bot respondendo no WhatsApp
![Bot respondendo no WhatsApp](demo-whatsapp.png)

### Workflow no n8n
![Workflow no n8n](demo-workflow.png)

---

## 🧠 Como funciona

```
Usuário manda mensagem no WhatsApp
        ↓
Twilio recebe e repassa ao n8n via webhook
        ↓
n8n extrai a mensagem e envia ao Groq
        ↓
LLaMA 3.3 70B gera a resposta em português
        ↓
n8n envia a resposta de volta via Twilio
        ↓
Usuário recebe a resposta no WhatsApp
```

---

## 🛠️ Stack utilizada

| Ferramenta | Função | Custo |
|---|---|---|
| [n8n](https://n8n.io) | Orquestrador de automação | Gratuito (self-hosted) |
| [Groq](https://console.groq.com) | API de IA (LLaMA 3.3 70B) | Gratuito |
| [Twilio](https://twilio.com) | Sandbox WhatsApp | Gratuito |
| [ngrok](https://ngrok.com) | Túnel público para o n8n | Gratuito |

---

## ✅ Pré-requisitos

- Linux (Ubuntu/Debian) ou WSL no Windows
- Node.js 20+
- Conta gratuita no [Groq](https://console.groq.com)
- Conta gratuita no [Twilio](https://twilio.com)
- Conta gratuita no [ngrok](https://ngrok.com)

---

## 🚀 Instalação

### 1. Instalar o Node.js 20

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v  # deve mostrar v20.x.x
```

### 2. Instalar o n8n

```bash
sudo npm install -g n8n
```

### 3. Iniciar o n8n

```bash
n8n start
```

Acesse **http://localhost:5678** no navegador e crie sua conta de administrador.

### 4. (Opcional) Rodar em background com PM2

```bash
sudo npm install -g pm2
pm2 start n8n
pm2 save
pm2 startup
```

### 5. Instalar o ngrok

```bash
curl -o ngrok.zip https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.zip
unzip ngrok.zip
sudo mv ngrok /usr/local/bin/
```

---

## 📥 Importar o Workflow

1. Abra o n8n em **http://localhost:5678**
2. Clique no menu **(≡)** no canto superior esquerdo
3. Selecione **Import from JSON**
4. Cole o conteúdo do arquivo `Atendente_WhatsApp_com_IA_(Twilio_+_Groq).json`
5. Clique em **Save**

---

## 🔑 Configurar as credenciais

### 1. Chave da API Groq

1. Acesse [console.groq.com](https://console.groq.com) → **API Keys** → **Create API Key**
2. Copie a chave gerada (começa com `gsk_`)
3. No n8n, abra o nó **"Gera Resposta (Groq)"**
4. Em **Headers** → campo `Authorization`, substitua `SUA_CHAVE_DE_API_GROQ_AQUI` por:
```
Bearer sua_chave_aqui
```

### 2. Twilio — Configurar o Sandbox

1. Crie uma conta gratuita em [twilio.com](https://twilio.com) (sem cartão)
2. No dashboard: **Messaging → Try it out → Send a WhatsApp message**
3. Adicione o número **+1 415 523 8886** na sua agenda e envie o código exibido na tela:
```
join <palavra-chave>
```
4. Você receberá a confirmação: *"You are all set!"*
5. Guarde seu **Account SID** (`ACxxx...`) e **Auth Token** — estão em **console.twilio.com** na página inicial

### 3. Credenciais Twilio no n8n

1. Abra o nó **"Envia Resposta (Twilio)"**
2. Na URL, substitua `SUA_ACCOUNT_SID` pelo seu Account SID
3. Em **Authentication → Basic Auth**, configure:
   - **Username**: Account SID (`ACxxx...`)
   - **Password**: Auth Token
4. Em **Body Parameters**, confirme:
   - `From`: `whatsapp:+14155238886`
   - `To`: `{{ $('Extrai Mensagem').item.json.de }}`
   - `Body`: `{{ $('Parse Resposta').item.json.resposta }}`

---

## 🌐 Expor o n8n com ngrok

O Twilio precisa de uma URL pública para enviar as mensagens ao n8n.

### 1. Configurar o token do ngrok

1. Acesse [dashboard.ngrok.com/get-started/your-authtoken](https://dashboard.ngrok.com/get-started/your-authtoken)
2. Copie seu token e rode:

```bash
ngrok config add-authtoken SEU_TOKEN_AQUI
```

### 2. Iniciar o túnel

```bash
ngrok http 5678
```

Copie a URL gerada na linha **Forwarding**:
```
Forwarding   https://abc123.ngrok-free.app -> http://localhost:5678
```

### 3. Configurar no Twilio

1. Acesse **Messaging → Try it out → Send a WhatsApp message → Sandbox settings**
2. No campo **"When a message comes in"**, cole:
```
https://abc123.ngrok-free.app/webhook/whatsapp-bot
```
3. Clique em **Save**

---

## ▶️ Ativar e testar

1. No n8n, clique em **Publish** no canto superior direito
2. Certifique-se que o status mostra **● Published**
3. Abra o WhatsApp e mande qualquer mensagem para **+1 415 523 8886**
4. O bot responderá automaticamente com IA!

---

## 📁 Estrutura do repositório

```
/
├── Atendente_WhatsApp_com_IA_(Twilio_+_Groq).json   # Workflow do n8n
├── demo-whatsapp.png                                 # Screenshot do bot em ação
├── demo-workflow.png                                 # Screenshot do workflow
└── README.md                                         # Este arquivo
```

---

## ⚠️ Observações importantes

- **Nunca suba suas chaves de API** para o GitHub — use variáveis de ambiente ou substitua por placeholders como `SUA_CHAVE_AQUI`
- O **sandbox do Twilio** é gratuito mas cada usuário precisa enviar o código de join manualmente
- O **ngrok gratuito** gera uma URL nova a cada reinício — atualize no Twilio sempre que reiniciar
- Para manter o bot ativo **24/7**, considere hospedar o n8n no [Render](https://render.com) gratuitamente com o [UptimeRobot](https://uptimerobot.com) para evitar que o serviço durma

---

## 🧑‍💻 Autor

Desenvolvido por **Mikael** como projeto de portfólio em automação com IA.

---

## 📄 Licença

MIT — livre para uso e modificação.
