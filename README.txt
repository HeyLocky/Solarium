=============================
  BOT-WHATSAPP - Instruções
=============================

INSTALAÇÃO:
-----------
1. Instale o Node.js (versão 18 ou superior)
2. Abra a pasta no terminal
3. Execute: npm install
4. Execute: node bot.js
5. Escaneie o QR Code com o WhatsApp

COMANDOS DO BOT:
----------------
+valor     → Adiciona um gasto (ex: +50,90)
!gastos    → Mostra os gastos totais do mês
!reset     → Zera o total
!solarium  → Mensagem de boas-vindas

OBSERVAÇÕES:
------------
- Os gastos ficam salvos no arquivo dados.json
- A sessão do WhatsApp fica salva na pasta .wwebjs_auth
- Após o primeiro login não precisa escanear de novo

PARA RODAR 24/7:
----------------
- Railway.app (gratuito): conecte o repositório e faça deploy
- Render.com (gratuito): crie um Web Service com o comando "node bot.js"
- VPS/Servidor: use "pm2 start bot.js" para manter rodando
