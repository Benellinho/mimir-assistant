# Arquitetura preliminar

## Arquitetura preliminar
```mermaid
flowchart TD
    V[Usuário / microfone] --> A[Ativação e reconhecimento de voz]
    C[Celular / painel web] --> N[Núcleo MIMIR / Python / FastAPI]
    A --> N
    N <--> I[IA local / Ollama]
    N <--> D[SQLite]
    N <--> G[Google Tasks e Calendar]
    D --> S[Agendador e sistema proativo]
    S --> N
    N --> T[Síntese de voz]
```

O núcleo será independente do modelo de linguagem. Alarmes, temporizadores e ações simples não precisam passar pela IA. A primeira arquitetura será modular, executada em uma única máquina, sem microsserviços ou containers obrigatórios.

## Stack tecnológica candidata
| Camada | Tecnologia | Situação |
| --- | --- | --- |
| Sistema | Linux Mint Xfce | Planejado |
| Linguagem | Python | Planejado |
| API e painel mobile | FastAPI + HTML/CSS/JavaScript | Planejado |
| IA local | Ollama | Preferencial, sujeito a benchmark |
| Alternativa de IA | llama.cpp | Se necessário |
| Modelo de linguagem | Modelo pequeno quantizado (1–3B como ponto de partida) | A testar |
| Reconhecimento de voz | Vosk ou Whisper quantizado | A testar |
| Ativação de voz | openWakeWord | Validar português |
| Detecção de fala | Silero VAD, se necessário | Opcional |
| Síntese de voz | Piper | Validar voz pt-BR |
| Persistência | SQLite | Planejado |
| Agendamento | APScheduler | Candidato |
| Integrações | Google Tasks API / Google Calendar API | Validar OAuth e sincronização |
| Serviço automático | systemd | Planejado |
| Versionamento | Git / GitHub | Planejado |

A assinatura do ChatGPT não será considerada uma fonte de créditos da API OpenAI. Serviços externos de IA gratuitos podem ser avaliados futuramente, mas não serão dependência obrigatória.

## Execução e contingência
O roteador tenta comandos determinísticos primeiro; o LLM retorna intenção estruturada validada por esquema e lista de ações permitidas. Sem LLM, comandos básicos, alarmes, foco e controle continuam ativos. Sem internet, cache e fila local permanecem disponíveis. Sem áudio, painel/texto é contingência, não substituto definitivo da ativação por voz.

## Operação
Monólito modular Python. Um agendador ativo; lembretes persistidos no SQLite e reconciliados na inicialização. systemd com reinício limitado, logs e diagnóstico. Validar áudio antes/depois do login; serviço de usuário com sessão dedicada se necessário. Tela pode apagar, mas suspensão deve ser evitada durante funcionamento. Não prometer alarmes com máquina desligada.

## Decisões
- [IA local](adr/0001-local-ai.md)
- [Persistência](adr/0002-data-persistence.md)
- [Google](adr/0003-google-integration.md)
