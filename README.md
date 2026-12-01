# Design docs — Webhooks de Notificação de Pedidos

## Sobre o desafio

Este repositório documenta uma proposta para adicionar webhooks outbound ao OMS existente. O pacote parte da transcrição de uma reunião técnica e da leitura da aplicação, organizando o problema e os requisitos de produto, a proposta arquitetural, as decisões registradas e os detalhes necessários para implementação.

A entrega é documental. Os documentos distinguem decisões fechadas, alternativas descartadas e questões que ficaram abertas; referências ao código apontam para componentes existentes e o Tracker liga as afirmações às fontes.

## Ferramentas de IA utilizadas

- **OpenAI Codex (GPT-6)**: leitura e síntese da transcrição e do repositório, redação dos documentos Markdown, revisão cruzada e atualização das checklists.
- **Shell (`rg`, `git`, Python)**: inspeção da estrutura e do código, conferência dos caminhos, links, IDs e formato do Tracker. Usado como ferramenta de validação local, não como IA.

## Workflow adotado

A transcrição foi lida para separar requisitos, decisões, alternativas e tópicos adiados. O código foi consultado para confirmar a transação de `changeStatus`, a composição dos módulos, os erros, a autenticação e o logger.

Os ADRs foram registrados primeiro; a RFC os consolidou em uma proposta arquitetural; o FDD detalhou fluxos e contratos; o PRD organizou a visão de produto; e o Tracker foi completado e auditado ao final. Em cada etapa, a IA trabalhou sobre arquivos locais e as alterações foram revisadas contra as fontes antes de marcar as tarefas.

## Prompts customizados

Prompt adaptado para identificar requisitos e decisões na transcrição:

```text
Leia TRANSCRICAO.md e extraia requisitos funcionais, restrições,
decisões confirmadas, alternativas descartadas e questões adiadas.
Para cada item, preserve timestamp e falante. Não transforme sugestões
em decisões e não infira requisitos sem evidência textual.
```

Prompt adaptado para revisar o desenho técnico contra o repositório:

```text
Confira cada caminho e integração citados no FDD contra os arquivos reais.
Verifique especialmente changeStatus e sua transação Prisma, autenticação,
requireRole, AppError, middleware de erro e Pino. Aponte afirmações que não
sejam sustentadas pelo código ou pela transcrição; mantenha propostas ainda
não decididas identificadas como propostas.
```

Prompt adaptado para auditar rastreabilidade:

```text
Audite docs/ contra TRANSCRICAO.md e o código. Verifique IDs únicos,
timestamps [hh:mm] Nome, caminhos existentes, links relativos e cobertura
do Tracker. Corrija inconsistências documentais sem alterar código da
aplicação nem inventar evidências.
```

## Iterações e ajustes

O trabalho ocorreu em ciclos sucessivos de elaboração e revisão por documento, seguidos de uma auditoria transversal. Ajustes concretos registrados:

1. Nos ADRs, sete decisões foram separadas em arquivos e as referências ao código foram conferidas; decisões secundárias de snapshot e ordenação ficaram distintas das decisões principais.
2. Na RFC, rate limiting, escala para múltiplos workers e retenção foram mantidos como questões em aberto. A auditoria corrigiu a formulação da ordenação para deixar claro que depende do worker único.
3. No FDD, métodos HTTP e formatos não decididos na reunião foram rotulados como propostas; `src/worker.ts` foi identificado como arquivo futuro, não existente no código atual.
4. No Tracker, a auditoria removeu IDs duplicados, substituiu padrões de caminho ADR com `*` pelos caminhos concretos e adicionou rastreabilidade para métricas e riscos.

Foram feitos cinco ciclos principais por entregável (ADRs, RFC, FDD, PRD e Tracker), além de uma revisão de integridade cruzada. Esse número conta as etapas registradas no fluxo de produção, não cada edição individual.

## Como navegar a entrega

Ordem sugerida:

1. [PRD](docs/PRD.md) — problema, público, escopo e requisitos.
2. [RFC](docs/RFC.md) — proposta de arquitetura, alternativas e questões abertas.
3. [ADRs](docs/adrs/README.md) — decisões arquiteturais individuais; os sete registros estão na mesma pasta.
4. [FDD](docs/FDD.md) — fluxos, contratos HTTP e integração com o código existente.
5. [Tracker](docs/TRACKER.md) — rastreabilidade de requisitos, decisões e evidências.
6. [Transcrição](TRANSCRICAO.md) — fonte da reunião.
7. O enunciado original está disponível no repositório base do desafio.
