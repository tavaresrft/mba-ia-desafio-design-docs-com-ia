# ADR-005 — Entrega at-least-once identificada por evento

## Status

Aceito na reunião técnica; aguardando revisão documental.

## Contexto

[09:24–09:26] A reunião aceita duplicatas e define UUID em `X-Event-Id` para deduplicação pelo consumidor.

## Decisão

Oferecer semântica at-least-once. Gerar UUID quando o evento entra na outbox e enviá-lo como `X-Event-Id`; consumidores deduplicam usando esse identificador.

## Alternativas Consideradas

Exactly-once: descartada por exigir coordenação dos dois lados e maior complexidade ([09:25] Diego).

## Consequências

Positivas: recuperação por retry sem protocolo distribuído de confirmação. Negativas: consumidor pode receber duplicatas e precisa implementar deduplicação; a plataforma não garante processamento exatamente uma vez.

## Referências

- [Transcrição](../../TRANSCRICAO.md) nos timestamps indicados.
- [RFC da feature](../RFC.md) (a proposta técnica será consolidada neste documento).
