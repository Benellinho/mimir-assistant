# Plano de provas de conceito

Todas as provas estão pendentes. Registrar versão, configuração, amostra, resultado, logs sem segredos e decisão.

| ID | Teste | Evidência |
|---|---|---|
| POC-01 | Linux live e instalação segura | Backup restaurado; Wi-Fi e áudio funcionam |
| POC-02 | GPU NVIDIA | Driver e aceleração medidos; fallback CPU |
| POC-03 | Ollama | Modelo, RAM, VRAM e latência |
| POC-04 | llama.cpp se necessário | Comparação nas mesmas condições |
| POC-05 | STT português | 30 comandos em ambiente real |
| POC-06 | Piper pt-BR | 20 frases inteligíveis; licença da voz |
| POC-07 | Ativação “Ei, Mimir” | Pelo menos 30 tentativas distribuídas entre 0,5 m, 1 m e 3 m; no mínimo 27 ativações corretas (90%); até uma falsa ativação em 8 h; registrar ambiente e ruído; avaliar acertos e falsos acionamentos separadamente. Se o resultado não for aceitável, testar outras frases. Ativação manual como contingência; avaliar alternativa por voz para atender plenamente RF01. |
| POC-08 | IA e áudio simultâneos | RAM usada e disponível, VRAM, swap, temperatura, latência e estabilidade |
| POC-09 | Google Tasks | OAuth e renovação, operações CRUD, alterações externas, tarefas concluídas/ocultas/excluídas, paginação, offline, validade do cache, cobranças com cache vencido, reconexão, respostas perdidas, duplicidades e conflitos |
| POC-10 | Google Calendar | OAuth leitura e recorrências |
| POC-11 | Celular | HTTPS, autenticação e revogação |
| POC-12 | systemd e áudio | Boot, login e acesso a dispositivos |
| POC-13 | Recuperação | Reinício, falha de rede e lembretes vencidos |

## Metas provisórias
RAM total utilizada planejada de até 6 GB, mantendo aproximadamente 0,5 GB de margem até o limite operacional de 6,5 GB. Esta distribuição é hipótese provisória, não medição:

| Componente | RAM proposta |
|---|---:|
| Sistema operacional e serviços | 1,5 GB |
| Modelo de IA e runtime | 2,5 GB |
| Reconhecimento de voz | 1,0 GB |
| Síntese de voz | 0,3 GB |
| Aplicação e banco de dados | 0,4 GB |
| Outros processos | 0,3 GB |
| **Total planejado** | **6,0 GB** |

Medir VRAM separadamente; não presumir que os 4 GB disponíveis estejam livres para o modelo. Na POC-08, medir RAM usada e disponível, VRAM, swap, temperatura, latência e estabilidade durante uso simultâneo. Se necessário, avaliar carregamento sob demanda e modelos menores. Permanecem metas provisórias: comandos simples até 2 s após transcrição; primeiro token do LLM até 5 s desejável; reconhecimento de pelo menos 90% em 30 comandos; até uma falsa ativação em 8 h; zero alarmes perdidos em operação normal. Registrar temperatura sob carga e verificar limites do fabricante e throttling.

Todas as provas de conceito permanecem pendentes. Nenhuma pode ser marcada como aprovada sem evidência de execução real.

## Referências candidatas
[Ollama GPU](https://docs.ollama.com/gpu), [openWakeWord](https://github.com/dscripka/openWakeWord), [Piper](https://github.com/OHF-Voice/piper1-gpl), [vozes pt-BR](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_BR). Compatibilidade e versões não verificadas nesta revisão; fixar versões após PoCs.
