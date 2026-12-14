# Critérios de aceitação

Todos pendentes; execução real obrigatória.

| RF | Teste de aceitação |
|---|---|
| RF01 | Executar pelo menos 30 tentativas distribuídas entre 0,5 m, 1 m e 3 m; obter pelo menos 27 ativações corretas (90%) e no máximo uma falsa ativação em 8 h. Registrar condições e ruído, medir acertos e falsos acionamentos separadamente e testar ativação manual como contingência. |
| RF02 | Reconhecer >=90% dos 30 comandos de teste. |
| RF03 | Ouvir e compreender 20 respostas pt-BR. |
| RF04 | Interpretar comandos naturais locais; rejeitar intenção inválida; sem LLM manter comandos básicos. |
| RF05 | Criar, consultar, concluir e sincronizar tarefas; testar offline, edições/conclusões/exclusões externas, tarefas concluídas e ocultas, exclusões, paginação, validade do cache, suspensão de cobranças com estado remoto desatualizado, reconciliação, conflitos, respostas perdidas e prevenção de duplicidades. |
| RF06 | Consultar eventos recorrentes, simultâneos, cancelados e de dia inteiro corretamente. |
| RF07 | Criar, cancelar e disparar alarmes offline; reiniciar e recuperar vencidos sem duplicação; validar modos silencioso e Não perturbe, inclusive sem disparo indiscriminado ao sair destes modos. |
| RF08 | Resumo diário com tarefas, agenda e até três prioridades. |
| RF09 | Testar aviso e cobranças nos intervalos propostos; comprovar limites por ciclo, por tarefa/dia e global diário, limite de adiamentos, não reinício de contadores, cancelamento na conclusão e inclusão de pendências na revisão ao atingir limites. |
| RF10 | Iniciar, encerrar e recuperar foco após reinício sem IA. |
| RF11 | Celular autenticado consulta estado e controla escuta sem cancelar alarmes; testar recusa de acesso não autenticado, expiração, revogação e rejeição de autorizações expiradas. |
| RF12 | Reiniciar notebook e validar serviço, áudio e recuperação de falha. |
| RF15 | Testar cada evento da matriz RN02 nos modos Normal, Silencioso, Escuta desativada e Não perturbe; validar separação entre escuta, política de áudio, horários e permissão para cobranças. |

## Critérios não funcionais

| Requisito | Critério de aceitação |
|---|---|
| RNF01 | Executar todas as funcionalidades obrigatórias sem contratação de APIs ou software pago. |
| RNF02 | Medir RAM, VRAM, temperatura, swap e latência durante operação simultânea, conforme metas ratificadas pelas PoCs. |
| RNF03 | Desconectar a internet e comprovar funcionamento de alarmes, temporizadores e lembretes locais. |
| RNF04 | Reiniciar o serviço e o equipamento, preservar dados confirmados e executar restauração de backup verificado. |
| RNF05 | Comprovar ativação local, ausência de gravações brutas persistidas por padrão e interrupção da captura quando desativada. |
| RNF06 | Testar autenticação, HTTPS, acesso não autorizado, expiração, revogação, autorização de operações sensíveis e proteção de credenciais. |
| RNF07 | Desativar ou substituir o componente de IA sem impedir a execução das funções determinísticas essenciais. |
| RNF08 | Simular falhas e verificar logs úteis sem exposição de tokens ou informações pessoais desnecessárias. |
| RNF09 | Simular falhas do serviço, armazenamento cheio e corrupção de banco, verificando diagnóstico, reinício limitado e recuperação segura. |
| RNF10 | Validar interpretação de datas relativas em America/Sao_Paulo, persistência de instantes em UTC e preservação de datas sem horário. |

A versão 1.0 exige aprovação de todos os P0 e requisitos não funcionais aplicáveis. Metas numéricas provisórias devem ser ratificadas após PoCs. Todos os testes permanecem pendentes; não considerar a versão 1.0 aprovada sem executar os testes obrigatórios.
