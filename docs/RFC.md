# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Autor | Não identificado na transcrição; responsável pela consolidação documental |
| Status | Proposta para revisão |
| Data | 2026-12-01 |
| Revisores | Larissa, Diego, Bruno, Marcos e Sofia (participantes da reunião) |

## TL;DR

Propomos notificar clientes B2B sobre mudanças de status de pedidos por webhooks outbound. O serviço grava um snapshot do evento em uma outbox MySQL na mesma transação da mudança de status; um worker Node separado consulta a outbox por polling a cada dois segundos e envia as requisições. A entrega é at-least-once, assinada com HMAC-SHA256 e protegida por retries limitados, com falhas terminais em DLQ e replay administrativo. A proposta reutiliza a stack existente e evita dependência de infraestrutura de mensageria adicional.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo hoje consultam repetidamente `GET /orders` para detectar mudanças. Isso torna suas integrações lentas e caras; para esses clientes, atraso inferior a dez segundos é aceitável como “tempo real” ([09:00–09:02] Marcos). O webhook será apenas outbound ([09:02] Marcos).

A mudança de status já envolve atualização do pedido, histórico e estoque. Uma chamada HTTP síncrona poderia bloquear essa transação em função da latência ou indisponibilidade do cliente ([09:04] Bruno). A aplicação usa Node.js/TypeScript, MySQL e Prisma, e a reunião escolheu persistência transacional local e processamento assíncrono para preencher a lacuna.

## Proposta técnica

No fluxo de mudança de status, inserir na mesma transação uma linha de outbox para cada endpoint inscrito no status. Persistir o payload renderizado naquele momento, para que reflita o estado original mesmo se o pedido mudar depois ([09:40–09:41], [09:51–09:53]). O mecanismo mantém o evento consistente com o commit do pedido sem depender da disponibilidade externa.

Executar um worker como processo separado da API, conectado ao mesmo banco, consultando pendências em polling de dois segundos. A primeira versão assume worker único, que processa eventos por `created_at` e preserva ordenação implícita por pedido; não define ordenação global nem promete essa garantia após paralelização ([09:12–09:13]). Entregas recebem retries com backoff acordado e, esgotadas as tentativas, vão para uma tabela DLQ com possibilidade de replay manual por administrador.

Assinar o corpo enviado com HMAC-SHA256 e secret exclusiva por endpoint, com rotação e período de sobreposição de 24 horas. A semântica é at-least-once: cada evento recebe UUID e é exposto em `X-Event-Id` para deduplicação pelo cliente. O módulo seguirá padrões existentes de módulos, erros, validação, autorização, logging e Prisma.

Os detalhes dos contratos HTTP, payloads, persistência e tratamento operacional ficam para o FDD, evitando duplicar a especificação de implementação nesta RFC.

## Alternativas consideradas

| Alternativa descartada | Motivo e trade-off registrado |
| --- | --- |
| HTTP síncrono no fluxo de mudança de status | Clientes lentos bloqueariam operações de pedidos e falhas externas poderiam interferir na transação de negócio ([09:04] Bruno). A simplicidade de não manter fila não compensa acoplar disponibilidade externa ao fluxo crítico. |
| Redis Streams / Redis Cluster | Foi considerado, mas exige subir e operar infraestrutura adicional para uma equipe pequena; a outbox usa o MySQL já existente ([09:07] Diego). Redis poderia oferecer mensageria dedicada, ao custo operacional que a equipe explicitamente quis evitar. |
| Trigger do banco para acordar o worker | O trigger MySQL não notifica diretamente um processo externo; improvisar arquivo ou endpoint seria estranho, enquanto polling de dois segundos satisfaz a latência acordada ([09:09] Diego). Polling gera consultas periódicas, mas mantém o desenho simples. |
| Entrega exactly-once | Exigiria coordenação entre provedor e consumidor e adicionaria complexidade. A reunião escolheu at-least-once com deduplicação pelo `X-Event-Id` no cliente ([09:25–09:26] Diego/Larissa). |

## Questões em aberto

1. **Limite de taxa de envio por cliente:** a equipe decidiu observar o comportamento e reavaliar se houver problema; nenhum algoritmo ou limite foi decidido ([09:38–09:39] Diego/Larissa).
2. **Escala para múltiplos workers:** a primeira versão considera worker único. Particionamento por `order_id` ou lock pessimista foram possibilidades futuras, sem escolha feita ([09:12–09:13] Diego). A garantia de ordenação não deve ser ampliada até essa decisão.
3. **Arquivamento/retensão de eventos entregues:** foi mencionado arquivar linhas após “30 dias ou assim”, mas a manutenção foi explicitamente deixada fora desta feature e o prazo exato não foi fechado ([09:08] Diego).

## Impacto e riscos

A solução adiciona tabelas de configuração, outbox, histórico de entregas e DLQ, além de um processo worker e endpoints de configuração e operação. Ela acrescenta escrita à transação de mudança de status e carga de polling no MySQL; índices, batches pequenos e medição operacional serão necessários conforme mencionado na reunião ([09:08] Diego). A configuração do worker é separada da API, embora ambos usem o mesmo banco.

Os principais riscos são indisponibilidade prolongada dos destinos, causando atraso e DLQ; duplicatas decorrentes da semântica at-least-once; vazamento ou rotação incorreta de secrets; e acúmulo de eventos sem política de arquivamento definida. As mitigações acordadas incluem retry limitado com DLQ/replay, `X-Event-Id`, HMAC com secret por endpoint e acompanhamento operacional. O FDD deverá especificar limites e sinais de observabilidade sem transformar questões ainda abertas em decisões da reunião.

## Decisões relacionadas

- [ADR-001 — Outbox transacional no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker separado com polling de dois segundos](adrs/ADR-002-worker-separado-polling.md)
- [ADR-003 — Retry exponencial e dead-letter queue](adrs/ADR-003-retry-backoff-dlq.md)
- [ADR-004 — Assinatura HMAC-SHA256 por endpoint](adrs/ADR-004-hmac-secret-por-endpoint.md)
- [ADR-005 — Entrega at-least-once identificada por evento](adrs/ADR-005-at-least-once-event-id.md)
- [ADR-006 — Reutilizar padrões da aplicação](adrs/ADR-006-reuso-padroes-existentes.md)
- [ADR-007 — Snapshot do payload e ordenação por pedido](adrs/ADR-007-snapshot-e-ordering.md)
