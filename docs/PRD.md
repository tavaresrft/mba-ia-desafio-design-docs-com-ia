# PRD — Sistema de Webhooks de Notificação de Pedidos

## 1. Resumo e contexto da feature

O Sistema de Webhooks de Notificação de Pedidos permitirá que clientes B2B recebam notificações outbound quando pedidos mudarem de status. A primeira necessidade foi apresentada por Atlas Comercial, MaxDistribuição e Nova Cargo, que hoje consultam repetidamente `GET /orders` para verificar mudanças ([TRANSCRICAO.md, 09:00]). A reunião decidiu preencher essa lacuna sem introduzir mensageria externa.

## 2. Problema e motivação

A consulta periódica torna a integração lenta e cara para os clientes. A Atlas também sinalizou risco comercial caso não haja solução até o fim do trimestre ([09:00]). Uma chamada HTTP síncrona durante a mudança de status poderia bloquear o fluxo de pedidos por causa da latência ou indisponibilidade dos destinos ([09:04]). A feature deve entregar notificações com atraso aceitável para os clientes e manter o fluxo operacional do OMS independente da disponibilidade deles.

## 3. Público-alvo e cenários de uso

**Público principal:** clientes B2B que integram seus sistemas ao OMS; nesta demanda, Atlas Comercial, MaxDistribuição e Nova Cargo ([09:00]).

**Cenários:**

- Um cliente cadastra uma URL HTTPS, escolhe os status de pedido que deseja acompanhar e recebe eventos desses status.
- Um cliente atualiza, lista ou remove suas configurações de webhook por API autenticada.
- Um consumidor valida a autenticidade do evento com HMAC e identifica duplicatas pelo `X-Event-Id`.
- Um cliente consulta o histórico recente de entregas para investigar sucessos e falhas.
- Um administrador reprocessa manualmente um evento que chegou à dead-letter queue.

A feature é somente outbound; o sistema não recebe webhooks dos clientes ([09:02]).

## 4. Objetivos e métricas de sucesso

| Objetivo | Métrica e meta | Origem/observação |
| --- | --- | --- |
| Notificar mudanças em prazo percebido como tempo real | Requisito do cliente: entrega em menos de 10 segundos; polling acordado de 2 segundos. Medir latência entre mudança e primeira tentativa de entrega. | Meta de latência explicitada por Marcos e polling decidido por Larissa ([09:02], [09:09–09:10]). O intervalo do polling não garante sozinho a entrega em menos de 10s durante fila acumulada ou falhas. |
| Reduzir consultas repetidas de pedidos pelos clientes | Acompanhar volume de polling de `GET /orders` dos clientes integrados antes/depois; estabelecer baseline antes do lançamento. | Motivação registrada em [09:00]; reunião não fixou percentual de redução. |
| Evitar perda do evento quando a mudança de pedido é confirmada | 100% das mudanças de status commitadas que tenham endpoints inscritos devem ter snapshot correspondente persistido na outbox. | Consequência verificável da atomicidade decidida em [09:06], [09:40–09:41]. |

## 5. Escopo

### Incluído

- Cadastro, edição, remoção e listagem de endpoints de webhook por cliente, com seleção de status de pedido ([09:31–09:34]).
- Geração de secret por endpoint, HMAC-SHA256 e rotação com 24 horas de validade paralela ([09:19–09:22]).
- Outbox MySQL na transação de mudança de status, payload snapshot, filtro por inscrição e worker separado em polling de dois segundos ([09:06–09:10], [09:40–09:41], [09:51–09:53]).
- Retry limitado a cinco tentativas, backoff de 1m/5m/30m/2h/12h e armazenamento de falhas em DLQ separada; replay manual ([09:17–09:19]).
- Histórico de entregas recentes com sucesso/falha, payload, resposta e tempo de resposta ([09:34]).
- Entrega at-least-once com UUID em `X-Event-Id`, URL HTTPS obrigatória, limite de payload de 64KB e timeout de 10 segundos ([09:23–09:25], [09:42]).
- Reuso dos padrões do projeto; configuração comum autenticada e replay reservado a `ADMIN` ([09:27–09:30], [09:36]).

### Fora de escopo

