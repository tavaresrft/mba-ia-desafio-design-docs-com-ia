# FDD — Sistema de Webhooks de Notificação de Pedidos

## 1. Contexto e motivação técnica

Clientes B2B consultam repetidamente `GET /orders` para detectar mudanças de status, o que torna a integração lenta e cara. Para eles, atraso abaixo de dez segundos é aceitável ([TRANSCRICAO.md, 09:00–09:02]). O sistema atual não possui publicação de eventos. A mudança de status já atualiza pedido, histórico e estoque dentro de uma transação Prisma; chamadas HTTP nessa transação bloqueariam o fluxo de negócio ([09:04], [09:40]).

## 2. Objetivos técnicos

- Registrar eventos de mudança de status atomicamente com o pedido.
- Enviar notificações outbound assinadas sem bloquear a API.
- Tolerar indisponibilidade temporária de destinos e tornar falhas terminais inspecionáveis e reprocessáveis.
- Reaproveitar MySQL, Prisma e convenções existentes.

## 3. Escopo e exclusões

**Incluído:** CRUD autenticado de endpoints por cliente; seleção de status; outbox e snapshot; worker separado; histórico de entregas; HMAC-SHA256 e rotação; retries, DLQ e replay administrativo; filtro de inscrição no momento de inserir na outbox.

**Excluído/adiado:** envio de email quando um endpoint falha ([09:37]); dashboard visual para clientes ([09:40]); arquivamento/retensão de entregas (menção aproximada de 30 dias, explicitamente fora do escopo, [09:08]); política de rate limiting de saída, que será observada antes de decidir ([09:39]).

## 4. Modelo e fluxo de eventos

### 4.1 Criação do evento na outbox

