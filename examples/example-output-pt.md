# Marfin Skills Marketplace — Release 2026.05

Catálogo cresceu de 4 pra 15 skills (mais 11 em breve), checkout PIX entrou em produção e o instalador agora baixa via GitHub direto. Mês de polishing forte: 14 fixes de runtime + DX, e a parceria com @estoicodiario chegou ao catálogo.

## Novidades

- 20 skills founder solo no catálogo, com flag de `em breve` controlando o que está live (#24, #25, #26)
- Pack pago R$ 497 PIX via AbacatePay com webhook HMAC e claim de delivery (#24)
- Skills "Stoic Morning Pages" e "Método 3-3-3" lançadas em parceria com @estoicodiario (325k seguidores) (#28, #29)
- Pitch Deck Roast live: primeira skill founder solo trophy, com install one-liner e MCPs opcionais (Filesystem, Web Search) (#27)
- 4 skills founder solo trophy publicadas: Cold Email Engine, Competitor Teardown, Weekly Review e PRD Writer (#30, #31)

## Melhorias

- Imports relativos da API agora carregam corretamente em runtime ESM da Vercel — funções deixaram de retornar 500 silencioso (#18)
- Checkout PIX agora valida o telefone do cliente antes de chamar a AbacatePay, evitando erro críptico de payload (#19, #20)
- Página de espera do PIX para de vazar fora do card em telas pequenas (iPhone mini e similares) (#21)
- Webhook do AbacatePay valida assinatura HMAC com a chave pública correta lendo o corpo cru, sem reformatar (#22)
- Validação opcional de query-secret no webhook agora é condicional — não bloqueia mais quem não configurou o segundo fator (#23)
- Instalador da skill agora baixa via raw.githubusercontent.com (workaround do Bot Fight Mode da Vercel que estava interceptando shell scripts) (#36, #37)

## Correções

- Referências antigas a `marfin-co` substituídas por `marfin-lab` no installer e em README das skills (#33, #34, #35)
- Slug de pasta corrigido: `estoic-morning-pages` virou `stoic-morning-pages` (grafia inglesa correta) (#32)

## Breaking

Nenhum nessa release.

## Hook pra anunciar

> "Catálogo de Marfin Skills passou de 4 pra 15. PIX rolando, parceria com @estoicodiario no ar, instalador one-liner. marfin.co/skills."

---

*Changelog gerado via Marfin Skills + Changelog from Commits*
*marfin.co/skills/changelog-from-commits*