- Envio de email ao cliente após falhas; explicitamente adiado para fase futura ([09:37]).
- Dashboard visual para clientes; nesta fase a interação será por endpoints ([09:39–09:40]).
- Política de rate limiting de saída: observar primeiro e decidir depois ([09:38–09:39]).
- Arquivamento/retensão de entregas e outbox; estimativa de “30 dias ou assim” foi citada como fora desta feature ([09:08]).
- Webhooks inbound dos clientes ([09:02]).

## 6. Requisitos funcionais

| ID | Requisito | Fonte |
| --- | --- | --- |
| PRD-FR-01 | Permitir cadastrar endpoint HTTPS para notificações de pedido; gerar e devolver secret na criação. | [09:21], [09:31] |
| PRD-FR-02 | Permitir editar, remover e listar configurações de webhook por cliente. | [09:33] |
| PRD-FR-03 | Permitir selecionar status de pedido por endpoint e filtrar antes de inserir eventos na outbox. | [09:33–09:34] |
| PRD-FR-04 | Criar evento de outbox atomicamente com a mudança de status; falha ao inserir evento reverte a transação. | [09:06], [09:40–09:41] |
| PRD-FR-05 | Persistir snapshot do payload no momento da mudança, para que alterações posteriores não mudem o evento. | [09:51–09:53] |
| PRD-FR-06 | Processar eventos por worker em processo separado, consultando pendências por polling a cada dois segundos. | [09:09–09:11] |
| PRD-FR-07 | Aplicar até cinco tentativas com backoff 1m/5m/30m/2h/12h e mover falha terminal para DLQ separada. | [09:17–09:18] |
| PRD-FR-08 | Permitir replay manual de item DLQ por endpoint administrativo com role `ADMIN` e registro do administrador que iniciou o replay. | [09:18–09:19], [09:35–09:36] |
| PRD-FR-09 | Assinar o corpo do webhook com HMAC-SHA256 usando secret exclusiva por endpoint e suportar rotação com 24h de sobreposição. | [09:19–09:22] |
| PRD-FR-10 | Entregar com semântica at-least-once e identificador UUID `X-Event-Id`, permitindo deduplicação no cliente. | [09:24–09:26] |
| PRD-FR-11 | Disponibilizar histórico de até 100 entregas recentes por endpoint com status, payload, resposta e duração. | [09:34] |
| PRD-FR-12 | Enviar payload JSON enxuto de mudança de status sem itens do pedido, com os campos definidos na reunião. | [09:43–09:44] |

## 7. Requisitos não funcionais

| ID | Requisito | Fonte |
| --- | --- | --- |
| PRD-RNF-01 | URL de destino deve usar HTTPS; URL HTTP deve ser recusada. | [09:23] |
| PRD-RNF-02 | Payload acima de 64KB deve falhar sem truncamento. | [09:23–09:24] |
| PRD-RNF-03 | Requisição HTTP outbound deve ter timeout de 10 segundos; timeout aciona falha e retry. | [09:42] |
| PRD-RNF-04 | A mudança de status e o evento outbox devem ser atômicos; cliente externo não deve bloquear a transação de pedido. | [09:04], [09:06], [09:40–09:41] |
| PRD-RNF-05 | A solução deve reutilizar MySQL/Prisma e padrões do projeto para módulo, erros `WEBHOOK_*`, validação, middleware e Pino. | [09:27–09:30] |
| PRD-RNF-06 | O worker separado usa o mesmo banco, com instância Prisma própria por processo. | [09:11], [09:30] |
| PRD-RNF-07 | A entrega é at-least-once; consumidores devem tolerar duplicatas identificadas por `X-Event-Id`. | [09:24–09:26] |
| PRD-RNF-08 | Worker único mantém ordenação implícita por pedido; não há garantia de ordenação global nem após paralelização. | [09:12–09:14] |

## 8. Decisões e trade-offs principais