1. `OrderService.changeStatus` inicia a transação existente, valida transição, ajusta estoque, atualiza pedido e cria `order_status_history`.
2. Antes do commit, consultar endpoints ativos do `customer_id` inscrito no novo status. Se nenhum endpoint assinar esse status, não criar evento ([09:33–09:34]).
3. Para cada endpoint correspondente, renderizar um snapshot enxuto com UUID `event_id`, `event_type: "order.status_changed"`, timestamp ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents`; não incluir items ([09:43]).
4. Inserir snapshot e estado pendente na outbox usando o `tx` recebido. Falha de inserção aborta a transação inteira ([09:40–09:41]). Payload maior que 64KB deve falhar; não truncar ([09:23–09:24]).

**Campos lógicos mínimos sugeridos:** `id` UUID, `webhook_id`, `customer_id`, `event_type`, `payload` JSON/texto, `status`, `attempt_count`, `next_attempt_at`, `created_at`, `updated_at`, `last_error`. Índices em status e criação foram indicados na reunião ([09:08]). A definição física de tipos e constraints deve acompanhar a migração Prisma.

### 4.2 Processamento pelo worker

Worker Node separado da API, com seu próprio `PrismaClient` no mesmo banco e `DATABASE_URL` ([09:11], [09:30]). A cada dois segundos, selecionar pendências mais antigas em batch pequeno, ordenar por criação, marcar como processando e enviar HTTP. O tamanho do batch e mecanismo de claim/lock são detalhes de implementação a validar; não executar a mesma linha concorrentemente. O acordo de ordenação vale para worker único e por pedido; não há garantia global nem garantia após paralelização ([09:12–09:13]).

### 4.3 Request de entrega

- Método: `POST` para a URL HTTPS configurada.
- `Content-Type: application/json`.
- `X-Event-Id`: UUID persistido na outbox.
- `X-Webhook-Id`: identificador do endpoint.
- `X-Timestamp`: instante do envio, ISO 8601 (a reunião definiu timestamp de envio; representação ISO é proposta).
- `X-Signature`: HMAC-SHA256 do corpo enviado com secret do endpoint. Codificação textual da assinatura deve ser fechada no contrato de integração; proposta: hexadecimal com prefixo `sha256=`.
- Timeout: 10 segundos. Timeout e resposta HTTP não aceita contam como falha retryable ([09:42]). A reunião não fixou faixa de sucesso; proposta inicial: qualquer `2xx` confirma entrega.

Exemplo de corpo:

```json
{
  "event_id": "f2c7a2de-3b70-4de8-94ce-60ce54c99115",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-01T12:00:00.000Z",
  "order_id": "ae0d3b5b-6719-4c40-a98d-685e58ce1a81",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "7ebda521-da51-48b1-8d9c-97905aa17b4a",
  "total_cents": 12990
}
```

O timestamp e UUID do exemplo são ilustrativos. O evento permanece um snapshot, mesmo que o pedido mude antes da entrega.

### 4.4 Retry e DLQ

Aplicar as cinco tentativas e intervalos acordados: 1m, 5m, 30m, 2h e 12h ([09:17]). Registrar tentativas, resultado, status HTTP quando existente, duração, próxima execução e último erro sem registrar secrets. Com tentativas esgotadas, gravar na tabela separada de dead-letter o payload, motivo e timestamp, e encerrar o item da outbox conforme o modelo de estados adotado. A reunião não definiu se a tentativa inicial entra na contagem de cinco; fechar essa semântica antes de implementar para evitar uma sexta chamada acidental.

Replay: operador administrativo reenvia uma DLQ manualmente; criar/repor item pendente na outbox preservando `event_id` do evento original para deduplicação do cliente e registrar auditoria do administrador ([09:18–09:19], [09:35–09:36]). Preservar ID é uma recomendação técnica para replay idempotente; confirmar no contrato.

## 5. Contratos públicos

Prefixo geral proposto: `/api/v1`. Os métodos e intenções abaixo vieram da reunião; formato uniforme de envelopes e alguns códigos de resposta são escolhas de contrato propostas. Endpoints de configuração usam JWT autenticado. `customer_id` deve vir do body ou path, nunca ser inferido do JWT atual ([09:31–09:33]). Replay requer `ADMIN`; registrar o ator para auditoria ([09:36]).

### 5.1 Criar endpoint — `POST /api/v1/webhooks`

Request `201`:

```json
{"customer_id":"7ebda521-da51-48b1-8d9c-97905aa17b4a","url":"https://cliente.example/webhooks/orders","events":["SHIPPED","DELIVERED"]}
```

Response `201` (secret exibida na criação):

```json
{"id":"c2f58f7b-2bc8-4aef-8431-468635ce7236","customer_id":"7ebda521-da51-48b1-8d9c-97905aa17b4a","url":"https://cliente.example/webhooks/orders","events":["SHIPPED","DELIVERED"],"active":true,"secret":"whsec_example_once"}
```

Status: `201` criado; `400` validação (inclui URL não HTTPS); `401` não autenticado; `404` cliente inexistente; `413` payload/configuração acima de limite, se aplicável. Secret real deve ser gerada criptograficamente e exibida uma vez; formato e armazenamento cifrado são detalhes de segurança a validar.

### 5.2 Atualizar endpoint — `PATCH /api/v1/webhooks/{id}`

Request `200`:

```json
{"url":"https://cliente.example/hooks/orders","events":["DELIVERED"],"active":true}
```

Response `200`:

```json
{"id":"c2f58f7b-2bc8-4aef-8431-468635ce7236","customer_id":"7ebda521-da51-48b1-8d9c-97905aa17b4a","url":"https://cliente.example/hooks/orders","events":["DELIVERED"],"active":true}
```

Status: `200`; `400` validação; `401` não autenticado; `404` endpoint inexistente. Alterações não reescrevem snapshots já pendentes. A resposta omite secret.

### 5.3 Remover endpoint — `DELETE /api/v1/webhooks/{id}`

Request sem body. Response proposto `204 No Content`. Status: `204`; `401`; `404`. Remover/desativar configuração impede novos eventos; comportamento para entregas já enfileiradas precisa ser definido. Proposta: manter snapshot e URL associado para concluir a fila, sujeito à revisão de segurança.

### 5.4 Listar endpoints — `GET /api/v1/customers/{customer_id}/webhooks`

Response `200`:

```json
{"items":[{"id":"c2f58f7b-2bc8-4aef-8431-468635ce7236","customer_id":"7ebda521-da51-48b1-8d9c-97905aa17b4a","url":"https://cliente.example/webhooks/orders","events":["SHIPPED","DELIVERED"],"active":true}]}
```

Status: `200`; `401`; `404` se cliente inexistente. Secrets nunca devem ser retornadas nesta listagem.

### 5.5 Histórico de entregas — `GET /api/v1/webhooks/{id}/deliveries`

A reunião pede os últimos 100 resultados, com sucesso/falha, payload, response e tempo ([09:34]). Response `200` proposta:

```json
{"items":[{"event_id":"f2c7a2de-3b70-4de8-94ce-60ce54c99115","status":"DELIVERED","payload":{"event_type":"order.status_changed"},"http_status":200,"response_summary":"ok","duration_ms":84,"attempt_count":1,"created_at":"2026-12-01T12:00:00.000Z"}]}
```

Status: `200`; `401`; `404`. Proposta inicial limita a 100 mais recentes e mascara/trunca resposta remota para evitar armazenamento excessivo ou dados sensíveis; tamanho/retenção devem ser acordados. Autorização deve garantir que chamador só acesse o customer dono do webhook; a reunião deixou CRUD para usuário autenticado, mas não detalhou autorização por tenant.

### 5.6 Rotacionar secret — `POST /api/v1/webhooks/{id}/rotate-secret` (método/caminho propostos)

Request sem body. Response `200` proposta:

```json
{"webhook_id":"c2f58f7b-2bc8-4aef-8431-468635ce7236","secret":"whsec_new_example_once","previous_secret_valid_until":"2026-12-02T12:00:00.000Z"}
```

Rotação foi exigida com 24 horas de validade paralela da antiga ([09:21–09:22]); método, caminho e formato de response não foram decididos. Status propostos: `200`, `401`, `404`, `409` se uma rotação incompatível estiver ativa. Secret só é exibida no ato.

### 5.7 Replay DLQ — `POST /api/v1/admin/webhooks/dead-letter/{id}/replay`

Exige JWT e role `ADMIN`; gravar usuário que iniciou replay. Request sem body. Response `202` proposta:

```json
{"dead_letter_id":"edab68ee-e48e-40f6-9c7c-514a622fe0ed","event_id":"f2c7a2de-3b70-4de8-94ce-60ce54c99115","status":"PENDING"}
```

Status propostos: `202` aceito; `401`; `403` sem role; `404` DLQ inexistente; `409` já reprocessado/incompatível. A rota admin foi exemplificada na reunião como `/admin/webhooks/dead-letter/:id/replay`; o prefixo de API aqui segue a convenção do projeto.

## 6. Matriz de erros

Os códigos abaixo seguem prefixo decidido para o módulo ([09:28–09:30]). HTTP e mapeamento são propostos para manter compatibilidade com `AppError` e `errorMiddleware`.

| Código | HTTP proposto | Situação |
| --- | ---: | --- |
| `WEBHOOK_NOT_FOUND` | 404 | Configuração, entrega ou item DLQ inexistente |
| `WEBHOOK_INVALID_URL` | 400 | URL não HTTPS ou malformada |
| `WEBHOOK_SECRET_REQUIRED` | 400 | Secret ausente em operação que a exige |
| `WEBHOOK_INVALID_EVENTS` | 400 | Status de evento desconhecido ou vazio |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 413 | Snapshot acima de 64KB |
| `WEBHOOK_DELIVERY_TIMEOUT` | — | Timeout de 10s; erro interno de entrega que agenda retry |
| `WEBHOOK_DELIVERY_FAILED` | — | Resposta HTTP não aceita ou falha de rede; agenda retry |
| `WEBHOOK_RETRY_EXHAUSTED` | — | Limite atingido; mover para DLQ |
| `WEBHOOK_REPLAY_CONFLICT` | 409 | Replay duplicado ou estado não elegível |
| `WEBHOOK_SECRET_ROTATION_CONFLICT` | 409 | Rotação concorrente não suportada |

Erros HTTP de administração usam o envelope central `{error:{code,message,details?}}`. Falhas de envio não são resposta HTTP síncrona ao cliente que alterou o pedido: ficam no estado da entrega, log e histórico.

## 7. Resiliência e segurança

- HTTP outbound com timeout de 10 segundos; falha agenda retry.
- Backoff e DLQ conforme seção 4.4; manual replay é fallback operacional, sem email nesta fase.
- Assinatura HMAC-SHA256 do corpo exato enviado; secret única por endpoint, rotação com 24h de sobreposição. TLS obrigatório.
- Limite de snapshot de 64KB; excedente falha sem truncamento.
- At-least-once: duplicatas são possíveis; cliente deduplica por `X-Event-Id`.
- Não registrar secret, assinatura completa nem payload sensível em logs. Avaliar SSRF, redirects, DNS privado e destinos internos na implementação como revisão de segurança; esses controles específicos não foram detalhados na reunião e precisam de validação da responsável de segurança.
- Evitar atualizar estado de pedido se outbox não puder ser inserida; transação Prisma garante atomicidade.

## 8. Observabilidade

**Métricas propostas:** eventos pendentes; idade do evento pendente mais antigo; tentativas e sucesso/falha por endpoint e evento; latência HTTP; timeouts; itens enviados à DLQ; replays; polling batch vazio/ocupado. Não usar URL ou IDs de cliente como labels ilimitadas.

**Logs:** Pino existente, com `event_id`, `webhook_id`, tentativa, status HTTP, duração e request ID quando disponível. Registrar replay com identificador do usuário admin. Redigir secrets, assinatura e dados pessoais; o logger atual já redige tokens e credenciais comuns, mas precisa de regras específicas para secrets de webhook.

**Tracing:** propagar contexto entre request de mudança de status, gravação da outbox e execução do worker por `event_id`; spans para claim, envio HTTP e atualização do estado. Exportador/tracing distribuído não existe como dependência confirmada no código; instrumentação e backend ficam como proposta sujeita a stack disponível.

## 9. Integração com o sistema existente

- `src/modules/orders/order.service.ts`: estender `changeStatus` para inserir o snapshot na outbox usando o mesmo `tx` após atualizar status e histórico, antes do commit; rollback se a publicação falhar. A reunião propôs `publishWebhookEvent(tx, order, fromStatus, toStatus)` ([09:40–09:41]).
- `src/modules/orders/order.status.ts`: reutilizar `canTransition` e estados já aceitos pelo domínio para validar os filtros de eventos, em vez de inventar estados paralelos.
- `src/app.ts`: adicionar controllers/services/repos de webhook ao wiring e registrar rotas em `/api/v1`, conforme composição dos módulos existentes.
- `src/routes/index.ts`: incluir o router/controller do módulo de webhooks no `buildApiRouter`.
- `src/modules/orders/order.routes.ts`: serve de referência para `authenticate`, `validate` e composição Express; endpoints públicos de configuração devem aplicar autenticação.
- `src/middlewares/auth.middleware.ts`: reutilizar `authenticate` e `requireRole('ADMIN')` para replay; identidade do usuário está em `req.user`.
- `src/shared/errors/app-error.ts` e `src/shared/errors/index.ts`: criar erros do domínio compatíveis com `AppError` e códigos `WEBHOOK_*`.
- `src/middlewares/error.middleware.ts`: mapear falhas de validação Zod/AppError/Prisma no envelope existente; evitar middleware HTTP paralelo.
- `src/shared/logger/index.ts`: reutilizar Pino e ampliar redaction para secrets/assinaturas sem registrar corpo sensível.
- `src/config/database.ts`: criar PrismaClient por processo; o worker separado precisa de instância própria com mesma configuração do banco.
- `prisma/schema.prisma`: adicionar modelos e migração para endpoint, outbox, delivery history e dead-letter; MySQL e UUID seguem configuração existente.

## 10. Dependências e compatibilidade

Dependências existentes: Node.js, Express, TypeScript, Prisma, MySQL, Zod, JWT e Pino. Não foi decidido adicionar broker. O worker terá entry-point separada proposta como `src/worker.ts` (arquivo proposto, ainda inexistente no repositório) e script npm, usando Prisma próprio por processo ([09:11], [09:30]). Os endpoints ficam sob `/api/v1`. IDs em UUID acompanham padrão confirmado ([09:51]). Mudanças de schema exigem migração Prisma coordenada com deploy da API e do worker.

## 11. Critérios de aceite técnicos

- Mudança de status e inserção do snapshot são atômicas; falha de outbox reverte transação.
- Nenhum HTTP outbound ocorre no request de `changeStatus`.
- Worker separado consulta pendências a cada dois segundos e entrega com timeout de dez segundos.
- Filtro por status evita inserir eventos sem endpoint inscrito.
- Payload é snapshot, UUID, menor ou igual a 64KB e não contém items.
- Assinatura HMAC-SHA256 e headers acordados são enviados; secret por endpoint aceita rotação com 24h de sobreposição.
- Retry usa política acordada e, ao esgotar, persiste item em DLQ; replay exige ADMIN e deixa auditoria.
- CRUD, deliveries e replay respeitam autenticação e autorização definida; secrets não aparecem em listagens ou logs.
- Falhas expõem códigos `WEBHOOK_*`; métricas, logs e tracing permitem seguir evento e entrega.

## 12. Riscos e mitigação

| Risco | Mitigação |
| --- | --- |
| Destino indisponível por período maior que janela de retry | Persistir DLQ, histórico e oferecer replay administrativo; monitorar idade de pendências. |
| Duplicatas por at-least-once ou replay | Comunicar deduplicação por `X-Event-Id`; preservar ID do evento ao repetir, sujeito à validação final. |
| Exposição de secrets/dados de pedido | HTTPS, secret por endpoint, HMAC, rotação, redaction de logs e revisão de segurança antes do deploy ([09:46]). |
| Crescimento da outbox e histórico | Índices em status/data e batch pequeno; política de retenção está fora do escopo e precisa de decisão operacional futura ([09:08]). |
| Polling único virar gargalo | Observar métricas; rate limiting e escala paralela permanecem questões abertas, sem garantia de ordering global. |
| Acesso indevido a dados entre clientes | Validar ownership do webhook e do customer em toda leitura; autorização por tenant não ficou especificada e deve ser revisada antes da implementação. |
