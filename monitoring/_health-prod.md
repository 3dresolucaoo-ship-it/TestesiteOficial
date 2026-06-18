# Health Prod — Log Acumulado

Smoke test diario 06:00 BRT. Atualizado automaticamente.

---

## 2026-06-16 — ALERTA AMARELO

**Status geral:** ALERTA AMARELO
**Rotas:** 3/4 OK (/, /calculadora, /waitlist 200 via WebFetch). /calculadora/pro 404 esperado (ADR-024, 13o dia)
**Deployment prod:** 409684f — READY — ~8h (deploy 01:07 UTC / 22:07 BRT ontem via error-scan automation)
**Vercel:** 20 deploys listados, todos READY, zero erros. 2 deploys production em 24h (error-scan D+2 e D+3 — pipeline saudavel)
**Supabase:** ACTIVE_HEALTHY — health OK — 3 leads waitlist (0 novos D+3 pos soft launch) — notifications OK
**search_index:** AUSENTE em information_schema (tables e views, todos schemas). Inconsistente com D+1/D+2 OK via to_regclass. Verificar via pg_class.
**Performance:** N/A — VERCEL_API_TOKEN ausente (26o dia)
**Contexto:** D+3 pos soft launch (13/06). Launch publico em 11 dias (27/06).

Alertas:
- /calculadora/pro 404 esperado (ADR-024, 13o dia consecutivo)
- search_index: ausente em information_schema — verificar `SELECT to_regclass('public.search_index')` em prod
- VERCEL_API_TOKEN ausente ha 26 dias (Core Web Vitals indisponiveis)
- 0 leads reais captados pos soft launch (3 acumulados, todos testes de maio)

Notas:
- WebFetch voltou a retornar conteudo real em / e /calculadora (ontem 3/4 rotas com 503). Bot-protection mais permissiva hoje.
- /waitlist retorna "Carregando..." = CSR normal Next.js (sem 503 de ontem).

---

## 2026-06-15 — ALERTA AMARELO

**Status geral:** ALERTA AMARELO
**Rotas:** 3/4 confirmadas OK via Vercel MCP (/, /calculadora, /waitlist). /calculadora/pro inconclusivo (503 via WebFetch, era 404 ADR-024)
**Deployment prod:** 6f5ce76 — READY — ~8h (novo deploy hoje, era 07cc8c0 desde 11/06)
**Vercel:** 20 deploys listados, todos READY, zero erros. Novo deploy em main via commit monitoring/error-scan-2026-06-15.md
**Supabase:** ACTIVE_HEALTHY — health OK — 3 leads waitlist (0 novos D+2 pos soft launch) — notifications OK — search_index OK (to_regclass)
**Performance:** N/A — VERCEL_API_TOKEN ausente (25o dia)
**Contexto:** D+2 pos soft launch (13/06). Launch publico em 12 dias (27/06).

Alertas:
- WebFetch bot-protection expandiu: agora bloqueia /, /waitlist, /calculadora/pro com 503 (ontem so /calculadora/pro). Site confirmado funcionando via Vercel MCP. Futuros 503 via WebFetch = confirmar via MCP antes de alertar.
- /calculadora/pro: 503 via WebFetch (era 404 esperado ADR-024). Nao testado via MCP. 12o dia sem confirmacao ADR-024.
- VERCEL_API_TOKEN ausente ha 25 dias (Core Web Vitals indisponiveis)

Notas:
- /waitlist retorna NEXT_REDIRECT para / (possivel intencional — waitlist embutida na homepage)
- Sentry release tag visivel no HTML (hayzer@6f5ce76) — DSN conectado em prod?

---

## 2026-06-14 — ALERTA AMARELO

**Status geral:** ALERTA AMARELO
**Rotas:** 3/4 OK (/calculadora/pro 404 esperado ADR-024, 11o dia)
**Deployment prod:** 07cc8c0 — READY — ~71h (desde 11/06 02:50 UTC)
**Vercel 24h:** 7 deploys preview, todos READY, zero erros
**Supabase:** ACTIVE_HEALTHY — health OK — 3 leads waitlist (0 novos 24h) — notifications OK — search_index OK
**Performance:** N/A — VERCEL_API_TOKEN ausente (24o dia)
**Contexto:** Dia 2 pos soft launch (13/06). Launch publico em 13 dias.

