# Rodapé sem a tira de irmandades — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remover do rodapé do site RAdio_06 a tira de textos das irmandades (`RÁDIO X` … `AUDIO X`), apagando o markup, a constante e o CSS associado.

**Architecture:** Remoção pura em dois ficheiros do projeto `RAdio_06`: `Footer.astro` (constante + div) e `globals.css` (regras `.sisters`). Sem adições, sem novas interfaces.

**Tech Stack:** Astro 5, Tailwind 4 (estilos globais em CSS puro), ESLint, Vitest/Playwright existentes.

## Global Constraints

- Trabalhar **exclusivamente** na pasta `C:\Users\breno\Documents\Antigraviti_texte\RAdio_06` (repo `radio-06.git`), nunca em `RAdio_05`.
- Nada de alterações fora do escopo da spec `docs/superpowers/specs/2026-12-08-rodape-remover-irmandades-design.md`: `foot-main`, `.foot-links`, `.copy` e resto do site ficam intactos.
- Gates antes de commitar a implementação: `npm run check`, `npm run lint`, `npm run build` com código 0 (README do projeto).
- Mensagens de commit em português, estilo do repo (`feat:`/`fix:`/`docs:`/`chore:`).

---

### Task 1: Remover a tira de irmandades do rodapé

**Files:**
- Modify: `src/components/Footer.astro:24` (constante `irmandades`)
- Modify: `src/components/Footer.astro:66-68` (div `.sisters`)
- Modify: `src/styles/globals.css:484-498` (regras `.sisters` e `.sisters span`)

**Interfaces:**
- Consumes: nenhuma (ponto de partida são os ficheiros como estão no commit `886b516`).
- Produces: rodapé sem `.sisters`; nenhum outro módulo referencia `irmandades` (verificado por grep na Step 1).

- [ ] **Step 1: Confirmar que não há outras referências**

Run (na pasta `RAdio_06`):
```powershell
Get-ChildItem -Recurse -Include *.astro,*.css,*.ts,*.js -Path src | Select-String -Pattern 'irmandades|sisters'
```
Expected: apenas `src/components/Footer.astro` (2 ocorrências: linha 24 e 66) e `src/styles/globals.css` (linhas 484, 492). Se aparecerem mais ficheiros, parar e rever.

- [ ] **Step 2: Apagar a constante e a div no Footer.astro**

Em `src/components/Footer.astro`, apagar a linha 24:
```astro
const irmandades = ['RÁDIO X', 'MÚSICA X', 'CIDADE FM', 'SMOOTH X', 'BOOM X', 'AUDIO X'];
```

E apagar as linhas 66–68 (bloco completo):
```astro
  <div class="sisters">
    {irmandades.map((nome) => <span>{nome}</span>)}
  </div>
```

O ficheiro deve ficar com a estrutura `foot-main` → `foot-links` → `copy`, sem saltos duplos de linha residuais entre a div `foot-main` (fecha na linha ~64) e a div `foot-links`.

- [ ] **Step 3: Apagar o CSS em globals.css**

Em `src/styles/globals.css`, apagar as linhas 484–498 (os dois blocos):
```css
.sisters {
  display: flex;
  gap: 22px;
  justify-content: center;
  padding: 22px;
  border-top: 1px solid var(--color-borda);
  flex-wrap: wrap;
}
.sisters span {
  color: var(--color-suave);
  font-weight: 800;
  font-style: italic;
  font-size: 14px;
  letter-spacing: 1px;
}
```
Deve restar `.foot-main a:hover { … }` seguido diretamente de `.foot-links { … }`.

- [ ] **Step 4: Verificar que nada referencia o removido**

Run:
```powershell
Get-ChildItem -Recurse -Include *.astro,*.css,*.ts,*.js -Path src | Select-String -Pattern 'irmandades|sisters'
```
Expected: **sem resultados**.

- [ ] **Step 5: Gates de qualidade**

Run (na pasta `RAdio_06`):
```powershell
npm run check; npm run lint; npm run build
```
Expected: os três com exit code 0. Em caso de falha, corrigir antes de avançar.

- [ ] **Step 6: Verificar no HTML gerado**

Run:
```powershell
Select-String -Path dist\index.html -Pattern 'BOOM X|sisters'
```
Expected: sem resultados. (Opcional) `npm run preview` e confirmar visualmente que o rodapé mostra foot-main → foot-links → cópia.

- [ ] **Step 7: Commit**

```powershell
git add src/components/Footer.astro src/styles/globals.css
git commit -m "feat: remove tira de irmandades do rodape"
```

Deploy: o push para `main` no repo `radio-06.git` dispara o deploy automático no Vercel (fora do âmbito deste plano — só fazer se pedido).
