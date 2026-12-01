# ADR-001 — Outbox transacional no MySQL

## Status

Aceito na reunião técnica; aguardando revisão documental.

## Contexto

[09:04] Bruno e [09:06–09:08] Diego/Larissa discutem chamada síncrona, Redis Streams e outbox; a decisão final é MySQL dentro da mesma transação que muda pedido e histórico.

## Decisão

Gravar o evento na tabela outbox no MySQL existente dentro da transação de mudança de status. Se a inserção falhar, a transação inteira deve falhar.

## Alternativas Consideradas

Chamada HTTP síncrona: descartada porque clientes lentos bloqueariam a mudança de status e falhas externas não devem provocar rollback de negócio ([09:04] Bruno). Redis Streams: discutido, mas adicionaria infraestrutura que o time pequeno não quer operar ([09:07] Diego).

## Consequências

Positivas: atomicidade com a mudança do pedido e sem novo serviço de fila. Negativas: o MySQL acumula o papel de armazenamento de eventos e precisa de índices e manutenção; a outbox adiciona escrita à transação.

## Referências

- [Transcrição](../../TRANSCRICAO.md) nos timestamps indicados.
- [RFC da feature](../RFC.md) (a proposta técnica será consolidada neste documento).
