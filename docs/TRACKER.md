# Tracker de Rastreabilidade

Cada linha rastreia uma afirmação ou decisão identificável dos documentos às fontes primárias. `ADR-NNN-*.md` indica o ADR numerado correspondente.

**Rastreabilidade:** 60 linhas, sendo 50 da transcrição e 10 do código (83,3% da transcrição). A cobertura percentual dos itens identificáveis ainda exige inventário completo e cálculo verificável; as linhas existentes não demonstram por si só o mínimo de 80%.


| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-OBJ-01 | docs/PRD.md | Objetivo/métrica | Latência percebida inferior a 10s; monitorar primeira tentativa | TRANSCRICAO | [09:02] Marcos |
| PRD-RISK-01 | docs/PRD.md | Risco/mitigação | Indisponibilidade do destino; retry e DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-RISK-02 | docs/PRD.md | Risco/mitigação | Duplicatas são possíveis; deduplicação com event ID | TRANSCRICAO | [09:26] Larissa |
| FDD-RETRY-01 | docs/FDD.md | Decisão | Backoff de 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-SEC-01 | docs/FDD.md | Restrição | Exigir HTTPS nos destinos | TRANSCRICAO | [09:23] Sofia |
| FDD-SEC-02 | docs/FDD.md | Restrição | Rejeitar payload superior a 64KB | TRANSCRICAO | [09:24] Larissa |
| FDD-SEC-03 | docs/FDD.md | Decisão | Timeout de entrega de dez segundos | TRANSCRICAO | [09:42] Diego |
| FDD-ORDER-01 | docs/FDD.md | Restrição | Ordenação por pedido somente sob worker único | TRANSCRICAO | [09:13] Larissa |
| PRD-FR-01 | docs/PRD.md | Requisito funcional | Cadastrar URL HTTPS e receber secret gerada | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-02 | docs/PRD.md | Requisito funcional | Editar, remover e listar configurações | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito funcional | Selecionar status e filtrar na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito funcional | Persistir outbox atomicamente com mudança do pedido | TRANSCRICAO | [09:06] Diego |
| PRD-FR-05 | docs/PRD.md | Decisão | Salvar snapshot do payload no momento da transição | TRANSCRICAO | [09:52] Larissa |
| PRD-FR-06 | docs/PRD.md | Decisão | Worker separado com polling de dois segundos | TRANSCRICAO | [09:10] Larissa |
| PRD-FR-07 | docs/PRD.md | Decisão | Cinco tentativas com backoff e DLQ separada | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-08 | docs/PRD.md | Requisito funcional | Replay manual de DLQ protegido por ADMIN e auditado | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-09 | docs/PRD.md | Decisão | HMAC-SHA256 por endpoint e rotação em 24h | TRANSCRICAO | [09:22] Sofia |
| PRD-FR-10 | docs/PRD.md | Decisão | At-least-once e deduplicação por X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| PRD-FR-11 | docs/PRD.md | Requisito funcional | Expor histórico de até 100 entregas recentes | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-12 | docs/PRD.md | Requisito funcional | Payload JSON enxuto sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-RNF-01 | docs/PRD.md | Restrição | Exigir HTTPS no destino | TRANSCRICAO | [09:23] Sofia |
| PRD-RNF-02 | docs/PRD.md | Restrição | Limite de payload de 64KB, sem truncamento | TRANSCRICAO | [09:24] Larissa |
| PRD-RNF-03 | docs/PRD.md | Requisito não funcional | Timeout HTTP de dez segundos | TRANSCRICAO | [09:42] Diego |
| PRD-RNF-04 | docs/PRD.md | Restrição | Não acoplar entrega HTTP síncrona à transação | TRANSCRICAO | [09:04] Bruno |
| PRD-RNF-05 | docs/PRD.md | Decisão | Reutilizar padrões de módulo, erros, Pino e Zod | TRANSCRICAO | [09:30] Larissa |
| PRD-RNF-06 | docs/PRD.md | Decisão | PrismaClient próprio no processo do worker | TRANSCRICAO | [09:30] Bruno |
| PRD-RNF-07 | docs/PRD.md | Decisão | Consumidor deve tolerar duplicatas | TRANSCRICAO | [09:24] Diego |
| PRD-RNF-08 | docs/PRD.md | Restrição | Sem garantia de ordenação global | TRANSCRICAO | [09:13] Larissa |
| RFC-CTX-01 | docs/RFC.md | Proposta/alternativa/questão aberta | Clientes fazem polling de pedidos e consideram <10s tempo real | TRANSCRICAO | [09:00] Marcos |
| RFC-PROP-01 | docs/RFC.md | Proposta/alternativa/questão aberta | Outbox MySQL transacional e worker polling separado | TRANSCRICAO | [09:06] Diego |
| RFC-ALT-01 | docs/RFC.md | Proposta/alternativa/questão aberta | HTTP síncrono descartado por bloquear fluxo crítico | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Proposta/alternativa/questão aberta | Redis descartado por custo de infraestrutura adicional | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Proposta/alternativa/questão aberta | Trigger não notifica processo externo; polling escolhido | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Proposta/alternativa/questão aberta | Exactly-once descartado em favor de at-least-once | TRANSCRICAO | [09:25] Diego |
| RFC-OPEN-01 | docs/RFC.md | Proposta/alternativa/questão aberta | Rate limiting permanece para observar e decidir | TRANSCRICAO | [09:39] Larissa |
| RFC-OPEN-02 | docs/RFC.md | Proposta/alternativa/questão aberta | Escala futura pode particionar por order_id ou usar lock | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | docs/RFC.md | Proposta/alternativa/questão aberta | Arquivamento citado como fora de escopo sem prazo fechado | TRANSCRICAO | [09:08] Diego |
| {i} | {path} | Decisão arquitetural | Outbox MySQL atômica | TRANSCRICAO | [09:08] Larissa |
| FDD-FLOW-01 | docs/FDD.md | Requisito/decisão/limitação | Inserção de outbox na mesma transação do status | TRANSCRICAO | [09:41] Diego |
| FDD-FLOW-02 | docs/FDD.md | Requisito/decisão/limitação | Filtrar status antes da inserção | TRANSCRICAO | [09:34] Bruno |
| FDD-WORKER-01 | docs/FDD.md | Requisito/decisão/limitação | Worker separado processa pendências antigas em batch | TRANSCRICAO | [09:08] Diego |
| FDD-DELIVERY-01 | docs/FDD.md | Requisito/decisão/limitação | Headers incluem X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| FDD-DELIVERY-02 | docs/FDD.md | Requisito/decisão/limitação | Payload lista campos básicos e omite items | TRANSCRICAO | [09:43] Diego |
| FDD-API-01 | docs/FDD.md | Requisito/decisão/limitação | JWT normal para CRUD; customer_id não inferido do JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-API-02 | docs/FDD.md | Requisito/decisão/limitação | Endpoint de replay exige role ADMIN | TRANSCRICAO | [09:36] Sofia |
| FDD-HISTORY-01 | docs/FDD.md | Requisito/decisão/limitação | Histórico guarda sucesso/falha, payload, resposta e duração | TRANSCRICAO | [09:34] Marcos |
| FDD-SECRET-01 | docs/FDD.md | Requisito/decisão/limitação | Rotação mantém antiga válida por 24h | TRANSCRICAO | [09:21] Sofia |
| FDD-OUT-01 | docs/FDD.md | Requisito/decisão/limitação | Email fora de escopo | TRANSCRICAO | [09:37] Larissa |
| FDD-OUT-02 | docs/FDD.md | Requisito/decisão/limitação | Dashboard visual fora de escopo | TRANSCRICAO | [09:40] Larissa |
| FDD-OPEN-01 | docs/FDD.md | Requisito/decisão/limitação | Rate limiting não decidido | TRANSCRICAO | [09:39] Larissa |
| CODE-01 | docs/FDD.md | Evidência do código | changeStatus já agrupa status, estoque e histórico em transação Prisma | CODIGO | src/modules/orders/order.service.ts |
| CODE-02 | docs/FDD.md | Evidência do código | Estados/transições existentes do pedido | CODIGO | src/modules/orders/order.status.ts |
| CODE-03 | docs/FDD.md | Evidência do código | Composição de controllers e Prisma da aplicação | CODIGO | src/app.ts |
| CODE-04 | docs/FDD.md | Evidência do código | Registro dos routers sob API | CODIGO | src/routes/index.ts |
| CODE-05 | docs/FDD.md | Evidência do código | Middleware fornece authenticate e requireRole | CODIGO | src/middlewares/auth.middleware.ts |
| CODE-06 | docs/FDD.md | Evidência do código | AppError define status, código e details | CODIGO | src/shared/errors/app-error.ts |
| CODE-07 | docs/FDD.md | Evidência do código | Error middleware traduz AppError, Zod e Prisma | CODIGO | src/middlewares/error.middleware.ts |
| CODE-08 | docs/FDD.md | Evidência do código | Logger Pino atual e redactions existentes | CODIGO | src/shared/logger/index.ts |
| CODE-09 | docs/FDD.md | Evidência do código | PrismaClient é criado por processo/configuração | CODIGO | src/config/database.ts |
| CODE-10 | docs/FDD.md | Evidência do código | MySQL/UUID e modelos atuais do domínio | CODIGO | prisma/schema.prisma |
