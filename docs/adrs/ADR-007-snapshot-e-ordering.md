# ADR-007 — Snapshot do payload e ordenação por pedido

## Status

Aceito na reunião técnica; aguardando revisão documental.

## Contexto

[09:12–09:14] A reunião limita ordenação à execução de worker único; [09:51–09:53] decide salvar payload renderizado no momento da inserção e usar UUID.

## Decisão

Persistir snapshot renderizado na outbox junto com UUID. O worker único processa pela ordem de criação, preservando ordenação implícita por pedido enquanto houver uma instância. Não prometer ordenação global nem preservação automática após paralelização.

## Alternativas Consideradas

Renderizar na hora da entrega: descartado porque uma alteração posterior no pedido mudaria o conteúdo histórico do evento ([09:52] Larissa). Escalar múltiplos workers sem estratégia adicional: não faz parte da garantia atual ([09:13] Diego).

## Consequências

Positivas: payload representa o estado do pedido no instante da transição e facilita replay consistente. Negativas: armazena cópia do payload e limita o desenho operacional a worker único para a ordenação descrita; escala paralela exigirá particionamento por `order_id` ou locks, como hipótese futura discutida.

## Referências

- [Transcrição](../../TRANSCRICAO.md) nos timestamps indicados.
- [RFC da feature](../RFC.md) (a proposta técnica será consolidada neste documento).
