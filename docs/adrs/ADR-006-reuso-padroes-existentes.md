# ADR-006 — Reutilizar padrões da aplicação

## Status

Aceito na reunião técnica; aguardando revisão documental.

## Contexto

[09:27–09:30] A equipe fecha módulo convencional, `AppError`, prefixo de erros, Pino, middleware, Zod e processo worker independente.

## Decisão

Implementar webhooks seguindo estrutura modular existente e reutilizar erros, logger, validação e middleware. O worker usa instância Prisma própria por processo. No código atual, `src/modules/orders/order.service.ts` implementa `changeStatus` com `Prisma.TransactionClient`; `src/shared/errors/app-error.ts` define `AppError`; `src/middlewares/error.middleware.ts` centraliza erros; `src/middlewares/auth.middleware.ts` implementa `requireRole`; `src/shared/logger/index.ts` cria logger Pino; `src/config/database.ts` cria PrismaClient.

## Alternativas Consideradas

Infraestrutura/framework novo para o módulo: não escolhido; a decisão explícita é reuso máximo ([09:30] Larissa). Compartilhar instância Prisma entre processos: inviável como instância de processo; cada processo cria a sua ([09:30] Bruno).

## Consequências

Positivas: consistência e menor variedade tecnológica; `changeStatus` já oferece transação para enfileirar evento atomicamente ([09:40–09:41] Bruno). Negativas: novo módulo precisa respeitar limites e convenções existentes; worker requer configuração e ciclo de vida próprios.

## Referências

- [Transcrição](../../TRANSCRICAO.md) nos timestamps indicados.
- [RFC da feature](../RFC.md) (a proposta técnica será consolidada neste documento).
