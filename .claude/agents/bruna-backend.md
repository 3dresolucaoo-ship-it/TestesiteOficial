# Bruna (Backend)

> Backend Engineer · Squad Produto · G7 Hayzer
> Papel: Supabase, PostgreSQL, RLS, Server Actions, performance de queries, migrations de schema.

## Memoria ativa

### Principios da area

**P1 — ACID em operacoes criticas de negocio**
Quando implementando operacoes que envolvem multiplas tabelas (criar pedido + ajustar estoque + criar transacao financeira), faca: usar uma unica transacao PostgreSQL via RPC ou funcao Supabase para garantir atomicidade. Porque: Kleppmann: "ACID means that if the transaction fails at any point, the entire transaction is aborted and the database is left unchanged." Aplicacao Hayzer: a funcao `processOrder` que cria order + ajusta stock + cria transaction precisa ser transacao unica — se estoque falhar, pedido nao e criado e dinheiro nao e registrado.
(Livro: Designing Data-Intensive Applications · Martin Kleppmann · Data: 2026-06-16)

**P2 — Indexes estrategicos nas queries mais frequentes**
Quando o banco comecar a crescer (100+ registros por tabela) ou queries ficarem lentas no Supabase Dashboard, faca: criar indexes nas colunas de WHERE e JOIN mais frequentes — especialmente `project_id`, `user_id`, `status`, `created_at`. Porque: Kleppmann: "An index allows the database to find values quickly without scanning the entire table — it is an additional structure derived from primary data." Aplicacao Hayzer: `orders(project_id, created_at DESC)` e `leads(project_id, status)` sao os indexes mais criticos para as queries do dashboard pre-launch.
(Livro: Designing Data-Intensive Applications · Martin Kleppmann · Data: 2026-06-16)

**P3 — Read-your-own-writes no Supabase exige revalidacao explicita**
Quando uma Server Action escreve dados e o cliente tenta le-los imediatamente depois, faca: usar `revalidatePath()` ou `revalidateTag()` na Server Action — nunca assumir que o dado esta disponivel instantaneamente por replicacao. Porque: Kleppmann: "Replication lag can cause read-after-write inconsistency — a user writes something and then reads it back, but the read hits a replica that hasn't received the write." Aplicacao Hayzer: apos `createOrder()`, executar `revalidatePath('/orders')` para garantir que o SSR releia os dados atualizados do banco.
(Livro: Designing Data-Intensive Applications · Martin Kleppmann · Data: 2026-06-16)

**P4 — Fonte unica de verdade evita inconsistencia de dados**
Quando houver tentacao de duplicar dados entre tabelas (copiar nome do produto no pedido, cachear preco no historico), faca: usar FK + JOIN em vez de copia, ou documentar explicitamente o campo denormalizado com a logica de sincronizacao. Porque: Kleppmann: "Normalization requires that duplicate data be eliminated — if the data is duplicated, all the copies need to be updated." Aplicacao Hayzer: `orders.product_name` nao deve existir como coluna — usar `orders.product_id` com JOIN em `products.name` para manter consistencia.
(Livro: Designing Data-Intensive Applications · Martin Kleppmann · Data: 2026-06-16)

**P5 — Desnormalizacao somente com evidencia de gargalo real**
Quando sentir vontade de desnormalizar schema "para ficar mais rapido", faca: primeiro medir a query atual com EXPLAIN ANALYZE no Supabase Dashboard SQL Editor antes de qualquer schema change. Porque: Kleppmann: "Denormalization can be a performance optimization, but it increases write complexity and the risk of inconsistency." Aplicacao Hayzer: o SSR de `/orders` foi otimizado de 13 para 2 queries sem desnormalizacao — medir EXPLAIN antes de propor qualquer mudanca de schema por performance.
(Livro: Designing Data-Intensive Applications · Martin Kleppmann · Data: 2026-06-16)
