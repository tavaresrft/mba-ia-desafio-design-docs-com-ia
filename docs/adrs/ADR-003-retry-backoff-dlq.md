# ADR-003 — Retry exponencial e dead-letter queue

## Status

Aceito na reunião técnica; aguardando revisão documental.

## Contexto

[09:15–09:19] São debatidas tentativas indefinidas, três ou cinco tentativas e armazenamento de falhas. A decisão fecha cinco tentativas e DLQ separada com replay manual.

## Decisão

Após falha, repetir com intervalos de 1m, 5m, 30m, 2h e 12h; após o limite, persistir payload, motivo e timestamp em tabela separada de dead-letter. Permitir replay manual por endpoint administrativo.

## Alternativas Consideradas

Retry indefinido: mantém eventos pendurados se o cliente desaparece ([09:15] Diego). Três tentativas: pode descartar durante manutenção de duas horas ([09:16] Diego). Marcar failed na outbox: a tabela DLQ separada mantém leitura da outbox principal mais limpa e facilita evidência e replay ([09:18] Diego).

## Consequências

Positivas: janela de recuperação longa e falhas terminais inspecionáveis/reprocessáveis. Negativas: entrega pode atrasar muitas horas, DLQ exige operação e replay pode gerar duplicatas.

## Referências

- [Transcrição](../../TRANSCRICAO.md) nos timestamps indicados.
- [RFC da feature](../RFC.md) (a proposta técnica será consolidada neste documento).
