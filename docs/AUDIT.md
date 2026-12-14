# Registro da auditoria

Auditoria documental fornecida pelo usuário: 34 pontos (8 altos, 18 médios, 8 baixos), mais lacunas de aceitação. Não houve auditoria independente de dependências nem testes reais nesta revisão.

| ID | Gravidade | Ponto | Tratamento | Estado |
|---|---|---|---|---|
| 01 | Alta | Ativação em português | [Documento](TECHNICAL_VALIDATION.md) | Proposta / validação pendente |
| 02 | Alta | Horários e prioridades Tasks | [Documento](adr/0002-data-persistence.md) | Proposta / validação pendente |
| 03 | Alta | Expiração OAuth | [Documento](adr/0003-google-integration.md) | Proposta / validação pendente |
| 04 | Alta | Suspensão | [Documento](SECURITY.md) | Proposta / validação pendente |
| 05 | Alta | Sincronização | [Documento](adr/0002-data-persistence.md) | Proposta / validação pendente |
| 06 | Alta | Silêncio P0 | [Documento](REQUIREMENTS.md) | Corrigido na documentação |
| 07 | Alta | Independência IA | [Documento](ARCHITECTURE.md) | Proposta / validação pendente |
| 08 | Alta | Instalação segura | [Documento](SECURITY.md) | Proposta / validação pendente |
| 09 | Média | RAM | [Documento](TECHNICAL_VALIDATION.md) | Proposta / validação pendente |
| 10 | Média | GPU | [Documento](TECHNICAL_VALIDATION.md) | Proposta / validação pendente |
| 11 | Média | Desempenho | [Documento](TECHNICAL_VALIDATION.md) | Proposta / validação pendente |
| 12 | Média | Qualidade voz | [Documento](TECHNICAL_VALIDATION.md) | Proposta / validação pendente |
| 13 | Média | Confirmação | [Documento](BUSINESS_RULES.md) | Proposta / validação pendente |
| 14 | Média | Contexto | [Documento](BUSINESS_RULES.md) | Proposta / validação pendente |
| 15 | Média | Painel | [Documento](SECURITY.md) | Proposta / validação pendente |
| 16 | Média | Privacidade | [Documento](SECURITY.md) | Proposta / validação pendente |
| 17 | Média | Escopos Google | [Documento](adr/0003-google-integration.md) | Proposta / validação pendente |
| 18 | Média | Lembretes vencidos | [Documento](BUSINESS_RULES.md) | Proposta / validação pendente |
| 19 | Média | Foco persistente | [Documento](BUSINESS_RULES.md) | Proposta / validação pendente |
| 20 | Média | Backup | [Documento](SECURITY.md) | Proposta / validação pendente |
| 21 | Média | Fuso | [Documento](BUSINESS_RULES.md) | Proposta / validação pendente |
| 22 | Média | Agenda recorrente | [Documento](adr/0003-google-integration.md) | Proposta / validação pendente |
| 23 | Média | Inicialização e áudio | [Documento](ARCHITECTURE.md) | Proposta / validação pendente |
| 24 | Média | Recuperação de falhas | [Documento](ARCHITECTURE.md) | Proposta / validação pendente |
| 25 | Média | Cobranças | [Documento](BUSINESS_RULES.md) | Proposta / validação pendente |
| 26 | Média | Esforço | [Documento](ROADMAP.md) | Proposta / validação pendente |
| 27 | Baixa | Grafia Xfce | [Documento](VISION.md) | Corrigido na documentação |
| 28 | Baixa | Temperatura | [Documento](REQUIREMENTS.md) | Corrigido na documentação |
| 29 | Baixa | Definição MVP | [Documento](REQUIREMENTS.md) | Corrigido na documentação |
| 30 | Baixa | Custos | [Documento](REQUIREMENTS.md) | Corrigido na documentação |
| 31 | Baixa | Versões | [Documento](TECHNICAL_VALIDATION.md) | Proposta / validação pendente |
| 32 | Baixa | Piper | [Documento](TECHNICAL_VALIDATION.md) | Proposta / validação pendente |
| 33 | Baixa | Licenças | [Documento](SECURITY.md) | Proposta / validação pendente |
| 34 | Baixa | Métricas de utilidade | [Documento](VISION.md) | Proposta / validação pendente |

Cobertura P0 ampliada em [critérios de aceitação](ACCEPTANCE_CRITERIA.md). Nenhuma correção técnica está marcada como implementada.

