# PR Review Bot — Log 2026-06-16

## Ciclo 08h BRT

**Hora execucao**: 16/06/2026 08:00 BRT (11:00 UTC)

### Resumo

| Acao | Quantidade |
|---|---|
| PRs vistos (open) | 31 |
| Candidatos (nao-draft, >30min) | 5 |
| Skipped — replay protection | 5 |
| Comentados | 0 |
| Auto-merged | 0 |
| Avisos >48h enviados | 5 |
| Fechados por timeout | 9 |

### PRs Skipped — Replay Protection

Todos Dependabot, ja com comentario do bot de ciclos anteriores:

- #189 `dependabot/npm_and_yarn/patches-91ce55ed69` — ciclo 15/06 16h
- #51 `dependabot/npm_and_yarn/posthog-js-1.376.0` — ciclo 25/05 16h
- #50 `dependabot/npm_and_yarn/hookform/resolvers-5.4.0` — ciclo 25/05 16h
- #49 `dependabot/npm_and_yarn/framer-motion-12.40.0` — ciclo 25/05 16h
- #48 `dependabot/npm_and_yarn/types/node-25.9.1` — ciclo 25/05 16h

### Avisos >48h Enviados

PRs Routine abertos entre 48h e 72h, sem aviso previo:

- #182 `claude/beautiful-dijkstra-tzs15u` (smoke-test 14/06, criado 14/06 09:10 UTC)
- #181 `claude/ecstatic-johnson-o0usp2` (error-scan 14/06, criado 14/06 01:07 UTC)
- #180 `claude/pensive-noether-xlboyz` (concorrencia 14/06, criado 14/06 00:12 UTC)
- #179 `claude/awesome-turing-y5610i` (log bot 13/06, criado 13/06 11:06 UTC)
- #178 `claude/serene-ramanujan-h0fo8m` (digest waitlist 13/06, criado 13/06 11:04 UTC)

### Fechados por Timeout (>72h sem /extend)

- #168 `claude/pensive-noether-1yhmb8` — pesquisa concorrencia 12/06 (aviso 14/06 08h)
- #169 `claude/ecstatic-johnson-i3vntb` — error-scan 12/06 (aviso 14/06 08h)
- #170 `claude/beautiful-dijkstra-ntx91b` — smoke-test 12/06 (aviso 14/06 08h)
- #171 `claude/serene-ramanujan-qfy2iu` — digest waitlist 12/06 (aviso 14/06 16h)
- #172 `claude/awesome-turing-hq413k` — log bot 12/06 manha (aviso 14/06 16h)
- #174 `claude/awesome-turing-4zyhr2` — log bot 12/06 tarde (sem aviso previo, >72h)
- #175 `claude/ecstatic-johnson-ntlfnw` — error-scan 13/06 (sem aviso previo, >72h)
- #176 `claude/pensive-noether-hkuiez` — concorrencia 13/06 (sem aviso previo, >72h)
- #177 `claude/beautiful-dijkstra-xck826` — smoke-test 13/06 (sem aviso previo, >72h)

### Observacoes

- PRs #174-#177 chegaram a >72h sem passar pelo aviso de >48h (ciclo 15/06 manha parece nao ter processado step 3 para esses PRs). Fechados diretamente per spec (>72h sem /extend = fechar).
- Nenhum PR Routine elegivel para auto-merge neste ciclo (todos draft, whitelist nao aplicavel).
- PRs Humano e Dependabot: sem acao alem de replay protection.
