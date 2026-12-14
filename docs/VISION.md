# Visão e escopo

## Visão do projeto
Transformar um notebook secundário em um assistente virtual dedicado, capaz de auxiliar na organização pessoal e acadêmica, registrar tarefas, acompanhar compromissos, emitir lembretes e incentivar a execução de atividades planejadas.

O projeto prioriza a redução da carga mental e da procrastinação, sem criar mais uma plataforma de organização que precise ser administrada manualmente. O notebook será a central de processamento e interação por voz; o celular será o painel de controle.

## Objetivos
- Interagir por voz em português brasileiro.
- Executar inteligência artificial localmente, sem APIs pagas obrigatórias.
- Integrar tarefas e compromissos ao Google Tasks e Google Calendar.
- Emitir avisos e cobranças proativas em horários configuráveis.
- Permitir controle pelo celular, inicialmente na rede local.
- Manter alarmes, configurações e dados essenciais após reinicializações.
- Disponibilizar uma versão utilizável antes do início do semestre de 2027.

## Ambiente de execução
| Componente | Especificação |
| --- | --- |
| Processador | Intel Core i5-8300H (4 núcleos / 8 threads) |
| Memória RAM | 8 GB |
| GPU dedicada | NVIDIA GeForce GTX 1050, 4 GB |
| GPU integrada | Intel UHD Graphics 630 |
| SSD | 119 GB |
| HDD | 932 GB |
| Sistema operacional planejado | Linux Mint Xfce, 64 bits |

O SSD será utilizado para o sistema, aplicação, banco ativo e modelos frequentes. O HDD será destinado principalmente a backups e arquivos de maior volume. O aproveitamento da GPU e o consumo simultâneo dos componentes serão validados na máquina real.

## Escopo da versão 1.0
### P0 — Essencial

- Comandos e respostas por voz em português.
- Interpretação de linguagem natural por IA local.
- Criação, consulta e conclusão de tarefas no Google Tasks.
- Consulta de compromissos no Google Calendar.
- Alarmes e lembretes persistentes.
- Planejamento diário e cobranças configuráveis.
- Sessões de foco com temporizador.
- Silêncio básico, horários e limites de cobrança.
- Ativação e desativação da escuta pelo celular.
- Inicialização automática do serviço.
- Ausência de custos obrigatórios de software ou APIs.

### P1 — Importante

- Memória de preferências e rotina.
- Revisão semanal.
- Perfis avançados de silêncio e horários.
- Painel mobile de configurações e histórico.
- Backup automático e estatísticas básicas.

O procedimento manual de backup e a restauração verificada são obrigatórios para a versão 1.0; a automatização periódica permanece P1.

### P2 — Fora do escopo inicial

- Interface gráfica elaborada no notebook.
- Automação residencial e reconhecimento de presença.
- Acesso remoto fora da rede local e Wake-on-LAN.
- Memória semântica avançada e múltiplos agentes.
- Controle de outros computadores.

## Indicadores de utilidade
Durante duas semanas de uso, registrar tarefas planejadas/concluídas, lembretes perdidos e cobranças dispensadas. Comparar com uma semana de referência; metas pessoais serão definidas com o usuário. A coleta inicial poderá ser manual, sem depender da implementação completa de estatísticas.
