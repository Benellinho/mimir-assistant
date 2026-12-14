# Arquitetura preliminar

## Diagrama de componentes
```mermaid
flowchart TD
    U[Usuário / microfone] --> A[Ativação e reconhecimento de voz]
    C[Celular / painel web] --> N[Núcleo MIMIR / Python / FastAPI]
    A --> N
    N <--> I[IA local / Ollama]
    N --> X[Validação e autorização de intenções]
    X <--> D[SQLite]
    X <--> G[Google Tasks e Calendar]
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
| Versionamento | Git / GitHub | Configurado |

A assinatura do ChatGPT não será considerada uma fonte de créditos da API OpenAI. Serviços externos de IA gratuitos podem ser avaliados futuramente, mas não serão dependência obrigatória.

## Execução e contingência
O roteador tenta comandos determinísticos primeiro; o LLM retorna intenção estruturada validada por esquema e lista de ações permitidas. Uma camada de validação e autorização confere intenção, parâmetros e permissões antes da execução. Confirmação de intenção não autentica a identidade do interlocutor. Sem LLM, comandos básicos, alarmes, foco e controle continuam ativos. Sem internet, cache e fila local permanecem disponíveis, sujeitos à validade do cache e à suspensão das cobranças dependentes de estado remoto. Sem áudio, painel/texto é contingência, não substituto definitivo da ativação por voz.

## Operação
Monólito modular Python. Um agendador ativo; lembretes persistidos no SQLite e reconciliados na inicialização. O sistema controla a validade do cache e mantém o instante da última sincronização completa. Falhas de armazenamento e banco devem ser diagnosticadas; suspender operações de escrita sem garantia de persistência. systemd com tentativas de reinício limitadas, logs sem segredos e diagnóstico. Componentes indisponíveis podem resultar em funcionamento parcial, sem confirmar ações não realizadas. Validar áudio antes/depois do login; serviço de usuário com sessão dedicada se necessário. Tela pode apagar, mas suspensão deve ser evitada durante funcionamento. Não prometer alarmes com máquina desligada. Recuperação deve usar tentativas limitadas e preservar dados.

## Decisões
- [IA local](adr/0001-ia-local.md)
- [Persistência](adr/0002-persistencia-dados.md)
- [Google](adr/0003-integracao-google.md)
