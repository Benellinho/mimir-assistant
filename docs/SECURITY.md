# Segurança, privacidade e recuperação

## Painel e credenciais
- Restringir à rede local, firewall, autenticação e HTTPS com certificado confiável no celular; sem encaminhamento público de portas. Sessões com expiração, revogação, cookies Secure/HttpOnly/SameSite e proteção CSRF. Não expor Ollama diretamente.
- Segredos fora do Git, permissões restritas no Linux, escopos mínimos. Não registrar tokens em logs.
- Áudio bruto não persistido por padrão; transcrições desativadas por padrão. Histórico opcional com exclusão pelo usuário e retenção inicial proposta de 30 dias.

## Backup e instalação
Inventariar SSD/HDD e partições, copiar dados para mídia independente, verificar integridade e restaurar amostra antes de formatar. Testar Linux por USB, preparar mídia de recuperação Windows e preservar chaves necessárias. Não apagar discos antes de confirmar backup.

## Operação
Backup diário consistente do SQLite, retenção proposta de sete diários e quatro semanais, HDD como cópia local e mídia independente periódica; proteger dados sensíveis e testar restauração. Em energia AC, impedir suspensão durante horário ativo; validar tampa, ventilação e bateria; desligamento seguro em bateria crítica. Testar recuperação após queda de energia; partida automática depende do firmware.

## Licenças
Inventariar versões e licenças separadas de código, modelos e vozes antes de publicar. Licença do projeto ainda indefinida. Verificar restrições de redistribuição de openWakeWord e Piper.
