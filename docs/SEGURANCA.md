# Segurança, privacidade e recuperação

## Painel e credenciais
- Restringir à rede local, firewall, autenticação e HTTPS com certificado confiável no celular; sem encaminhamento público de portas. Sessões com expiração, revogação, cookies Secure/HttpOnly/SameSite e proteção CSRF. Não expor Ollama diretamente.
- Recusar solicitações não autenticadas, expirar e revogar sessões, impedir reutilização de autorizações expiradas e não expor informações sensíveis em logs.
- Segredos fora do Git, permissões restritas no Linux, escopos mínimos. Não registrar tokens em logs.
- Áudio bruto não persistido por padrão; transcrições desativadas por padrão. Histórico opcional com exclusão pelo usuário e retenção inicial proposta de 30 dias.

## Backup e instalação
**P0:** executar e verificar procedimento manual de backup e restauração antes de instalar o Linux e antes do lançamento. Inventariar SSD/HDD e partições, copiar dados para mídia independente, verificar integridade e restaurar amostra antes de formatar. Testar Linux por USB, preparar mídia de recuperação Windows e preservar chaves necessárias. Não apagar discos antes de confirmar backup.

## Operação
**P1:** automatizar backups periódicos. A política futura proposta é backup diário consistente do SQLite, retenção de sete cópias diárias e quatro semanais. O HDD interno é cópia local, não proteção suficiente contra perda completa do equipamento; manter também cópia periódica em mídia independente. Proteger dados sensíveis e testar restauração. Em energia AC, impedir suspensão durante horário ativo; validar tampa, ventilação e bateria; desligamento seguro em bateria crítica. Testar recuperação após queda de energia; partida automática depende do firmware.

## Recuperação de falhas
- **Armazenamento cheio ou falha de gravação:** informar a falha, preservar os dados existentes e não confirmar a operação como concluída. Suspender novas operações de escrita que não possam ser persistidas com segurança.
- **Banco SQLite corrompido:** não apagar nem recriar automaticamente o banco. Preservar uma cópia para diagnóstico, informar o usuário e oferecer restauração controlada de backup.
- **Backup inválido:** não substituir a única cópia conhecida como válida; sinalizar a falha e solicitar nova cópia verificada.
- **Falha de autenticação Google:** informar a indisponibilidade, preservar operações locais e solicitar reautenticação quando apropriado. Não executar cobranças que dependam de estado remoto não confirmado.
- **Reinicializações repetidas do serviço:** limitar tentativas, registrar diagnóstico sem segredos e evitar ciclo de reinício contínuo.

Esses comportamentos são requisitos propostos e ainda não foram implementados ou validados.

## Autorização de comandos por voz

Autenticação biométrica de voz não faz parte da versão inicial. A classificação abaixo é proposta e deve ser validada:

| Operação | Autorização |
|---|---|
| Consultar horário | Livre |
| Iniciar temporizador simples | Livre |
| Criar tarefa simples | Livre |
| Consultar dados pessoais da agenda ou tarefas | Autorização pelo celular |
| Concluir tarefa | Confirmação verbal para evitar erro de interpretação, dentro de sessão autorizada |
| Excluir tarefa | Confirmação da operação pelo celular |
| Excluir múltiplas tarefas | Confirmação da operação pelo celular |
| Exportar dados pessoais | Celular autenticado |
| Alterar configurações de segurança | Celular autenticado |
| Alterar credenciais | Celular autenticado |

Sessões autorizadas pelo celular têm validade limitada e podem ser revogadas. Uma sessão de voz autorizada não identifica biometricamente quem fala; qualquer pessoa próxima pode falar durante sua vigência. Operações destrutivas ou sensíveis exigem autorização específica pelo celular mesmo durante uma sessão autorizada. Evitar ler informações privadas em voz alta sem autorização. Confirmação verbal reduz erros de interpretação, mas não comprova identidade.

## Licenças
Inventariar versões e licenças separadas de código, modelos e vozes antes de publicar. Licença do projeto ainda indefinida. Verificar restrições de redistribuição de openWakeWord e Piper.
