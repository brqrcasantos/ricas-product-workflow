---
name: bom-dia
description: Rotina matinal de trabalho do Ricas. Use quando o usuário disser "/bom-dia", "bom dia", "começar o dia", "foco do dia" ou pedir o briefing matinal. Carrega o contexto do vault Obsidian, revisa transcrições novas do tape e entrega o resumo de prioridades do dia. Vault: /Users/ricas/Documents/ricas-notes
---

# Bom Dia — Rotina Matinal de Trabalho do Ricas

Objetivo: em uma única invocação, preparar o dia. Execute os passos em ordem e termine com o resumo de foco.

- **Vault:** `/Users/ricas/Documents/ricas-notes`
- **Estilo de saída:** direto, bullets, negrito nos termos-chave (perfil do Ricas). Sem preâmbulo.

---

## Passo 1 — Carregar contexto (completo)

Execute a skill **`obsidian-context`** no modo **completo** (todos os 5 passos) — não use o quick. Além dos arquivos core (Passo 1) e da atividade recente dos últimos 7 dias (Passo 3), o completo traz a **descoberta por tags/links/backlinks (Passo 2)** e a **análise estrutural (Passo 4): orphans recentes, unresolved links e tags counts** — é aí que ideias soltas e gaps se perdem no quick. Não repita o conteúdo cru — extraia só o acionável.

> Para não virar ruído diário, no Passo 4 foque o que o próprio `obsidian-context` recomenda: **orphans criados nos últimos 14 dias** e **unresolved links mais frequentes** (não a lista crua inteira).

## Passo 2 — Revisar transcrições novas do tape

- Liste `tape-transcriptions/*.md`.
- **Antes de conectar, blinde contra sobrescrita:** se a transcrição é de uma reunião **recorrente** (nome de arquivo que se repete entre dias, ex.: dailies, alinhamentos de líderes), **renomeie-a anexando a data do frontmatter** (ex.: `... 2026-06-16.md`). O tape reexporta no nome-base e sobrescreveria a versão anterior — apagando inclusive o cabeçalho 🔗 e o conteúdo do dia anterior.
- Identifique as transcrições **ainda não conectadas**: as que **NÃO** têm o bloco `> 🔗 **Conexões KM**` no topo (logo após o frontmatter). Essas são as novas, geradas desde a última revisão.
- Para cada nova, proponha (sem aplicar ainda):
  - **Pessoas** → normalizar via [[Glossário de Pessoas - Apelidos]] (mapa de apelidos/grafias)
  - **Assuntos / cards** → linkar a notas existentes ou marcar como nota a criar
  - **TODOs / decisões** relevantes
  - **Notas a criar / atualizar**
- Se nenhuma transcrição nova, diga **"sem transcrições novas para revisar"** e siga.
- **Não altere arquivos neste passo sem o "ok" do Ricas.** Primeiro apresenta o panorama, depois executa sob comando.
- **Transcrições sensíveis** (desabafos pessoais, conflito de pessoas, burnout): NÃO enriquecer no grafo público — só sinalizar que existem e tratar à parte.

## Passo 3 — Resumo de foco do dia

Com base no Dashboard, no [[TODO Master]] e no que foi carregado, apresente neste formato:

**🎯 Prioridades de hoje** — o que está em movimento, com origem (daily/reunião/data)
**🚫 Bloqueios abertos**
**✅ Action items pendentes** — com responsável e data quando houver
**🆕 Das transcrições** — pendências novas surgidas no Passo 2
**📅 Datas/prazos próximos** — releases, certificações, reuniões marcadas
**💡 Ideias soltas** — orphans criados nos últimos 14 dias (do Passo 4) que merecem atenção
**🔍 Gaps** — unresolved links mais frequentes (conceitos referenciados mas nunca formalizados)

Feche perguntando: **"Por onde você quer começar?"**

---

## Passo 3.5 — Manter o Dashboard.canvas em dia
O `Dashboard.canvas` é estático (não se atualiza sozinho). Ao rodar o /bom-dia, ajuste o bloco **"🎯 Foco da semana"** dele para apontar para as **peças ativas do momento** (ex.: briefing da weekly vigente, status/comunicação da release atual, user story em andamento). Mantenha os nós de **hubs perenes** (Dashboard Diário, TODO Master, Pendências, Glossário) fixos. Só edite se houver peça nova relevante — não recriar à toa. Verifique que todo `file` referenciado existe (evitar nó quebrado).

## Passo 4 — Sugerir a skill de PM certa
Quando o resumo expuser uma situação que pede método, **sugira a skill correspondente** (não execute sem pedido):
- Demanda nova e vaga → `/discovery` (depois Spike se faltar conhecimento técnico)
- Backlog a priorizar → `/prioritize`
- Demanda priorizada indo pro board → `/user-stories` + `/acceptance-criteria`
- Roadmap / crescimento de time → `/roadmap` + `/strategy`
- Métricas / valor do DS → `/okr` + `/north-star`
- Comunicar status/entrega à liderança → `/stakeholder-update` + `/release-notes`
- Antes de uma aposta grande → `/pre-mortem`

Mapa completo: [[Workflow PM - Skills por Momento]].

## Passo 5 — Gravar a Nota do Dia (a primeira nota que o Ricas lê)
Persista o resumo do Passo 3 numa **nota única do dia**, que é o ponto de entrada da manhã. O Ricas é AuDHD — **mantenha simples, sem overlap**: poucas seções, no máximo **3 prioridades**, e uma frase de entrada.

- **Onde:** `Bom Dia/<AAAA-MM-DD>.md` (pasta `Bom Dia/`, nome em data ISO para ordenar e ser gerado por script). **Não** usar o nome `Daily <data>` — esse colide com as notas de reunião.
- **Estrutura** (segue `Templates/Bom Dia.md`): `🌅 Bom Dia — <data>` · `> Comece por aqui →` (1 frase) · `🎯 As 3 de hoje` (só 3) · `▶️ Plano do dia` (blocos, ordem sugerida) · `🚫 Atenção / bloqueios` · `🗓️ Prazos próximos`.
- **Idempotente:** se a nota do dia já existe, atualize-a (não duplique).
- Quando rodando interativo, depois de gravar a nota, feche com **"Por onde você quer começar?"** (Passo 3).

## Modo autônomo (LaunchAgent das 08:00, seg–sex)
A rotina roda sozinha todo dia útil às 08:00 via `~/Library/LaunchAgents/com.ricas.bom-dia.plist` → `~/.claude/skills/bom-dia/gerar-nota-do-dia.sh` (Claude headless). Sem humano para dar "ok", então neste modo:
- **Gere SOMENTE a Nota do Dia (Passo 5).** É a única escrita permitida.
- **Read-only no resto:** NÃO conecte transcrições, NÃO edite outras notas, NÃO mexa no Canvas. Esses passos (2, 3.5) ficam para quando o Ricas rodar `/bom-dia` manualmente.
- Para ser rápido e robusto, leia um conjunto enxuto (`TODO Master.md`, notas de projeto ativas, daily/weekly mais recente) — não precisa rodar o `obsidian-context` completo.
- Ao final, o script notifica no macOS ("🌅 Nota do Dia pronta"). Log em `~/.claude/skills/bom-dia/last-run.log`.

## Notas de implementação
- Verificar o status real no Jira (`smiles.atlassian.net`) quando o foco do dia envolver cards CDCOM, em vez de confiar só na anotação.
- Não duplicar tarefas: o [[Dashboard Diário]] (dataview) já agrega os `- [ ]` abertos do vault.
- Converter datas relativas em absolutas no resumo.
