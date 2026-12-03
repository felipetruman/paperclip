# Plano de implementação · Conciliação de uso e custos de execuções Codex

> Executar tarefa por tarefa com `superpowers:executing-plans` após revisão da [spec](../../docs/superpowers/specs/2026-12-03-codex-run-accounting-design.md). As caixas registram trabalho futuro.

**Objetivo** · Reconciliar eventos de custo do Codex com garantias de idempotência e escopo por empresa.

**Arquitetura e stack** · TypeScript, Express, Drizzle e PostgreSQL. Reutilizar `costService` e a integração de orçamento existentes.

## Restrições e pontos de revisão

- Dados ausentes ficam pendentes. Zero só representa zero reportado, com unidade e fonte explícitas.
- Empresa e agente são validados pelo contexto canônico; operação concorrente precisa de deduplicação atômica.
- Usar instância de laboratório com agentes sintéticos e pausados. Preservar comportamento do orçamento e trilha de mutações.

## Marcos para implementação

### 1. Mapear o caminho real do evento

**Arquivos** · `server/src/services/costs.ts`, `server/src/routes/costs.ts`, `packages/db/src/schema/cost_events.ts` e adaptador Codex identificado no checkout.

- [ ] Registrar SHA, contrato de ingestão, run ID, fonte e unidade. Identificar caminhos que enviam custo ao serviço e acionam avaliação de orçamento.
- [ ] Localizar se já existe identificador estável de ocorrência, chave única e transação. Documentar comportamento atual para custo ausente, zero e replay.
- [ ] Especificar fixture normalizada com empresa, agente, execução, ocorrência e estado da medição.
- [ ] Testar serviço atual com fixtures e registrar quais lacunas exigem mudança.

### 2. Provar deduplicação e escopo

**Arquivos** · `server/src/services/costs.ts`, schema de eventos e testes de integração do serviço.

- [ ] Escrever casos de dois retries simultâneos, mesmo ID em outra empresa, ausência de medição e zero confirmado.
- [ ] Executar no banco descartável e registrar falha inicial do caso novo. Fixar a chave com escopo mínimo que preserve a identidade do evento.
- [ ] Reutilizar a garantia existente quando comprovada. Se faltar, revisar migração aditiva com entradas históricas e mecanismo atômico que impeça dupla contagem.
- [ ] Rodar suíte novamente e confirmar que duplicação não atualiza gasto nem aplica um segundo efeito sobre orçamento.

### 3. Conferir reconciliação e operação

**Arquivos** · `server/src/routes/costs.ts`, documentação do adaptador e `doc/plans/` na entrega.

- [ ] Validar autorização do ator da empresa e consultas por faixa temporal. Registrar evidência por origem e data, sem prompts.
- [ ] Ensaiar auto-pausa no limite canônico com conta de laboratório. Testar que evento pendente não autoriza inferir ausência de gasto.
- [ ] Rodar `pnpm -r typecheck`, `pnpm test:run` e `pnpm build`. Em caso de mudança de schema seguir `AGENTS.md` e registrar migração e compatibilidade.
- [ ] Entregar um dossiê com total, caso concorrente, isolamento de empresas e lacunas. Qualquer ativação operacional exige revisão própria.

## Evolução após o marco

| Próxima fase | Pré-condição e entrega |
| --- | --- |
| Conciliação com instância real | Aprovar acesso, escopo e política quando evidências históricas forem disponíveis. |
| Handoff ao escritório visual | Publicar apenas estado operacional necessário após definir contrato e autorização entre Paperclip e Habblaud. |
| Operação persistente | Desenhar restart, retomada e limites em uma spec que preserve checkout e orçamento canônicos. |

## Encerramento e reversão

Aceite exige prova da unicidade atômica, conhecimento de custo explícito, isolamento entre empresas e auto-pausa correta. Se deduplicação não for demonstrável, bloquear adoção e preservar as evidências originais.
