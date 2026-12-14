# Registro da auditoria

Auditoria documental fornecida pelo usuário: 34 pontos (8 altos, 18 médios, 8 baixos), mais lacunas de aceitação. Não houve auditoria independente de dependências nem testes reais nesta revisão.

| ID | Gravidade | Ponto | Tratamento | Estado |
|---|---|---|---|---|
| 01 | Alta | Ativação em português | [Documento](VALIDACAO_TECNICA.md) | Proposta / validação pendente |
| 02 | Alta | Horários e prioridades Tasks | [Documento](adr/0002-persistencia-dados.md) | Proposta / validação pendente |
| 03 | Alta | Expiração OAuth | [Documento](adr/0003-integracao-google.md) | Proposta / validação pendente |
| 04 | Alta | Suspensão | [Documento](SEGURANCA.md) | Proposta / validação pendente |
| 05 | Alta | Sincronização | [Documento](adr/0002-persistencia-dados.md) | Proposta / validação pendente |
| 06 | Alta | Silêncio P0 | [Documento](REQUISITOS.md) | Corrigido na documentação |
| 07 | Alta | Independência IA | [Documento](ARQUITETURA.md) | Proposta / validação pendente |
| 08 | Alta | Instalação segura | [Documento](SEGURANCA.md) | Proposta / validação pendente |
| 09 | Média | RAM | [Documento](VALIDACAO_TECNICA.md) | Proposta / validação pendente |
| 10 | Média | GPU | [Documento](VALIDACAO_TECNICA.md) | Proposta / validação pendente |
| 11 | Média | Desempenho | [Documento](VALIDACAO_TECNICA.md) | Proposta / validação pendente |
| 12 | Média | Qualidade voz | [Documento](VALIDACAO_TECNICA.md) | Proposta / validação pendente |
| 13 | Média | Confirmação | [Documento](REGRAS_NEGOCIO.md) | Proposta / validação pendente |
| 14 | Média | Contexto | [Documento](REGRAS_NEGOCIO.md) | Proposta / validação pendente |
| 15 | Média | Painel | [Documento](SEGURANCA.md) | Proposta / validação pendente |
| 16 | Média | Privacidade | [Documento](SEGURANCA.md) | Proposta / validação pendente |
| 17 | Média | Escopos Google | [Documento](adr/0003-integracao-google.md) | Proposta / validação pendente |
| 18 | Média | Lembretes vencidos | [Documento](REGRAS_NEGOCIO.md) | Proposta / validação pendente |
| 19 | Média | Foco persistente | [Documento](REGRAS_NEGOCIO.md) | Proposta / validação pendente |
| 20 | Média | Backup | [Documento](SEGURANCA.md) | Proposta / validação pendente |
| 21 | Média | Fuso | [Documento](REGRAS_NEGOCIO.md) | Proposta / validação pendente |
| 22 | Média | Agenda recorrente | [Documento](adr/0003-integracao-google.md) | Proposta / validação pendente |
| 23 | Média | Inicialização e áudio | [Documento](ARQUITETURA.md) | Proposta / validação pendente |
| 24 | Média | Recuperação de falhas | [Documento](ARQUITETURA.md) | Proposta / validação pendente |
| 25 | Média | Cobranças | [Documento](REGRAS_NEGOCIO.md) | Proposta / validação pendente |
| 26 | Média | Esforço | [Documento](CRONOGRAMA.md) | Proposta / validação pendente |
| 27 | Baixa | Grafia Xfce | [Documento](VISAO.md) | Corrigido na documentação |
| 28 | Baixa | Temperatura | [Documento](REQUISITOS.md) | Corrigido na documentação |
| 29 | Baixa | Definição MVP | [Documento](REQUISITOS.md) | Corrigido na documentação |
| 30 | Baixa | Custos | [Documento](REQUISITOS.md) | Corrigido na documentação |
| 31 | Baixa | Versões | [Documento](VALIDACAO_TECNICA.md) | Proposta / validação pendente |
| 32 | Baixa | Piper | [Documento](VALIDACAO_TECNICA.md) | Proposta / validação pendente |
| 33 | Baixa | Licenças | [Documento](SEGURANCA.md) | Proposta / validação pendente |
| 34 | Baixa | Métricas de utilidade | [Documento](VISAO.md) | Proposta / validação pendente |

Cobertura P0 ampliada em [critérios de aceitação](CRITERIOS_ACEITACAO.md). Nenhuma correção técnica está marcada como implementada.

## Segunda auditoria — documentação v0.2