Alertas:
- /calculadora/pro 404 esperado (ADR-024, 11o dia consecutivo)
- Producao 71h sem novo deploy em main (PRs preview pendentes de merge)
- VERCEL_API_TOKEN ausente ha 24 dias (Core Web Vitals indisponiveis)

Notas:
- waitlist_leads: 3 (correto). Contagem 6 em 12-13/06 era da tabela `leads` (CRM) — query anterior incorreta.
- search_index: existe como tabela (to_regclass OK). Verificar se GlobalSearch precisa de view.

---

## 2026-06-13 — ALERTA AMARELO

**Status geral:** ALERTA AMARELO
**Rotas:** 3/4 OK (/calculadora/pro 404 esperado ADR-024, 10o dia)
**Deployment prod:** 07cc8c0 — READY — ~55h (desde 11/06 02:50 UTC)
**Vercel 24h:** 7 deploys preview, todos READY, zero erros
**Supabase:** ACTIVE_HEALTHY — health OK — 6 leads total — notifications OK
**search_index:** AUSENTE em pg_views public (inconsistente com 11-12/06)
**Performance:** N/A — VERCEL_API_TOKEN ausente (23o dia)
**Contexto:** SOFT LAUNCH 13/06 — primeiro dia com usuarios reais

Alertas:
- search_index ausente em public schema (GlobalSearch pode estar degradado)
- Producao 55h sem novo deploy em main (varios PRs preview pendentes)
- VERCEL_API_TOKEN ausente ha 23 dias (Core Web Vitals indisponiveis)

---

## 2026-06-12 — ALERTA AMARELO

**Status geral:** ALERTA AMARELO
**Rotas:** 3/4 OK (/calculadora/pro 404 esperado ADR-024, 9o dia)
**Deployment prod:** 07cc8c0 — READY — ~31h
**Vercel 24h:** 5 deploys preview, todos READY, zero erros
**Supabase:** ACTIVE_HEALTHY — health OK — 6 leads total — notifications OK — search_index OK (via to_regclass)
**Performance:** N/A — VERCEL_API_TOKEN ausente (22o dia)
**Contexto:** 1 dia antes do soft launch 13/06

---

## 2026-06-11 — ALERTA AMARELO

**Status geral:** ALERTA AMARELO
**Rotas:** 3/4 OK (/calculadora/pro 404 esperado ADR-024, 8o dia)
**Deployment prod:** 07cc8c0 — READY — ~7h
**Vercel 24h:** 10 deploys, todos READY, zero erros
**Supabase:** ACTIVE_HEALTHY — health OK — 3 leads waitlist — notifications OK
**search_index:** encontrado via to_regclass (mudanca positiva vs dias anteriores)
**Performance:** N/A — VERCEL_API_TOKEN ausente (21o dia)

---

## 2026-06-10 — ALERTA AMARELO

**Status geral:** ALERTA AMARELO
**Rotas:** 3/4 OK (/calculadora/pro 404 esperado ADR-024, 6o dia)
**Deployment prod:** 9a062847 — READY — ~82h
**Vercel 24h:** 7 deploys, todos READY, zero erros
**Supabase:** ACTIVE_HEALTHY — health OK — 3 leads — notifications OK
**search_index:** AUSENTE (6o dia)
**Performance:** N/A — VERCEL_API_TOKEN ausente (20o dia)

---

## 2026-06-09 — ALERTA AMARELO

**Status geral:** ALERTA AMARELO
**Rotas:** 3/4 OK (/calculadora/pro 404 esperado ADR-024, 5o dia)
**Deployment prod:** 9a062847 — READY — ~58h
**Vercel 24h:** 10 deploys, todos READY, zero erros
**Supabase:** ACTIVE_HEALTHY — health OK — 3 leads — notifications OK
**search_index:** AUSENTE (5o dia)
**Performance:** N/A — VERCEL_API_TOKEN ausente (19o dia)
