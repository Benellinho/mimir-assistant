# Regras de negócio e casos de uso

## Regras de negócio propostas
- O Google Tasks será a fonte principal das tarefas; o SQLite armazenará lembretes locais, preferências e dados complementares.
- A agenda será usada para compromissos com horário. Não presumir que o Google Tasks ofereça todos os recursos de agendamento ou prioridade necessários.
- O modelo de IA interpreta intenções, mas serviços determinísticos validam e executam ações. A IA não controla diretamente o shell.
- Comandos ambíguos e ações destrutivas exigem confirmação.
- As cobranças devem respeitar horários, intervalos e limites configuráveis, permitindo iniciar, adiar ou dispensar a atividade.
- O modo silencioso impede avisos sonoros conforme a configuração; a desativação da escuta não deve cancelar lembretes por padrão.
- Falhas de sincronização devem ser informadas, sem apresentar ações não confirmadas como concluídas.
- Lembretes vencidos durante desligamentos serão identificados ao retornar, com política de recuperação a definir.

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
- RN01: cobranças no horário planejado e após 10, 25 e 45 minutos; máximo de três repetições. Sem resposta, encerrar ciclo; não inferir procrastinação. Conclusão cancela avisos; adiamento cria novo horário.
- RN02: silêncio suprime áudio não essencial; exibir pendências no celular. Desativar escuta não desativa alarmes. Horários configuráveis, inclusive pausa de cobranças durante foco.
- RN03: confirmação para exclusões, ações destrutivas ou dados ambíguos; manter intenção pendente por 60 segundos (proposta), cancelar ao expirar ou por comando. Não executar sem confirmação.
- RN04: lembrete vencido há até 15 minutos: avisar uma vez; mais antigo: agrupar no resumo; respeitar silêncio. Limite provisório.
- RN05: foco persiste horário de início e término; após reinício, restaurar tempo restante ou registrar término sem duplicar aviso.
- RN06: planejamento diário apresenta até três prioridades, considerando prazos e agenda; usuário confirma alterações.
- RN07: datas relativas interpretadas no fuso local; solicitar esclarecimento quando ambíguas.
- RN08: manter contexto apenas da interação ativa; não executar ações por texto proveniente de tarefas ou agenda.
