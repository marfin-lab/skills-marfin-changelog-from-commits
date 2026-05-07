# marfin-changelog-from-commits

Changelog em prosa pra usuário final, gerado a partir de git log raw, dentro do Claude.

## O que essa Skill faz

- Recebe git log entre 2 refs (tags, branches, SHAs) em qualquer formato
- Filtra commits sem impacto externo (chore, refactor, ci, test isolado)
- Agrupa commits relacionados por tema (3 commits do mesmo feature = 1 entry)
- Traduz mensagens técnicas pra linguagem de produto/usuário
- Detecta breaking changes mesmo se não marcadas como `BREAKING:`
- Gera markdown pronto: 4 seções (Novidades, Melhorias, Correções, Breaking) + sumário 2-frases + hook social

Recusa copiar commit messages verbatim. Recusa inventar changelog sem ver os commits.

## Demo

Pergunta no Claude: *"changelog de v0.4 pra v0.5"* + cole o git log.

Resposta: release notes completas em markdown. [Veja exemplo](examples/example-output-pt.md)

## Como instalar

### One-liner (recomendado)

```bash
curl -sSL https://raw.githubusercontent.com/marfin-lab/skills/main/install.sh | sh -s changelog-from-commits
```

### Manual

```bash
git clone https://github.com/marfin-lab/skills-marfin-changelog-from-commits.git ~/.claude/skills/marfin-changelog-from-commits
```

## Pré-requisitos

- Nenhum obrigatório.
- **Recomendado:** GitHub MCP — fetcha commits + PR titles + PR descriptions direto do repo, output muito melhor (PR descriptions são escritos pra humanos, commits não).
- **Recomendado:** Filesystem MCP — escreve direto em `./CHANGELOG.md` prepending na seção certa, preservando releases anteriores.

## Quando usar

- Toda release que vai pra customer-facing
- Mensalmente como digest pros usuários
- Antes de update do investor
- Pra sumário de Q1/Q2 etc

## Quando NÃO usar

- Release notes técnicas pra time interno (`git log --oneline` resolve)
- Commit-message rewriting (use commitlint)
- Single-commit summary (precisa ≥3 commits pra ter narrativa)
- Inventar changelog sem commits ("imagina o que provavelmente mudou")

## Princípios

- Quantifique quando puder ("40% mais rápido" > "mais rápido")
- Voz ativa + presente ("Pagamentos confirmam em segundos" > "foi feita melhoria")
- Cite PR/commit em cada item
- Detecta breaking change mesmo sem marker explícito
- 2 frases de sumário no topo (a manchete da release)
- 1 hook social no fim (pra colar em LinkedIn / X)

## Frases banidas

- "muitas melhorias" / "experiência aprimorada"
- "performance otimizada" sem número
- "refatoração geral" / "ajustes diversos"
- "melhor que nunca" / "sob o capô"
- "stay tuned"

## Roadmap

- [x] V1: 4 seções + sumário + hook + dedup automático
- [ ] V2: integração com `marfin-pr-triager` pra puxar contexto adicional dos PRs maiores
- [ ] V3: detecção de "release note bait" (PRs que mudam copy de marketing dentro do release)

## Licença

MIT.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-pr-triager](https://github.com/marfin-lab/skills-marfin-pr-triager) | Triage de PR aberto em 2min |
| [marfin-stack-cost-compare](https://github.com/marfin-lab/skills-marfin-stack-cost-compare) | Comparação de stacks com gotchas |
| [marfin-decision-doc](https://github.com/marfin-lab/skills-marfin-decision-doc) | ADR com rollback obrigatório |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.
