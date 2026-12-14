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
| RF17 | Configurar perfis avançados de silêncio e avisos | P1 |
| RF16 | Realizar backup dos dados locais | P1 |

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

Metas numéricas de latência, memória e qualidade de voz serão definidas após os testes de desempenho.

## Complementos
- RF05: consultar cache e registrar operações pendentes offline; distinguir confirmação local da remota.
- RF06: consulta somente leitura, incluindo ocorrências recorrentes, eventos de dia inteiro e simultâneos; excluir cancelados.
- RF07/RF10/RF11: alarmes, temporizadores e controle de escuta independentes do LLM.
- RNF09: recuperar falhas com diagnóstico e reinício limitado.
- RNF10: usar America/Sao_Paulo para interpretação local e UTC para instantes persistidos.
- Ver critérios em [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md).
