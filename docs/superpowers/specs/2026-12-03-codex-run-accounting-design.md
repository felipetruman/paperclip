# Conciliação de uso e custos de execuções Codex

**Status** · Proposta inicial para revisão, 2026-12-03.

## Contexto e objetivo

A [SPEC V1](../../../doc/SPEC-implementation.md) define Paperclip como plano de controle com escopo por empresa. O [AGENTS.md](../../../AGENTS.md) exige preservar os gates e a auto-pausa de orçamento. A proposta inicial valida o que já é possível conciliar no fluxo de custo usando execuções fictícias.

## Abordagens e desenho proposto

| Abordagem | Consequência |
| --- | --- |
| Converter evidência do adaptador para o mecanismo de custo existente | Centraliza deduplicação e mantém as regras operacionais da empresa. |
| Criar um livro contábil paralelo | Dobra a conciliação e dificulta manter o orçamento coerente. |

Proposta para revisão: confirmar os contratos vigentes do adaptador e do serviço de custos antes de qualquer mudança. Cada observação associa empresa, agente e execução, traz fonte, unidade e estado de medição. Eventos ausentes ou incompletos são reportados como pendentes, sem transformar desconhecido em zero. Usar o identificador de ocorrência da origem em conjunto com o escopo disponível no mecanismo vigente para deduplicar replays e manter rastreabilidade.

## Critérios de aceitação

1. A fixture rastreia uma execução até a origem da medição e discrimina custo conhecido, zero reportado e medição indisponível.
2. Retries da mesma observação resultam em uma contabilização. O teste concorrente usa a garantia atômica do mecanismo existente ou bloqueia a proposta.
3. Uma empresa não consulta nem contabiliza dados de outra. A auto-pausa continua regida pelo fluxo canônico.
4. Toda execução de laboratório usa instância e dados sintéticos separados do ambiente operacional.

## Limites e decisão pendente

A revisão cobre a contabilidade de laboratório. Execuções reais, gastos e alterações de estado dos agentes exigem avaliação específica.
