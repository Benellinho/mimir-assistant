# Critérios de aceitação

Todos pendentes; execução real obrigatória.

| RF | Teste de aceitação |
|---|---|
| RF01 | Ativar por voz em português e medir falsos acionamentos; alternativa manual testada. |
| RF02 | Reconhecer >=90% dos 30 comandos de teste. |
| RF03 | Ouvir e compreender 20 respostas pt-BR. |
| RF04 | Interpretar comandos naturais locais; rejeitar intenção inválida; sem LLM manter comandos básicos. |
| RF05 | Criar, consultar, concluir e sincronizar; testar offline, edição externa, exclusão e resposta perdida sem duplicação. |
| RF06 | Consultar eventos recorrentes, simultâneos, cancelados e de dia inteiro corretamente. |
| RF07 | Criar, cancelar e disparar alarmes offline; reiniciar e recuperar vencidos sem duplicação. |
| RF08 | Resumo diário com tarefas, agenda e até três prioridades. |
| RF09 | Testar aviso, adiamento, conclusão e limite de cobranças. |
| RF10 | Iniciar, encerrar e recuperar foco após reinício sem IA. |
| RF11 | Celular autenticado consulta estado e controla escuta sem cancelar alarmes. |
| RF12 | Reiniciar notebook e validar serviço, áudio e recuperação de falha. |
| RF15 | Silenciar áudio, limitar avisos e respeitar horários. |
| RNF01–10 | Verificar ausência de API paga, métricas PoC, persistência, segurança, modularidade, logs e fuso. |

A versão 1.0 exige aprovação de todos os P0 e requisitos não funcionais aplicáveis. Metas numéricas provisórias devem ser ratificadas após PoCs, sem marcar testes como aprovados antecipadamente.
