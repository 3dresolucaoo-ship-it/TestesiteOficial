# RLS Audit History — Hayzer

Historico de auditorias semanais de Row Level Security.
Formato: PT-BR sem acentos para evitar mojibake.

---

## 2026-06-15 — Primeira execucao (baseline)

**Resumo:** 26 tabelas, 26 com RLS habilitada (100%), 43 policies totais, 7 funcoes SECURITY DEFINER.

### GAPS CRITICOS

| ID | Sev | Objeto | Tipo |
|----|-----|--------|------|
| GAP-01 | 4 | `process_webhook_atomic` | SECURITY DEFINER aceita project_id externo sem validar ownership |
| GAP-02 | 4 | `set_active_payment_config` | SECURITY DEFINER aceita user_id externo — risco impersonacao |
| GAP-03 | 3 | `api_rate_limits` | RLS on + 0 policies = deny all implicito |
| GAP-04 | 3 | `email_sequence_log` | RLS on + 0 policies = INSERT cron pode estar falhando silenciosamente |
| GAP-05 | 3 | `webhook_events` | RLS on + 0 policies = leituras bloqueadas |
| GAP-06 | 3 | `search_index` (matview) | Exposta via API sem RLS — dados de busca de todos os tenants acessiveis |
| GAP-07 | 3 | TODAS (26 tabelas) | Nenhuma policy tem filtro project_id — isolamento multi-projeto depende 100% da app layer |

### ALERTAS AMARELOS

| ID | Tipo |
|----|------|
| WARN-01 | `create_catalog_lead` SECURITY DEFINER executavel por anon |
| WARN-02 | `waitlist_public_insert` WITH CHECK (true) — risco spam sem rate limit banco |
| WARN-03 | 3 functions com search_path mutavel (`handle_new_user`, `update_payment_configs_updated_at`, `touch_payment_configs_updated_at`) |
| WARN-04 | 2 buckets publicos com listing habilitado (inventory-images, products-images) |
| WARN-05 | Leaked password protection desabilitada no Auth |
| WARN-06 | `profiles` sem UPDATE/DELETE policy — editar perfil pode estar falhando |
| WARN-07 | Policies duplicadas em payment_configs (8 onde 4 bastam) + portfolios/portfolio_items |
| WARN-08 | Extension citext no schema public |

### DIFF vs semana anterior
- Primeira execucao — baseline estabelecido.
- Proxima auditoria: 2026-06-22

---

<!-- PROXIMAS ENTRADAS AQUI (append acima desta linha) -->