- **Outbox no MySQL:** preserva atomicidade e usa infraestrutura existente; adiciona escrita, polling e necessidade de índices/manutenção ([09:06–09:09]).
- **Worker separado com polling:** evita acoplar entrega à API e atende o intervalo aceito; mantém consultas periódicas e primeira versão com worker único ([09:09–09:13]).
- **Retry e DLQ:** cinco tentativas evitam tanto descarte cedo quanto eventos pendurados indefinidamente; falhas finais exigem acompanhamento e replay ([09:15–09:19]).
- **HMAC por endpoint:** reduz impacto de vazamento de uma secret; aumenta a responsabilidade de gestão e rotação para cliente e plataforma ([09:19–09:22]).
- **At-least-once:** simplifica entrega resiliente; consumidores precisam deduplicar eventos repetidos ([09:24–09:26]).
- **Padrões existentes:** reduz novas dependências e mantém consistência; exige integração cuidadosa na transação e no wiring do projeto ([09:27–09:30], [09:40–09:41]).

Ver decisões detalhadas nos [ADRs](adrs/README.md) e a proposta técnica em [RFC](RFC.md).

## 9. Dependências

- OMS existente em Node.js/TypeScript, Express, MySQL e Prisma.
- Banco MySQL compartilhado pela API e pelo processo worker.
- Autenticação JWT atual; usuários autenticados podem operar configurações. A identidade de cliente não é inferida do JWT atual; `customer_id` é informado na API ([09:31–09:33]).
- Revisão de segurança de HMAC e geração de secret antes do deploy; Sofia pediu pelo menos dois dias úteis ([09:46]).
- Não há dependência de Redis ou broker adicional ([09:07]).

## 10. Riscos e mitigação

Probabilidade qualitativa é uma avaliação do documento, já que a reunião não atribuiu probabilidades numéricas.

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Endpoint do cliente indisponível durante a janela de retries | Média | Alto: notificações atrasam e chegam à DLQ | Backoff acordado, DLQ persistente, histórico de entregas e replay administrativo ([09:17–09:19]). |
| Duplicatas por retry/replay da semântica at-least-once | Média | Médio: cliente pode processar a mesma mudança mais de uma vez | `X-Event-Id` estável e orientação de deduplicação aos clientes ([09:24–09:26]). |
| Vazamento ou rotação incorreta de secret | Baixa a média | Alto: falsificação de notificações do endpoint afetado | Secret única por endpoint, HMAC-SHA256, rotação com 24h de sobreposição e revisão de segurança ([09:19–09:22], [09:46]). |
| Crescimento de outbox/histórico sem política de retenção definida | Média | Médio: consultas e armazenamento podem degradar | Índices por status/data, batches pequenos e observação; definir retenção em trabalho futuro ([09:08]). |

## 11. Critérios de aceitação

- [ ] Cliente cadastra endpoint HTTPS e recebe secret; HTTP é recusado.
- [ ] Cliente escolhe status e só eventos correspondentes são enfileirados.
- [ ] Mudança de status commitada e snapshot outbox sempre aparecem juntos; falha de persistência reverte ambos.
- [ ] Worker separado envia payload snapshot em JSON, com HMAC e headers acordados, sem bloquear a API.
- [ ] Timeout é de 10 segundos; retries seguem política definida e falha terminal aparece em DLQ.
- [ ] Replay de DLQ exige `ADMIN` e registra o ator.
- [ ] Cliente consulta histórico recente e consegue identificar status, payload, resposta e duração.
- [ ] Documentação de integração explica at-least-once e deduplicação com `X-Event-Id`.

## 12. Estratégia de testes e validação

- Validar transação: sucesso grava mudança, histórico e outbox; falha simulada na outbox causa rollback do conjunto.
- Validar seleção de eventos: status inscrito cria evento e status não inscrito não cria.
- Validar contrato de payload, assinatura HMAC, rotação e limite de 64KB; confirmar segredo não aparece em listagens/logs.
- Validar worker para sucesso, timeout, falha HTTP, sequência de retries, transferência à DLQ e replay por admin.
- Validar autenticação, role `ADMIN` no replay e isolamento de acesso a configurações/histórico por cliente; este último requer definir política de autorização por tenant, não detalhada na reunião.
- Fazer teste ponta a ponta de mudança de status até recebimento e confirmação pelo endpoint de teste; medir latência e observar polling/pendências.
- Revisar segurança de URL outbound e tratamento de secrets antes do deploy, como pedido pela responsável de segurança.
