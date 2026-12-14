# ADR 0003 — Integrações Google

**Estado:** proposta, aguardando teste OAuth.

Tasks com escopo de escrita necessário; Calendar somente leitura. Horários e prioridades ficam no SQLite; não prometer que serão exibidos no Google Tasks. Consultar ocorrências recorrentes com expansão, filtrar cancelados e preservar eventos de dia inteiro.

Validar configuração OAuth de produção, consentimento, eventuais exigências de verificação e renovação de token; modo de teste pode expirar em sete dias conforme auditoria. Em revogação, informar e solicitar reautenticação; manter operações locais. Nunca versionar tokens.

Referências: [Tasks](https://developers.google.com/workspace/tasks/reference/rest/v1/tasks), [OAuth](https://developers.google.com/identity/protocols/oauth2), [Calendar](https://developers.google.com/workspace/calendar/api/v3/reference/events/list).
