#🤖 ATSIM-DB - Database para Discord.js

Uma database simples e otimizada para bots Discord.js - sem SQLite, sem compilação nativa!

✨ Características Especiais para Discord

🤖 Feito para Discord.js - funções específicas para bots

👥 Sistema de usuários completo - moedas, XP, levels, daily rewards

🏰 Configurações por servidor - prefix personalizado, canais, auto-role

🏆 Rankings automáticos - top moedas e levels

⚡ Cache inteligente - performance otimizada

💾 Backup automático - seus dados sempre seguros

📦 Zero dependências - apenas JavaScript puro

🆕 Novas funções - getAllUsers, getAllGuilds, getAllData, getAllCustomData



---

📥 Instalação

npm install atsim-db


---

🚀 Uso Rápido no seu Bot

const { Client, GatewayIntentBits } = require('discord.js');
const db = require('atsim-db');

const client = new Client({ 
    intents: [GatewayIntentBits.Guilds, GatewayIntentBits.GuildMessages, GatewayIntentBits.MessageContent] 
});

client.on('messageCreate', async (message) => {
    if (message.author.bot) return;
    
    const prefix = db.getPrefix(message.guild.id);

    if (!message.content.startsWith(prefix)) {
        // Adicionar XP por mensagem
        const xpResult = db.addXP(message.author.id, 5);
        if (xpResult.levelUp) {
            message.reply(`🎉 Parabéns! Você subiu para o **Level ${xpResult.newLevel}**!`);
        }
        return;
    }
    
    const args = message.content.slice(prefix.length).trim().split(/ +/);
    const command = args.shift().toLowerCase();
    
    if (command === 'coins') {
        const user = db.getUser(message.author.id);
        const coins = user?.coins || 0;
        message.reply(`💰 Você tem **${coins}** moedas!`);
    }

    if (command === 'daily') {
        const reward = db.claimDaily(message.author.id);
        if (reward > 0) {
            message.reply(`✅ Você recebeu **${reward}** moedas do daily!`);
        } else {
            message.reply(`⏳ Você já coletou seu daily. Tente novamente mais tarde.`);
        }
    }
});


---

📚 API Completa

Operações Básicas

db.get(key);        // Pega valor genérico
db.set(key, value); // Define valor genérico
db.delete(key);     // Deleta chave genérica


---

Sistema de Usuários

db.getUser(userId);               // Pega dados do usuário
db.addCoins(userId, amount);      // Adiciona moedas
db.setUser(userId, userData);     // Atualiza dados do usuário
db.addXP(userId, xpAmount);       // Adiciona XP e calcula level up
db.checkDaily(userId);            // Verifica daily
db.claimDaily(userId);            // Reivindica daily reward
db.getAllUsers();                 // Retorna todos os usuários


---

Sistema de Servidores (Guilds)

db.getGuild(guildId);             // Pega dados de um servidor
db.setGuild(guildId, guildData);  // Define dados de um servidor
db.getPrefix(guildId);            // Pega prefix
db.setPrefix(guildId, prefix);    // Define prefix
db.getAllGuilds();                // Retorna todos os servidores


---

Rankings

db.getCoinRanking(limit);  // Ranking por moedas
db.getLevelRanking(limit); // Ranking por level/XP


---

Configurações e Dados Gerais

db.getBotConfig(key);       // Pega configuração do bot
db.setBotConfig(key, value);// Define configuração do bot
db.getAllData(category);    // Pega todos os dados de uma categoria (users, guilds, data, bot_config)
db.getAllCustomData();      // Pega todos os dados da seção 'data'
db.getStats();              // Estatísticas gerais da database
db.backup(path);            // Backup manual
db.clearCache();            // Limpa cache


---

💾 Estrutura da Database

{
  "users": {
    "user123": {
      "id": "user123",
      "coins": 150,
      "xp": 200,
      "level": 3,
      "daily_claimed": "2025-09-18T12:00:00.000Z",
      "commands_used": 10,
      "created_at": "2025-09-01T00:00:00.000Z",
      "last_seen": "2025-09-18T12:00:00.000Z"
    }
  },
  "guilds": {
    "guild123": {
      "id": "guild123",
      "prefix": "!",
      "welcome_channel": "123456789",
      "log_channel": "987654321",
      "auto_role": "Member",
      "disabled_commands": [],
      "created_at": "2025-09-01T00:00:00.000Z",
      "last_updated": "2025-09-18T12:00:00.000Z"
    }
  },
  "data": {
    "config_theme": "dark",
    "custom_key": "valor"
  },
  "bot_config": {
    "prefix": "!",
    "status": "online",
    "activity": "Olhando vocês 👀"
  },
  "created_at": "2025-09-01T00:00:00.000Z",
  "last_updated": "2025-09-18T12:00:00.000Z"
}


---

🔧 Configuração Avançada

const AtsimDB = require('atsim-db');

const customDB = new AtsimDB({
    dbPath: './custom_database.json',
    backupPath: './custom_backup.json',
    autoBackup: true,
    cacheTimeout: 10000 // 10 segundos
});

customDB.set('test', 'valor');


