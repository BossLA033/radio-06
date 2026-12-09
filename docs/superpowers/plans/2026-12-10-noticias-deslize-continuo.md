# Notícias em deslize contínuo Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A secção NOTÍCIAS da homepage passa do avanço por passos (4 s) para o deslize contínuo a 30 px/s, exactamente como os Destaques.

**Architecture:** Troca dos props do `<Carrossel>` em `NoticiasSecao.astro` (`auto intervalo={4000}` → `deslize velocidade={30}`). O modo `deslize` já existe e está provado nos Destaques (rAF, clonagem para loop, pausa, reduced-motion) — zero código novo no componente. Os 3 testes smoke que afirmam o modo antigo são actualizados primeiro (vermelho) e só depois a integração os faz passar (verde).

**Tech Stack:** Astro 5, Tailwind 4, Playwright smoke (`npm run smoke`, serve `dist/` via `astro preview`), Vitest (não muda), ESLint.

**Spec:** `docs/superpowers/specs/2026-12-10-noticias-deslize-continuo-design.md`

## Global Constraints

- Trabalhar **exclusivamente** na pasta `C:\Users\breno\Documents\Antigraviti_texte\RAdio_06` (repo `radio-06.git`), nunca em `RAdio_05`.
- Só estes ficheiros mudam: `src/components/NoticiasSecao.astro` e `tests/smoke.spec.ts`. Nada mais.
- Velocidade das Notícias: **30 px/s** (igual aos Destaques). Setas mantidas (`setas`).
- `src/components/Carrossel.astro` e `src/lib/carrossel.ts` **não são tocados**.
- Verificação obrigatória: `npm run check`, `npm run lint`, `npm run test` verdes; **`npm run build` antes de `npm run smoke`** (o preview serve `dist/`).
- Mensagens de commit em português, estilo do repo (`feat:`/`fix:`/`docs:`/`chore:`).
- Contexto de atributos no HTML final da homepage: `[data-deslize]` 1→2, `[data-auto]` continua 2, `[data-auto][data-intervalo]` 1→0; os 4 carrosséis estáticos (pod/vid/passou/prog) emitem `data-intervalo="4000"` por omissão — não mudam.

## File Structure

| Ficheiro | Papel |
|---|---|
| Modificar `tests/smoke.spec.ts:119-168` | 3 testes do describe `carrosséis da homepage` actualizados (Task 1) |
| Modificar `src/components/NoticiasSecao.astro:15` | Props do `<Carrossel>` → modo deslize (Task 1) |

---

### Task 1: Notícias em deslize contínuo (TDD vermelho→verde)

**Files:**
- Modify: `tests/smoke.spec.ts` (describe `carrosséis da homepage`, linhas 119–168)
- Modify: `src/components/NoticiasSecao.astro:15`

**Interfaces:**
- Consumes: modo `deslize` do `<Carrossel>` (`deslize`, `velocidade`, `setas`, `id`, `rotulo`) — já existente, usado em `DestaquesSecao.astro:35`.
- Produces: homepage com `[data-carrossel][data-deslize]` = 2 e sem `data-intervalo` nos carrosséis automáticos; atributos que os testes desta task afirmam.

- [ ] **Step 1: Actualizar os 3 testes smoke (vermelho)**

Em `tests/smoke.spec.ts`, substituir o teste das linhas 120–125 por:

```ts
  test('a homepage tem 2 carrosséis em deslize, sem intervalo', async ({ page }) => {
    await page.goto('/');
    await expect(page.locator('[data-carrossel][data-auto]')).toHaveCount(2);
    await expect(page.locator('[data-carrossel][data-deslize]')).toHaveCount(2);
    await expect(page.locator('[data-carrossel][data-auto][data-intervalo]')).toHaveCount(0);
  });
```

Substituir o teste `as notícias avançam sozinhas` (linhas 137–145) por:

```ts
  test('as notícias deslizam continuamente', async ({ page }) => {
    await page.goto('/');
    const faixa = page.locator('[aria-label="Notícias"] [data-faixa]');
    await expect(faixa).toHaveCount(1);
    const antes = await faixa.evaluate((el) => el.scrollLeft);
    await page.waitForTimeout(2000);
    const depois = await faixa.evaluate((el) => el.scrollLeft);
    expect(depois).toBeGreaterThan(antes);
  });
```

Substituir o seletor da linha 159 (`const raiz = page.locator('[data-carrossel][data-deslize]');`) por:

```ts
    const raiz = page.locator('#destaquesCar');
```

(O teste `os destaques avançam sozinhos` e `os destaques deslizam continuamente` não mudam.)

Notas:
- O primeiro teste falha agora porque a homepage tem 1 `[data-deslize]` e 1 `[data-auto][data-intervalo]` (as Notícias).
- O terceiro fix é obrigatório: `[data-carrossel][data-deslize]` passa a 2 e o `toHaveCount(1)` falharia após a integração; `#destaquesCar` é o `id` que a secção já passa ao componente.

- [ ] **Step 2: Build e correr smoke para confirmar que falha**

```powershell
npm run build; npm run smoke
```
Expected: **2 testes falham** — `a homepage tem 2 carrosséis em deslize, sem intervalo` (`Received: 1` para `[data-deslize]` e `Received: 1` para `[data-auto][data-intervalo]`) e `as notícias deslizam continuamente` (no modo auto o primeiro passo só ocorre aos 4000 ms; em 2 s o `scrollLeft` não muda). Os restantes 19 testes passam (o fix do `#destaquesCar` é neutro antes da troca). Nenhum outro `failed`.

- [ ] **Step 3: Integrar o modo deslize nas Notícias**

Em `src/components/NoticiasSecao.astro:15`, substituir:

```astro
      <Carrossel id="noticiasCar" auto setas intervalo={4000} rotulo="Notícias">
```

por:

```astro
      <Carrossel id="noticiasCar" deslize velocidade={30} setas rotulo="Notícias">
```

Mais nada muda no ficheiro (cartões, patrocinador, `id`, `rotulo` mantêm-se).

- [ ] **Step 4: Build e correr smoke para confirmar que passa**

```powershell
npm run build; npm run smoke
```
Expected: **21/21 verdes**, incluindo `a homepage tem 2 carrosséis em deslize, sem intervalo`, `as notícias deslizam continuamente` e `hover pausa e a seta seguinte dos destaques move a faixa`. Nenhum `failed`.

- [ ] **Step 5: Gates de qualidade**

```powershell
npm run check; npm run lint; npm run test
```
Expected: `check` 0 errors; `lint` exit 0; `test` 21/21 verdes (unit — intocados).

- [ ] **Step 6: Commit**

```powershell
git add src/components/NoticiasSecao.astro tests/smoke.spec.ts
git commit -m "feat: noticias em deslize continuo a 30px/s como os destaques"
```

Deploy: o push para `main` no repo `radio-06.git` dispara o deploy automático no Vercel (fora do âmbito deste plano — só fazer se pedido).
