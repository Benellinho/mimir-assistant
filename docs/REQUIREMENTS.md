# Requisitos

## Requisitos funcionais preliminares
| ID | Requisito | Prioridade |
| --- | --- | --- |
| RF01 | Detectar ativação e captar comandos de voz | P0 |
| RF02 | Transcrever comandos em português | P0 |
| RF03 | Responder por voz | P0 |
| RF04 | Interpretar comandos naturais e encaminhar ações permitidas | P0 |
| RF05 | Criar, consultar e concluir tarefas sincronizadas | P0 |
| RF06 | Consultar compromissos da agenda | P0 |
| RF07 | Criar, cancelar e disparar lembretes persistentes | P0 |
| RF08 | Apresentar resumo diário e prioridades | P0 |
| RF09 | Cobrar atividades planejadas e permitir adiamento | P0 |
| RF10 | Iniciar e encerrar sessões de foco | P0 |
| RF11 | Controlar a escuta e consultar o estado pelo celular | P0 |
| RF12 | Iniciar automaticamente com o sistema | P0 |
| RF13 | Armazenar preferências e histórico | P1 |
| RF14 | Realizar revisão semanal | P1 |
| RF15 | Configurar silêncio básico, horários e limites de avisos | P0 |
| RF16 | Realizar backup dos dados locais | P1 |
| RF17 | Configurar perfis avançados de silêncio e avisos | P1 |

RF16 corresponde à automatização de backup (P1). Para a versão 1.0, o procedimento manual de backup e restauração verificado é obrigatório conforme [SECURITY.md](SECURITY.md).

MVP: produto mínimo viável.

## Requisitos não funcionais
| ID | Requisito |
| --- | --- |
| RNF01 | Não exigir custos de software, IA ou APIs. Energia e internet não estão incluídas nessa restrição. |
| RNF02 | Operar dentro dos recursos disponíveis, sem consumo excessivo de memória ou temperaturas elevadas. |
| RNF03 | Executar lembretes locais mesmo sem internet, quando o notebook estiver ligado e o serviço ativo. |
| RNF04 | Recuperar configurações e lembretes após reinicialização. |
| RNF05 | Processar a ativação de voz localmente; não armazenar áudio bruto por padrão. |
| RNF06 | Proteger credenciais OAuth, autenticar o painel e não expor serviços diretamente à internet. |
| RNF07 | Separar lógica de negócio, integrações e modelo de IA, permitindo substituições. |
| RNF08 | Registrar erros sem expor segredos ou informações pessoais desnecessárias. |
| RNF09 | Recuperar falhas com diagnóstico e reinício limitado, sem perda ou sobrescrita insegura de dados. |
| RNF10 | Usar America/Sao_Paulo para interpretação local e UTC para instantes persistidos, preservando datas sem horário. |

Metas numéricas de latência, memória e qualidade de voz serão definidas após os testes de desempenho.

## Complementos
- RF01: critérios provisórios para palavra de ativação estão em [TECHNICAL_VALIDATION.md](TECHNICAL_VALIDATION.md); alternativa manual como contingência e alternativa por voz a avaliar.
- RF05: consultar cache, registrar operações pendentes offline, distinguir confirmação local da remota, aplicar validade do cache, reconciliar alterações externas e sinalizar conflitos.
- RF06: consulta somente leitura, incluindo ocorrências recorrentes, eventos de dia inteiro e simultâneos; excluir cancelados.
- RF07/RF10/RF11: alarmes, temporizadores e controle de escuta independentes do LLM.
- RF09: aplicar limites diários de cobranças e adiamentos definidos provisoriamente na RN01.
- RF11: painel com autenticação e sessões revogáveis.
- RF15: escuta, política de saída de áudio e cobranças proativas independentes.
- RNF04: exigir restauração verificada de dados essenciais.
- RNF06: autorizar operações sensíveis e proteger o painel conforme [SECURITY.md](SECURITY.md).
- RNF09: tratar armazenamento cheio, falha de gravação e corrupção do banco com recuperação controlada.
- Ver critérios em [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md).
