# ADR 0001 — IA local

**Estado:** proposta, aguardando benchmark.

Ollama como primeira opção; llama.cpp se memória, latência ou compatibilidade exigirem. Testar modelos quantizados de 1–3B, GPU e CPU. Nenhuma ação direta de shell; validar intenção no núcleo. Sem API paga obrigatória. Consequência: qualidade de linguagem limitada pelo hardware; manter comandos determinísticos.
