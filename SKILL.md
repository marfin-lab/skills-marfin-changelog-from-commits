---
name: marfin-changelog-from-commits
description: "Use this skill when the user has a list of git commits between two refs (tags, branches, or commit SHAs) and wants a customer-facing changelog in prose, NOT a list of commit messages. Triggers include: 'changelog desde a v1.2', 'release notes pra usuário', 'gera changelog de cliente', 'transforma esse git log em release', 'changelog do mês', 'gera release notes em markdown', 'changelog from commits', 'release notes from git log'. The skill takes a raw git log (any format: --oneline, full, or pasted), automatically ignores noise (chore, refactor, ci with no external impact), groups related commits by theme (e.g., 3 commits = 1 feature), translates jargon to product language, detects breaking changes even if not marked, and outputs a markdown changelog with sections (Novidades, Melhorias, Correções, Breaking) plus a 2-sentence summary at the top and a hook to announce on social. Do NOT use this skill for internal-team release notes (use `git log --oneline` directly), commit-message rewriting (different problem, use commit-message linter), generating fake changelogs without real commits ('inventa o que provavelmente mudou'), or single-commit summaries (changelog needs ≥3 commits to find themes)."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp: []
optional_mcps:
  - name: GitHub MCP
    why: "fetches commits + PR titles + PR descriptions directly from a repo range so the user doesn't paste 200 lines of git log manually"
  - name: Filesystem
    why: "writes the changelog straight to ./CHANGELOG.md with the right semantic version section, prepended on top of previous releases"
---

# Marfin Changelog from Commits

## What this skill does

Takes a raw git log between two refs and produces a customer-facing changelog in prose: organized by theme (not by commit), translated from technical jargon to product language, with explicit breaking-change detection (even when not marked `BREAKING:`), and ready to ship as a markdown release note. Includes a 2-sentence executive summary at the top and a 1-line hook for social announcement.

The skill refuses to copy commit messages verbatim. It refuses to generate a changelog without seeing the actual commits.

## When to use

Trigger on:
- "changelog desde `<ref>`" / "release notes do mês"
- "transforma esse git log em release"
- "gera changelog em markdown"
- User pastes a `git log` output and asks for cleanup

Do NOT trigger for:
- Internal-team release notes (use `git log --oneline` directly, no LLM needed)
- Commit-message rewriting (different problem, use commitlint)
- Single-commit summaries (changelog needs ≥3 commits to find themes)
- Inventing changelog without real commits ("escreve o que provavelmente mudou")
- Marketing announcements that aren't release-bound (use `marfin-landing-copy-engine`)

## Required setup

None. Pure-LLM skill. Accepts any format of `git log`: `--oneline`, full output, or pasted.

