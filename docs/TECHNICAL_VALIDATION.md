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
| POC-07 | Ativação Ei, Mimir | 30 tentativas e 8h de observação; testar alternativa STT/manual |
| POC-08 | IA e áudio simultâneos | RAM, swap, temperatura e latência |
| POC-09 | Google Tasks | OAuth, horários locais, fila e conflitos |
| POC-10 | Google Calendar | OAuth leitura e recorrências |
| POC-11 | Celular | HTTPS, autenticação e revogação |
| POC-12 | systemd e áudio | Boot, login e acesso a dispositivos |
| POC-13 | Recuperação | Reinício, falha de rede e lembretes vencidos |

## Metas provisórias
RAM total abaixo de 6,5 GB em operação normal (medir memória disponível, swap e picos); orçamento inicial: sistema 2 GB, IA 3 GB, áudio 1 GB, aplicação 0,5 GB, revisar após medições. Comandos simples até 2 s após transcrição; primeiro token do LLM até 5 s desejável; reconhecimento >=90% em 30 comandos; até uma falsa ativação em 8h; zero alarmes perdidos em operação normal. Temperatura: registrar sob carga e verificar limites do fabricante e throttling.

## Referências candidatas
[Ollama GPU](https://docs.ollama.com/gpu), [openWakeWord](https://github.com/dscripka/openWakeWord), [Piper](https://github.com/OHF-Voice/piper1-gpl), [vozes pt-BR](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_BR). Compatibilidade e versões não verificadas nesta revisão; fixar versões após PoCs.