Os apontamentos abaixo foram fornecidos para esta revisão. “Corrigido na documentação” descreve apenas atualização documental; não implica implementação ou validação técnica.

| ID | Gravidade | Problema | Documento relacionado | Solução ou encaminhamento | Estado atual |
|---|---|---|---|---|---|
| A2-01 | Alta | Conflito entre silêncio e alarmes | [REGRAS_NEGOCIO.md](REGRAS_NEGOCIO.md) | Separar modos e definir matriz de comportamento, recuperação e supressão sonora | Corrigido na documentação |
| A2-02 | Alta | Autorização dos comandos de voz | [SEGURANCA.md](SEGURANCA.md) | Classificar operações; exigir autorização móvel para dados e ações sensíveis | Proposta / validação pendente |
| A2-03 | Alta | Cobranças com cache desatualizado | [adr/0002-persistencia-dados.md](adr/0002-persistencia-dados.md) | Definir prazos de validade e suspender cobrança dependente do estado remoto | Proposta / validação pendente |
| A2-04 | Alta | Detecção de alterações externas no Google Tasks | [adr/0002-persistencia-dados.md](adr/0002-persistencia-dados.md) | Prever consulta de concluídas, ocultas, excluídas, paginação e reconciliação | Proposta / validação pendente |
| A2-05 | Alta | Taxa mínima de ativação por voz | [VALIDACAO_TECNICA.md](VALIDACAO_TECNICA.md) | Estabelecer meta provisória de 90%, distâncias e medição de falsos acionamentos | Proposta / validação pendente |
| A2-06 | Média | Referência à política de recuperação | [REGRAS_NEGOCIO.md](REGRAS_NEGOCIO.md) | Vincular explicitamente recuperação à RN04 | Corrigido na documentação |
| A2-07 | Média | Prioridade e frequência de backup | [SEGURANCA.md](SEGURANCA.md) | Separar backup manual P0 de automação P1 e manter cópia independente | Corrigido na documentação |
| A2-08 | Média | Margem do orçamento de memória | [VALIDACAO_TECNICA.md](VALIDACAO_TECNICA.md) | Definir orçamento hipotético de 6 GB e medir VRAM separadamente | Proposta / validação pendente |
| A2-09 | Média | Critérios individuais dos RNFs | [CRITERIOS_ACEITACAO.md](CRITERIOS_ACEITACAO.md) | Especificar critérios de aceitação individuais para RNF01–RNF10 | Corrigido na documentação |
| A2-10 | Média | Testes de autenticação | [CRITERIOS_ACEITACAO.md](CRITERIOS_ACEITACAO.md) | Testar recusa, expiração, revogação e ações sensíveis | Corrigido na documentação |
| A2-11 | Média | Limites de adiamentos | [REGRAS_NEGOCIO.md](REGRAS_NEGOCIO.md) | Propor máximo diário e impedir reinício de contadores | Proposta / validação pendente |
| A2-12 | Média | Confirmações pendentes | [REGRAS_NEGOCIO.md](REGRAS_NEGOCIO.md) | Limitar uma intenção pendente por sessão e cancelar ações expiradas | Proposta / validação pendente |
| A2-13 | Média | Período de medição de utilidade | [CRONOGRAMA.md](CRONOGRAMA.md) | Definir semana de referência e duas semanas de uso, com condição de atraso | Proposta / validação pendente |
| A2-14 | Média | Distribuição do esforço | [CRONOGRAMA.md](CRONOGRAMA.md) | Distribuir estimativa preliminar por entrega e diferenciar esforço de observação | Proposta / validação pendente |
| A2-15 | Média | Falhas de armazenamento | [SEGURANCA.md](SEGURANCA.md) | Definir resposta a armazenamento cheio, falha de gravação e corrupção do banco | Proposta / validação pendente |
| A2-16 | Baixa | Estado de criação do repositório | [README.md](../README.md) | Identificar repositório existente e refletir configuração Git/GitHub | Corrigido na documentação |
| A2-17 | Baixa | Ordenação de requisitos | [REQUISITOS.md](REQUISITOS.md) | Corrigir ordem dos RF15–RF17 sem alterar identificadores | Corrigido na documentação |
| A2-18 | Baixa | Título duplicado | [ARQUITETURA.md](ARQUITETURA.md) | Nomear a seção do diagrama como “Diagrama de componentes” | Corrigido na documentação |
| A2-19 | Baixa | Versionamento documental e da aplicação | [README.md](../README.md) | Distinguir documentação v0.3, aplicação pré-desenvolvimento e alvo 1.0.0 | Corrigido na documentação |
