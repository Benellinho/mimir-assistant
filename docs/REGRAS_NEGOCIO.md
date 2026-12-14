# Regras de negócio e casos de uso

## Regras de negócio propostas
- O Google Tasks será a fonte principal das tarefas; o SQLite armazenará lembretes locais, preferências e dados complementares.
- A agenda será usada para compromissos com horário. Não presumir que o Google Tasks ofereça todos os recursos de agendamento ou prioridade necessários.
- O modelo de IA interpreta intenções, mas serviços determinísticos validam e executam ações. A IA não controla diretamente o shell.
- Comandos ambíguos e ações destrutivas exigem confirmação.
- As cobranças devem respeitar horários, intervalos e limites configuráveis, permitindo iniciar, adiar ou dispensar a atividade.
- O estado da escuta, a política de saída de áudio, os horários de funcionamento e a permissão para cobranças proativas são controles independentes. A desativação da escuta não interrompe alarmes, lembretes ou temporizadores.
- Falhas de sincronização devem ser informadas, sem apresentar ações não confirmadas como concluídas.
- Lembretes vencidos durante desligamentos serão identificados ao retornar conforme a RN04.

## Casos de uso iniciais
| Comando ou evento | Resultado esperado |
| --- | --- |
| “O que preciso fazer hoje?” | Resumo de tarefas e compromissos |
| “Adicione uma tarefa para sexta-feira.” | Solicitar descrição se ausente e registrar tarefa após interpretar a data |
| “Me lembre de estudar às 19 horas.” | Registrar lembrete local persistente |
| “Comece uma sessão de foco de 50 minutos.” | Iniciar temporizador e avisar ao terminar |
| Horário de estudo planejado | Emitir aviso e oferecer início ou reagendamento |
| Acesso pelo celular | Consultar estado e ativar/desativar escuta |

## Regras propostas (a validar)
- RN01: aviso no horário planejado; primeira cobrança após 10 minutos, segunda após 25 minutos e terceira após 45 minutos. Máximo de três cobranças adicionais por ciclo; limite provisório de seis cobranças adicionais por tarefa por dia, contabilizando todos os ciclos; máximo provisório de três adiamentos por tarefa por dia. O limite global diário de cobranças proativas é configurável e inicialmente proposto em 12. Adiamentos não reiniciam contadores diários. Ao atingir um limite, interromper as cobranças proativas daquela tarefa e incluir a pendência na próxima revisão. A conclusão cancela imediatamente cobranças locais pendentes. Sem resposta, encerrar o ciclo sem inferir procrastinação. Durante foco, evitar interrupções não essenciais. Parâmetros sujeitos a ajuste no uso cotidiano.
- RN02: escuta do microfone, política de saída de áudio, horários de funcionamento e permissão para cobranças proativas são controles independentes. Desativar a escuta não desativa alarmes, lembretes ou temporizadores. Horários podem incluir pausa de cobranças durante foco. A matriz abaixo contém exemplos de configuração, não uma dependência entre escuta e áudio.

| Evento | Normal | Silencioso | Escuta desativada | Não perturbe |
|---|---|---|---|---|
| Alarme explícito | Áudio | Áudio | Conforme política de áudio vigente | Suprimido |
| Lembrete comum | Áudio | Painel | Conforme política de áudio vigente | Suprimido |
| Cobrança proativa | Áudio | Painel | Conforme política de áudio vigente | Suprimido |
| Final de sessão de foco | Áudio | Painel | Conforme política de áudio vigente | Suprimido |
| Comandos por voz | Ativo | Ativo | Inativo | Inativo |

O modo silencioso preserva alarmes explícitos configurados pelo usuário. O modo Não perturbe suprime notificações sonoras durante sua vigência. Registrar eventos suprimidos e tratá-los conforme a recuperação, sem disparo indiscriminado ao sair do modo. A exibição no painel não garante entrega ao celular com o navegador fechado; notificações push são possibilidade futura sujeita a validação.
- RN03: confirmações têm prazo provisório de 60 segundos. Cada sessão pode manter uma intenção pendente. Nova solicitação independente cancela a intenção anterior; respostas de esclarecimento da mesma intenção não iniciam nova operação. Confirmações expiradas ou canceladas não executam ações. Ações sensíveis exigem autorização pelo celular autenticado. Confirmação verbal não comprova identidade; a confirmação móvel deve estar vinculada à operação e aos parâmetros apresentados.
- RN05: foco persiste horário de início e término; após reinício, restaurar tempo restante ou registrar término sem duplicar aviso.
- RN06: planejamento diário apresenta até três prioridades, considerando prazos e agenda; usuário confirma alterações.
- RN07: datas relativas interpretadas no fuso local; solicitar esclarecimento quando ambíguas.
- RN08: manter contexto apenas da interação ativa; não executar ações por texto proveniente de tarefas ou agenda. A IA não pode ignorar ou substituir regras de autorização.

### RN04 — Recuperação de lembretes

Proposta inicial: lembretes vencidos há até 15 minutos podem ser apresentados uma única vez; lembretes mais antigos são agrupados no resumo. Respeitar os modos de funcionamento e não duplicar avisos registrados como entregues. Alarmes não podem ser garantidos enquanto o equipamento estiver desligado ou suspenso. A política permanece sujeita à validação.
