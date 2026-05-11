# 🚀 Guia de Deploy

## Vercel (Frontend)

### Passo 1: Prepare o Frontend
\`\`\`bash
cd frontend
npm install
npm run build
\`\`\`

### Passo 2: Conecte ao Vercel
1. Acesse [vercel.com](https://vercel.com)
2. Clique em "New Project"
3. Selecione seu GitHub
4. Escolha o repositório \`mini-mercado-livre\`
5. Defina:
   - Framework Preset: Vite
   - Root Directory: \`frontend\`
   - Build Command: \`npm run build\`
   - Output Directory: \`dist\`

### Passo 3: Variáveis de Ambiente
Adicione no Vercel:
\`\`\`
VITE_API_URL=https://seu-backend-render.onrender.com
\`\`\`

## Render (Backend)

### Passo 1: Prepare o Backend
\`\`\`bash
cd backend
npm install
npm test # Opcional
\`\`\`

### Passo 2: Conecte ao Render
1. Acesse [render.com](https://render.com)
2. Clique em "New Web Service"
3. Conecte seu GitHub
4. Escolha o repositório
5. Configure:
   - Name: \`mini-mercado-live-api\`
   - Runtime: Node
   - Root Directory: \`backend\`
   - Build Command: \`npm install\`
   - Start Command: \`npm start\`
   - Plan: Free

### Passo 3: Variáveis de Ambiente
Adicione no Render:
\`\`\`
NODE_ENV=production
PORT=3000
FRONTEND_URL=https://seu-frontend-vercel.vercel.app
ADMIN_USER=fabricio
ADMIN_PASS=sua_senha_segura
\`\`\`

## MongoDB Atlas (Banco de Dados - Opcional)

### Passo 1: Crie Cluster
1. Acesse [mongodb.com/cloud/atlas](https://mongodb.com/cloud/atlas)
2. Crie uma conta gratuita
3. Novo Project
4. Build Cluster (escolha Free)
5. Aguarde deploy (3-5 minutos)

### Passo 2: Conex
1. Clique em "Connect"
2. Escolha "Drivers"
3. Copie a string de conexão
4. Substitua \`<password>\` e \`<dbname>\`
5. Adicione no Render:
\`\`\`
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/mini-mercado
\`\`\`

## ✅ Verificação Final

- [ ] Frontend acessível em \`https://seu-frontend.vercel.app\`
- [ ] Backend respondendo em \`https://seu-backend.onrender.com/api/health\`
- [ ] Login funcionando
- [ ] Upload de imagens funcionando
- [ ] PIX gerando corretamente

## 🔗 URLs Importantes

- Vercel Dashboard: https://vercel.com/dashboard
- Render Dashboard: https://dashboard.render.com
- MongoDB Atlas: https://cloud.mongodb.com

---

**Dica**: Guarde suas URLs finais em um lugar seguro!
