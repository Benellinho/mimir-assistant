# Cronograma e backlog

## Roadmap
| Período | Entrega |
| --- | --- |
| 14–20/12/2026 | Requisitos e escopo |
| 21–27/12/2026 | Backup e preparação do Linux |
| 28/12/2026–03/01/2027 | Provas de conceito de IA, voz e desempenho |
| 04–10/01/2027 | Arquitetura e núcleo por texto |
| 11–17/01/2027 | Persistência, alarmes e lembretes |
| 18–24/01/2027 | Google Tasks e Calendar |
| 25–31/01/2027 | Comunicação por voz |
| 01–07/02/2027 | Integração da IA local |
| 08–14/02/2027 | Sistema proativo e foco |
| 15–21/02/2027 | Controle pelo celular |
| 22–28/02/2027 | Integração e correções |
| 01–07/03/2027 | Testes de uso cotidiano |
| 08–14/03/2027 | Estabilização e documentação |
| **15/03/2027** | **Versão 1.0** |

Cronograma provisório, sujeito à disponibilidade semanal e aos resultados das provas de conceito.

Para avaliar utilidade, reservar a semana de referência de 15/02 a 21/02, a primeira semana de uso de 22/02 a 28/02 e a segunda semana de uso de 01/03 a 07/03. Estabilização de 08/03 a 14/03. Esse período pressupõe uma versão suficientemente funcional até 22/02; se isso não ocorrer, registrar o atraso e não declarar a avaliação concluída.

## Backlog imediato
- [x] Escolher nome definitivo: MIMIR.
- [x] Preparar documentação inicial.
- [x] Realizar primeira auditoria documental.
- [x] Preparar documentação v0.2.
- [x] Criar repositório no GitHub.
- [x] Configurar Git e branches `main` e `develop`.
- [x] Instalar e autenticar GitHub CLI.
- [x] Criar e vincular GitHub Projects ao repositório.
- [x] Realizar segunda auditoria documental.
- [x] Atualizar documentação v0.3 após revisão efetiva dos arquivos.
- [ ] Configurar labels e milestones.
- [ ] Criar issues e organizar backlog.
- [x] Revisar requisitos e regras de negócio na documentação v0.3.
- [ ] Realizar e verificar backup e restauração; testar Linux por mídia inicializável antes de instalar.
- [ ] Validar Wi-Fi, áudio, microfone, suspensão e drivers NVIDIA.
- [ ] Testar Ollama e modelos pequenos; comparar llama.cpp somente se necessário.
- [ ] Medir RAM, VRAM, temperatura e latência com IA e áudio simultâneos.
- [ ] Testar transcrição, síntese e ativação em português.
- [ ] Validar autenticação Google e limitações das APIs.
- [ ] Definir arquitetura final, estrutura de pastas e ambiente Python.
- [ ] Implementar o primeiro fluxo de tarefa e lembrete por texto.

## Riscos e decisões pendentes
| Risco | Mitigação proposta |
| --- | --- |
| RAM ou GPU insuficientes | Modelos menores, quantização e processamento sob demanda |
| Ativação por voz pouco confiável em português | Avaliar alternativas e manter ativação manual como contingência |
| OAuth ou sincronização instável | Testar cedo, sinalizar falhas e manter lembretes locais independentes |
| Excesso de notificações | Limites configuráveis e revisão durante o uso real |
| Notebook desligado ou suspenso | Definir horários de funcionamento e recuperação de avisos vencidos |
| Escopo excessivo | Priorizar P0 e preservar as semanas de testes |

Ainda estão pendentes: disponibilidade semanal, modelo de IA, política detalhada de cobranças, estratégia de sincronização offline e metas de desempenho. Nenhuma integração foi implementada ou validada até o momento.

## Dependências e esforço
Backup verificado → Linux → PoCs → arquitetura consolidada → núcleo → persistência → Google/voz → IA → proatividade → celular → testes. Disponibilidade de 6–10 h/semana permanece hipótese não confirmada pelo usuário. Diferenciar horas de trabalho de períodos de observação ou uso cotidiano.

Estimativa preliminar de esforço, ainda não validada e a reavaliar após as PoCs:

| Entrega | Horas estimadas |
|---|---:|
| Documentação e organização do projeto | 4 |
| Backup e preparação do Linux | 6 |
| Provas de conceito | 12 |
| Arquitetura e núcleo | 8 |
| Persistência e agendamento | 9 |
| Integrações Google | 12 |
| Comunicação por voz | 10 |
| Integração com IA | 8 |
| Sistema proativo | 8 |
| Painel mobile e segurança | 10 |
| Testes e estabilização | 13 |
| Contingência | 15 |
| **Total estimado** | **115** |

As 115 horas estimam esforço de execução, não o tempo corrido necessário para as semanas de observação e utilização cotidiana. Antecipar OAuth e ativação de voz nas PoCs. Se faltar tempo, adiar P1/P2, não segurança nem confiabilidade.

## Entregas
v0.1 texto; v0.2 tarefas e lembretes; v0.3 voz; v0.4 IA; v0.5 proatividade; v0.6 celular; v0.9 testes; v1.0 em 15/03/2027.
