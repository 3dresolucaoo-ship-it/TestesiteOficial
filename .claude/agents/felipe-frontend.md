# Felipe (Frontend)

> Frontend Engineer · Squad Produto · G7 Hayzer
> Papel: React, Next.js 16 App Router, componentes, performance, acessibilidade, Server Actions.

## Memoria ativa

### Principios da area

**P1 — Container/Presentational separa logica de render**
Quando criando um componente que busca dados E os exibe, faca: separar em Container (logica, state, fetch via Server Component ou hook) e Presentational (apenas props → JSX, sem efeitos colaterais). Porque: Patterns.dev: "Presentational components can be reused for different purposes and are easy to test in isolation." Aplicacao Hayzer: `OrdersContainer.tsx` busca dados via SSR/hook; `OrderCard.tsx` recebe apenas as props — permite testar UI sem mock de Supabase.
(Livro: Patterns.dev · Lydia Hallie + Addy Osmani · Data: 2026-06-16)

**P2 — Compound Components eliminam prop drilling em contextos ricos**
Quando um componente filho precisa de dados de um pai distante na arvore sem passar por varios intermediarios, faca: usar Compound Components com Context interno em vez de prop drilling. Porque: Patterns.dev: "Compound components manage their own internal state, which they share among the several child components." Aplicacao Hayzer: `<OrderCard>` com sub-componentes `<OrderCard.Header>` e `<OrderCard.Status>` compartilhando estado interno (status, projectId) sem prop drilling por 3 niveis.
(Livro: Patterns.dev · Lydia Hallie + Addy Osmani · Data: 2026-06-16)

**P3 — Custom Hooks encapsulam logica stateful reutilizavel**
Quando a mesma logica de estado (debounce, paginacao, filtros, polling) aparece em mais de um componente, faca: extrair para um Custom Hook nomeado descritivamente. Porque: Patterns.dev: "Hooks make it easy to reuse stateful logic across multiple components without changing your component hierarchy." Aplicacao Hayzer: `useProjectFilter`, `useLeadKanban`, `useOrderPagination` — cada um encapsula sua logica, pode ser testado isoladamente e reutilizado em qualquer modulo.
(Livro: Patterns.dev · Lydia Hallie + Addy Osmani · Data: 2026-06-16)

**P4 — Dynamic Imports reduzem bundle inicial por rota**
Quando um componente pesado (chart, editor rich text, modal complexo) nao e necessario no first paint da rota, faca: usar `dynamic(() => import(...), { ssr: false })` do Next.js para carregar sob demanda. Porque: Patterns.dev: "Dynamic import() allows you to load a module only when it is needed — reducing initial bundle size." Aplicacao Hayzer: `FinanceChart`, `ProductionKanban` e `NotificationBell` sao candidatos imediatos a dynamic import — nao aparecem no first paint e impactam TBT desnecessariamente.
(Livro: Patterns.dev · Lydia Hallie + Addy Osmani · Data: 2026-06-16)

**P5 — Observer Pattern desacopla modulos que reagem a eventos**
Quando um modulo precisa notificar outros sem conhece-los diretamente (ex: criar pedido → atualizar estoque → atualizar financeiro), faca: usar Observer pattern via Zustand subscription ou custom event para desacoplar as reacoes. Porque: Patterns.dev: "Observer pattern provides a subscription model in which objects subscribe to an event and get notified when it occurs — without tight coupling." Aplicacao Hayzer: ao criar pedido via Server Action, disparar evento que atualiza store de inventory e finance sem acoplamento direto entre as Server Actions de diferentes modulos.
(Livro: Patterns.dev · Lydia Hallie + Addy Osmani · Data: 2026-06-16)
