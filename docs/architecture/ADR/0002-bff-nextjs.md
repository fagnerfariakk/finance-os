# ADR 0002 — BFF via Next.js, sem backend separado

**Documento:** docs/architecture/ADR/0002-bff-nextjs.md
**Versão:** 1.0
**Status:** Aceito
**Epic:** Transversal (arquitetura)
**Task:** AUDIT-H2
**Última Atualização:** 2026-12-11
**Decisor:** Product Owner

---

# 1. Contexto

O ARCHITECTURE_BASELINE (Seções 2, 5 e 10) registra como decisão aprovada e em vigor o padrão **BFF (Backend for Frontend) via Next.js App Router, sem backend separado**, com `apps/api` mantido apenas como diretório reservado.

Em 2026-08-09, o commit `cfdc7f9` (branch `audit/epic-001-snapshot`) introduziu um backend **NestJS** completo em `apps/api` e substituiu o schema de Identity por um schema financeiro. O acompanhamento operacional no Notion passou a tratar esse backend como estado atual ("API NestJS funcional na porta 3001"). Essa mudança nunca foi registrada no Git, que o próprio modelo operacional do projeto define como fonte única da verdade (SSOT) para código e arquitetura.

A auditoria de 2026-12 (achado H2) identificou a divergência e pediu uma decisão explícita.

---

# 2. Decisão

**Fica confirmado o BFF via Next.js App Router como a arquitetura oficial do FinanceOS.**

- Toda comunicação entre frontend e persistência ocorre por Route Handlers e Server Actions dentro de `apps/web`.
- `apps/api` permanece como diretório reservado, sem aplicação ativa.
- O backend NestJS da branch `audit/epic-001-snapshot` **não será incorporado** ao `develop`.

---

# 3. Consequências

- **Código do snapshot:** o NestJS (`apps/api/src/**`) e as dependências NestJS adicionadas ao `package.json` da raiz são descartados. Os achados de auditoria H5 (API sem autenticação), M8 (API sem validação) e L1 (versões NestJS duplicadas) deixam de se aplicar.
- **Schema financeiro:** a modelagem de `Account`, `Transaction` e `Category` do snapshot não é descartada como ideia, mas deve ser **refeita sobre o modelo de Identity** em vigor (com `tenantId`, soft delete e auditoria), como nova migration, conforme DATABASE. Essa decisão de schema é tratada separadamente.
- **Acompanhamento operacional:** o Notion deve deixar de registrar a API NestJS como estado atual, e as tasks que dependem dela devem ser replanejadas para Route Handlers e Server Actions.
- **Processamento em segundo plano:** importadores (EPIC-006) e Open Finance (EPIC-010) podem exigir trabalho assíncrono fora do ciclo de requisição. Isso **não** reabre esta decisão: será tratado como decisão própria (por exemplo, um worker em `packages/` com fila no Redis já provisionado) quando a primeira necessidade concreta surgir.

---

# 4. Alternativas Rejeitadas

- **Backend NestJS separado (`apps/api`)** — rejeitado. Para o escopo atual (usuário individual e família) duplica camadas (validação, autenticação, DTOs) e acrescenta um segundo processo para implantar e operar, sem ganho correspondente. Também contradiz a decisão vigente e reabre a documentação legada já arquivada em `docs/archives/legacy-v0/`.
- **Híbrido (Next.js para a UI e NestJS para a API pública)** — rejeitado por ora. APIs públicas e webhooks estão previstos apenas como expansão futura (API Seção 10). Quando forem decididos, este ADR poderá ser substituído por um novo.

---

# 5. Referências

- ARCHITECTURE_BASELINE — Seções 5 (Arquitetura BFF) e 10 (Registro de decisões).
- API — Seções 3 e 4 (Route Handlers e Server Actions).
- DATABASE — modelo de Identity em vigor.
- DOCUMENT_HIERARCHY — Seção 7 (conflitos entre documentos e estado real).