## Segunda auditoria — documentação v0.2

Os apontamentos abaixo foram fornecidos para esta revisão. “Corrigido na documentação” descreve apenas atualização documental; não implica implementação ou validação técnica.

| ID | Gravidade | Problema | Documento relacionado | Solução ou encaminhamento | Estado atual |
|---|---|---|---|---|---|
| A2-01 | Alta | Conflito entre silêncio e alarmes | [BUSINESS_RULES.md](BUSINESS_RULES.md) | Separar modos e definir matriz de comportamento, recuperação e supressão sonora | Corrigido na documentação |
| A2-02 | Alta | Autorização dos comandos de voz | [SECURITY.md](SECURITY.md) | Classificar operações; exigir autorização móvel para dados e ações sensíveis | Proposta / validação pendente |
| A2-03 | Alta | Cobranças com cache desatualizado | [adr/0002-data-persistence.md](adr/0002-data-persistence.md) | Definir prazos de validade e suspender cobrança dependente do estado remoto | Proposta / validação pendente |
| A2-04 | Alta | Detecção de alterações externas no Google Tasks | [adr/0002-data-persistence.md](adr/0002-data-persistence.md) | Prever consulta de concluídas, ocultas, excluídas, paginação e reconciliação | Proposta / validação pendente |
| A2-05 | Alta | Taxa mínima de ativação por voz | [TECHNICAL_VALIDATION.md](TECHNICAL_VALIDATION.md) | Estabelecer meta provisória de 90%, distâncias e medição de falsos acionamentos | Proposta / validação pendente |
| A2-06 | Média | Referência à política de recuperação | [BUSINESS_RULES.md](BUSINESS_RULES.md) | Vincular explicitamente recuperação à RN04 | Corrigido na documentação |
| A2-07 | Média | Prioridade e frequência de backup | [SECURITY.md](SECURITY.md) | Separar backup manual P0 de automação P1 e manter cópia independente | Corrigido na documentação |
| A2-08 | Média | Margem do orçamento de memória | [TECHNICAL_VALIDATION.md](TECHNICAL_VALIDATION.md) | Definir orçamento hipotético de 6 GB e medir VRAM separadamente | Proposta / validação pendente |
| A2-09 | Média | Critérios individuais dos RNFs | [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md) | Especificar critérios de aceitação individuais para RNF01–RNF10 | Corrigido na documentação |
| A2-10 | Média | Testes de autenticação | [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md) | Testar recusa, expiração, revogação e ações sensíveis | Corrigido na documentação |
| A2-11 | Média | Limites de adiamentos | [BUSINESS_RULES.md](BUSINESS_RULES.md) | Propor máximo diário e impedir reinício de contadores | Proposta / validação pendente |
| A2-12 | Média | Confirmações pendentes | [BUSINESS_RULES.md](BUSINESS_RULES.md) | Limitar uma intenção pendente por sessão e cancelar ações expiradas | Proposta / validação pendente |
| A2-13 | Média | Período de medição de utilidade | [ROADMAP.md](ROADMAP.md) | Definir semana de referência e duas semanas de uso, com condição de atraso | Proposta / validação pendente |
| A2-14 | Média | Distribuição do esforço | [ROADMAP.md](ROADMAP.md) | Distribuir estimativa preliminar por entrega e diferenciar esforço de observação | Proposta / validação pendente |
| A2-15 | Média | Falhas de armazenamento | [SECURITY.md](SECURITY.md) | Definir resposta a armazenamento cheio, falha de gravação e corrupção do banco | Proposta / validação pendente |
| A2-16 | Baixa | Estado de criação do repositório | [README.md](../README.md) | Identificar repositório existente e refletir configuração Git/GitHub | Corrigido na documentação |
| A2-17 | Baixa | Ordenação de requisitos | [REQUIREMENTS.md](REQUIREMENTS.md) | Corrigir ordem dos RF15–RF17 sem alterar identificadores | Corrigido na documentação |
| A2-18 | Baixa | Título duplicado | [ARCHITECTURE.md](ARCHITECTURE.md) | Nomear a seção do diagrama como “Diagrama de componentes” | Corrigido na documentação |
| A2-19 | Baixa | Versionamento documental e da aplicação | [README.md](../README.md) | Distinguir documentação v0.3, aplicação pré-desenvolvimento e alvo 1.0.0 | Corrigido na documentação |
