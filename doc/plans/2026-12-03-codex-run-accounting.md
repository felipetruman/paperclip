# Plano inicial · Conciliação de uso e custos de execuções Codex

> **Para agentes de implementação** · Após aprovação da [spec](../../docs/superpowers/specs/2026-12-03-codex-run-accounting-design.md), use `superpowers:executing-plans` e atualize as tarefas com os caminhos e comandos confirmados na revisão alvo.

**Objetivo** · Preparar a validação do primeiro marco conforme a spec.

**Arquitetura** · A proposta reaproveita os contratos e os pontos de entrada descritos na spec. O primeiro passo confirma o mapa de arquivos antes de definir alterações.

## Tarefas

- [ ] **Ler o caminho canônico**. Mapear adaptador Codex, evento de custo, persistência e consulta. Registrar arquivos, unidade e lacunas da revisão atual.
- [ ] **Definir exemplos de conciliação**. Preparar fixtures para medição ausente, zero, uso observado, replay, concorrência e escopo de empresa.
- [ ] **Documentar o menor delta**. Se houver lacuna, especificar extensão pontual com contratos compartilhados e preservação de orçamento e auto-pausa.
- [ ] **Definir gates de validação**. Planejar `pnpm -r typecheck`, `pnpm test:run` e `pnpm build` e guardar evidência de cada cenário.

## Registro da validação

Registrar revisão, ambiente, comando ou procedimento, resultado, localização da evidência e pendências. A aprovação da spec e o preenchimento deste plano precedem a implementação.
