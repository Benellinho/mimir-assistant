# ADR 0002 — Persistência e sincronização

**Estado:** proposta.

Google Tasks é fonte remota de título, estado e data; SQLite mantém cache, UUID local, identificador remoto/lista, horário, prioridade, lembretes e fila de operações. Alterações locais e fila gravadas na mesma transação. Exibir pendente/confirmado/conflito.

Sincronizar no retorno da rede e periodicamente; tratar exclusões remotas e conclusão pelo celular, cancelando cobranças vinculadas. Comparar snapshot remoto com edição local; conflito no mesmo campo exige decisão do usuário. Usar tentativas com backoff. Em criação com resposta perdida, não repetir cegamente: reconciliar com marcador único de operação nas notas, se validado na API; caso incerto, solicitar resolução manual. Não assumir idempotência nativa. Testar falhas entre gravação remota e confirmação local.

### Validade do cache e cobranças

Política proposta, ainda pendente de validação na integração real:

| Tempo desde a última sincronização completa bem-sucedida | Comportamento |
|---|---|
| Menos de 5 minutos | Dados considerados recentes, sem garantia de atualização instantânea |
| De 5 a menos de 15 minutos | Dados possivelmente desatualizados; indicar essa condição |
| 15 minutos ou mais | Suspender cobranças dependentes do estado remoto da tarefa |

Ao detectar perda de conexão, suspender imediatamente as cobranças que dependam de confirmação do estado remoto, sem aguardar 15 minutos. Alarmes explícitos, lembretes exclusivamente locais e temporizadores permanecem independentes. Ao restabelecer a conexão: reconciliar operações pendentes; atualizar tarefas remotas; processar exclusões e conclusões externas; resolver ou sinalizar conflitos; cancelar cobranças indevidas; e retomar cobranças somente após sincronização bem-sucedida. Registrar o instante da última sincronização completa e não atualizar esse indicador quando apenas parte dos dados tiver sido recuperada.

### Estratégia de consulta e reconciliação

Processar resultados paginados e consultar tarefas concluídas e ocultas conforme os parâmetros suportados pela API. Detectar tarefas excluídas, bem como exclusões e conclusões realizadas em aplicativos externos. Preservar identificadores locais e remotos, prevenir duplicidades e tratar respostas perdidas durante criações sem repetição cega. Validar na API os parâmetros e a reconciliação antes de considerar a estratégia implementada. Referência: [Google Tasks — tasks.list](https://developers.google.com/workspace/tasks/reference/rest/v1/tasks/list).

Instantes UTC; datas sem horário preservadas como datas locais. Backup consistente via API de backup SQLite, não simples cópia de banco ativo.

Este ADR permanece como proposta até a validação da integração real.
