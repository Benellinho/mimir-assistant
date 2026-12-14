# ADR 0002 — Persistência e sincronização

**Estado:** proposta.

Google Tasks é fonte remota de título, estado e data; SQLite mantém cache, UUID local, identificador remoto/lista, horário, prioridade, lembretes e fila de operações. Alterações locais e fila gravadas na mesma transação. Exibir pendente/confirmado/conflito.

Sincronizar no retorno da rede e periodicamente; tratar exclusões remotas e conclusão pelo celular, cancelando cobranças vinculadas. Comparar snapshot remoto com edição local; conflito no mesmo campo exige decisão do usuário. Usar tentativas com backoff. Em criação com resposta perdida, não repetir cegamente: reconciliar com marcador único de operação nas notas, se validado na API; caso incerto, solicitar resolução manual. Não assumir idempotência nativa. Testar falhas entre gravação remota e confirmação local.

Instantes UTC; datas sem horário preservadas como datas locais. Backup consistente via API de backup SQLite, não simples cópia de banco ativo.
