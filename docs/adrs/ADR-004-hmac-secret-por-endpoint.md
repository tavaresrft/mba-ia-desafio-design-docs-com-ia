# ADR-004 — Assinatura HMAC-SHA256 por endpoint

## Status

Aceito na reunião técnica; aguardando revisão documental.

## Contexto

[09:19–09:24] Segurança exige autenticidade e integridade, secret única por endpoint, rotação com período de sobreposição e HTTPS.

## Decisão

Assinar o corpo da requisição com HMAC-SHA256 usando secret exclusiva do endpoint; permitir rotação com secret antiga válida por 24 horas. Exigir URL HTTPS e rejeitar payload acima de 64KB como requisitos associados acordados.

## Alternativas Consideradas

Secret global: descartada explicitamente porque vazamento de uma comprometeria todos os endpoints ([09:21] Sofia). Truncar payload excedente: rejeitado; deve gerar erro ([09:23–09:24] Sofia/Larissa).

## Consequências

Positivas: validação de origem e integridade, contenção de impacto de vazamento e janela para rotação. Negativas: clientes precisam implementar validação HMAC e coordenar rotação; o sistema precisa proteger e gerenciar secrets.

## Referências

- [Transcrição](../../TRANSCRICAO.md) nos timestamps indicados.
- [RFC da feature](../RFC.md) (a proposta técnica será consolidada neste documento).
