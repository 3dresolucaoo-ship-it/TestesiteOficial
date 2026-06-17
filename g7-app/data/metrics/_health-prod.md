# Health Prod — Hayzer

Historico dos smoke tests diarios 6h BRT.
Equivalente local de `Contextos Projetos/07 - Metricas/_Health prod.md` (OneDrive nao disponivel em execucao remota).

---

## 2026-06-17 | 06:00 BRT | ALERTA AMARELO

**Rotas**: 3/4 x 200 OK
- / : 200 OK
- /calculadora : 200 OK
- /waitlist : 200 OK (client-side rendering)
- /calculadora/pro : 404 (esperado ADR-024, 14o dia)

**Vercel**: READY | SHA 863e071 | "monitoring: error-scan 2026-06-17" | <12h | 0 erros em 20 deploys
**Supabase**: ACTIVE_HEALTHY | health OK | 3 leads waitlist | notifications OK | search_index OK
**Performance**: N/A (VERCEL_API_TOKEN ausente, 27o dia)

Alertas: 0 novos leads D+4 pos soft launch (13/06). Launch publico em 10 dias (27/06).
