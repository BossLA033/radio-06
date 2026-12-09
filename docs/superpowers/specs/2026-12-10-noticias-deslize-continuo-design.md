# Spec: notícias em deslize contínuo como os destaques

Data: 2026-12-10 · Projeto: RAdio_06 (radio-06.vercel.app)

## Objetivo

A secção NOTÍCIAS da homepage passa a mover-se como a secção de Destaques: deslize **contínuo** a 30 px/s (modo `deslize` do `Carrossel.astro`), em vez do avanço por passos de 4 s (modo `auto`).

## Escopo

Em `RAdio_06`:

1. **`src/components/NoticiasSecao.astro`** (linha 15)
   - Trocar `auto setas intervalo={4000}` por `deslize velocidade={30} setas` no `<Carrossel id="noticiasCar" … rotulo="Notícias">`.
   - Nada mais muda: cartões, cartão de patrocinador, `id`, `rotulo` e setas ficam como estão.
2. **`tests/smoke.spec.ts`**
   - `a homepage tem 2 carrosséis automáticos, um em deslize` → afirmar **2 carrosséis em deslize** (`[data-deslize]` = 2) e **nenhum dos automáticos com `data-intervalo`** (`[data-auto][data-intervalo]` = 0); `[data-auto]` continua 2 (o componente emite `data-auto` em ambos os modos).
   - `as notícias avançam sozinhas` → reescrever no padrão do teste `os destaques deslizam continuamente`: verificar que o `scrollLeft` da faixa das Notícias progride continuamente ao longo do tempo.
   - `hover pausa e a seta seguinte dos destaques move a faixa` → o seletor `[data-carrossel][data-deslize]` com `toHaveCount(1)` passa a 2; substituir por `#destaquesCar` (o `id` que a secção já passa ao `Carrossel`).

## Efeito nos atributos HTML

- `[data-deslize]`: 1 → 2 (Destaques + Notícias).
- `data-intervalo="4000"`: deixa de existir **nas Notícias** (o modo deslize não o emite). Os 4 carrosséis estáticos (podcasts, vídeos, passou, programas) continuam a emitir `data-intervalo="4000"` por omissão do componente — pré-existente, fora de escopo.
- `[data-auto]`: continua 2.

## Comportamento esperado (grátis com o modo `deslize`)

- Loop infinito por clonagem dos itens (`aria-hidden` nos clones — leitores de ecrã não duplicam).
- Pausa no hover, foco, toque/clique e com a aba oculta; retoma de onde parou.
- `prefers-reduced-motion: reduce` → sem movimento.
- Setas ‹ › funcionam e pausam o autoplay; teclado (setas ← →) na faixa.
- Sem JavaScript a faixa continua arrastável.

## Fora de escopo

- `src/components/Carrossel.astro` e `src/lib/carrossel.ts` não são tocados.
- Velocidade/ritmo dos Destaques, outros componentes e outras secções não mudam.
- Conteúdo da secção (7 notícias + patrocinador) não muda.

## Critérios de aceitação

- A faixa das Notícias desliza continuamente a 30 px/s na homepage, igual aos Destaques.
- `npm run check`, `npm run lint`, `npm run test` e `npm run build` saem com código 0.
- `npm run smoke` verde (inclui os testes de carrossel actualizados).

## Deploy

Após verificação local, commit em `main` no repo `radio-06.git`; o Vercel faz o deploy automático (só fazer push se pedido).
