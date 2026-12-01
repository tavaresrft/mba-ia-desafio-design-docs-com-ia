# ADR-002 — Worker separado com polling de dois segundos

## Status

Aceito na reunião técnica; aguardando revisão documental.

## Contexto

[09:09–09:11] A reunião escolhe polling a cada dois segundos e execução em processo separado; o requisito aceita entrega abaixo de dez segundos ([09:02] Marcos).

## Decisão

Executar worker Node separado da API, conectado ao mesmo banco, buscando periodicamente os eventos pendentes mais antigos, em polling de dois segundos.

## Alternativas Consideradas

Trigger MySQL: não notifica diretamente processo externo; polling atende latência acordada sem mecanismo improvisado ([09:09] Diego). Worker embutido na API: rejeitado porque reinício da API interromperia o worker ([09:11] Diego).

## Consequências

Positivas: isolamento de ciclo de vida e arquitetura operacional simples. Negativas: latência de até o intervalo de polling e consultas periódicas mesmo sem eventos. O acordo é de worker único; paralelismo futuro demanda nova decisão.

## Referências

- [Transcrição](../../TRANSCRICAO.md) nos timestamps indicados.
- [RFC da feature](../RFC.md) (a proposta técnica será consolidada neste documento).
