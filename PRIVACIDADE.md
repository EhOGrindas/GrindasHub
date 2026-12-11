# Privacidade e segurança

Resumo baseado na implementação da versão 1.38.1; não é uma auditoria de segurança.

- A HUD armazena configurações, caches e diagnósticos em `%APPDATA%\HUD Boss BDO`. Revise esses arquivos antes de compartilhar. A desinstalação preserva as configurações.
- A detecção de skills usa um hook de teclado/mouse e verifica o foco do jogo antes de processar comandos para os temporizadores. O atalho instalado solicita privilégios administrativos.
- Recursos online consultam serviços externos, que podem receber dados técnicos de conexão e consultas necessárias ao recurso.
- A transmissão opcional usa WebRTC/PeerJS e pode passar por servidores TURN. Qualquer pessoa com a chave ativa pode entrar sem aprovação individual. Compartilhe apenas com pessoas de confiança.
- A compatibilidade com o anticheat não está confirmada. Consulte as regras da Pearl Abyss.
- O instalador não possui assinatura Authenticode. Verifique o SHA-256 publicado e não desative proteções do Windows.