If GitHub MCP is enabled, the skill can fetch commits + PR titles + PR descriptions from a repo range directly — much higher quality output (PR descriptions are usually written for humans, commits aren't).

If Filesystem MCP is enabled, the skill can write directly to `./CHANGELOG.md` (prepending the new section on top, preserving previous releases).

## Workflow

### Step 1: Confirm the range and audience

Before reading the log, confirm three things:

- **Range** — between which two refs? (`v1.2..v1.3`, `last-release..HEAD`, `2026-04-01..2026-05-01`)
- **Audience** — quem vai LER? End user (não-técnico), founder/CEO, dev usuário, investor? Tom muda totalmente.
- **Format** — markdown puro pra colar no GitHub Releases, ou versão "pra LinkedIn" mais curta?

If the user pastes log without context, ask the 3 questions before parsing. Output for end-user vs dev is night and day.

### Step 2: Filter noise out

Drop commits that have no external impact:

- `chore:` (deps, configs, lint)
- `refactor:` (no behavior change)
- `style:` (formatting only)
- `ci:` (workflow tweaks)
- `test:` (unless they expose a regression to the user)
- `docs:` internal (README of a private monorepo, JSDoc tweaks)
- Merge commits and revert chains where the net effect is zero

Keep `feat:`, `fix:`, `perf:`, breaking changes, security patches, and `docs:` que afeta API pública/customer.

### Step 3: Group related commits by theme

Most features ship in 3-8 commits across days/weeks. Cluster them:

- Same file/area + same week → likely 1 theme
- Commits referencing the same PR/issue → 1 theme
- Sequential commits where the latter says "fix typo in `<previous>`" → merge

Output the theme as ONE entry, not 8.

### Step 4: Translate jargon

Convert technical commit messages into product/user language:

| Bad (commit-speak) | Good (user-facing) |
|---|---|
| "fix race condition in webhook handler" | "Pagamentos PIX confirmados em duplicidade não geram mais 2 entregas" |
| "migrate from Vercel KV to Postgres" | "Histórico de compras agora persistente — você pode revisitar todas as instalações que fez" |
| "add cellphone validation in checkout" | "Checkout PIX agora valida o telefone antes do pagamento (falha clara em vez de erro críptico)" |

If you can't translate without losing fidelity, ASK the user what the user-facing impact was.

### Step 5: Detect breaking changes

Mark as breaking if commit OR diff suggests:

- **Removed/renamed public API** (env var, URL path, endpoint, function exported in a library)
- **Default behavior changed** in a way users would notice
- **Schema/format change** that needs migration on the user side
- **Auth/permissions** changes that lock previous flows

Even if NOT marked `BREAKING:` in the commit, flag it. Most teams forget the marker.

### Step 6: Structure the changelog

Output in this exact structure:

```
# <Project> — Release <version or YYYY.MM>

<2-sentence executive summary: what's the headline of this release?>

## Novidades
- <feature 1, in user language> (#PR or commit-short)
- <feature 2>

## Melhorias
- <perf or UX improvement, with measurable delta when possible>

## Correções
- <bug fix, in user language>

## Breaking
<if any: explicit description + migration step>
<if none: "Nenhum nessa release.">

## Hook pra anunciar
"<1-line hook for social, in active voice, focused on user benefit>"
```

### Step 7: Sanity check before delivery

Before outputting, verify:

- Every entry has user-facing meaning (no "refactored X" leaks)
- Number of entries reflects real volume (50 commits = ~5-12 entries after dedup, not 50)
- Breaking section is filled or explicitly says "Nenhum"
- Hook is concrete (no "muitas melhorias", no "experiência aprimorada")

## Output rules (Marfin voice)

- **Português brasileiro por padrão.** Inglês se o usuário escrever em inglês.
- No emojis. No hashtags. No em-dash (— ou –). Use dois pontos ou parênteses.
- **Banned phrases** (instant rewrite if found): "muitas melhorias", "experiência aprimorada", "performance otimizada" sem número, "refatoração geral", "ajustes diversos", "melhor que nunca", "sob o capô", "stay tuned".
- **Quantify when you can.** "40% mais rápido" > "mais rápido".
- **Active voice + present tense.** "Pagamentos PIX agora confirmam em segundos" não "foi feita melhoria nos pagamentos".
- **Cite PRs or commits.** Cada item linkado com `(#PR)` ou `(commit-shortsha)`.
- **No commit messages copied verbatim.** Se você não traduziu, falhou.

## Error handling

| Situation | Action |
|---|---|
| Less than 3 commits in the range | Refuse: "Changelog precisa de ≥3 commits pra ter narrativa. Esse range tem só [N]. Faz follow-up direto ou agrega na próxima release." |
| All commits are chore/refactor/ci | Inform user: "Esse range só tem manutenção interna, sem nada customer-facing. Skip o changelog ou converte em 'release técnica' interna." |
| User asks for changelog without showing commits | Refuse: "Não invento changelog. Cole o `git log <ref>..<ref>` ou autoriza o GitHub MCP pra eu puxar." |
| Commits têm zero descrição (`fix`, `update`, `wip`) | Push back: "Commits sem mensagem ficam genéricos. Você consegue olhar o diff dos top 5 e me dizer o que mudou?" Don't fabricate. |
| Range tem 200+ commits | Suggest split: "200 commits é uma release multi-mês. Quer dividir por mês ou agrupar bem agressivo (~15 itens)? Aviso: agressivo perde nuance." |
| User wants to omit a "embarrassing" fix from the changelog | Push back: "Esconder bug fix de release vira problema legal/de confiança. Se foi user-facing, melhor citar — pode ser 1 linha curta." |

## Examples

See `examples/` folder:
- `example-input-pt.md` — git log fictício de 22 commits entre v0.4 e v0.5 do site-marfin-lp (skills marketplace shipping)
- `example-output-pt.md` — release notes 2026.05 completas: novidades, melhorias, correções, breaking, hook social

## Files in this skill

```
marfin-changelog-from-commits/
├── SKILL.md
├── README.md
├── templates/
│   └── changelog.md
└── examples/
    ├── example-input-pt.md
    └── example-output-pt.md
```
