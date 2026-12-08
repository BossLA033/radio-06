# Spec: rodapé sem a tira de irmandades

Data: 2026-12-08 · Projeto: RAdio_06 (radio-06.vercel.app)

## Objetivo

Remover do rodapé a tira de textos das irmandades — `RÁDIO X`, `MÚSICA X`, `CIDADE FM`, `SMOOTH X`, `BOOM X`, `AUDIO X` — mantendo o resto do rodapé intacto.

## Escopo

Em `RAdio_06`:

1. **`src/components/Footer.astro`**
   - Apagar a constante `irmandades` (linha 24).
   - Apagar a div `.sisters` que a consome (linhas 66–68).
2. **`src/styles/globals.css`**
   - Apagar as regras `.sisters` e `.sisters span` (linhas 484–498).

## Fora de escopo

- Colunas `foot-main` (marca, Navegação, Segue-nos), `.foot-links` e `.copy` não mudam.
- Nenhuma alteração de conteúdo, layout das secções ou do player.

## Critérios de aceitação

- O HTML publicado do rodapé já não contém `BOOM X` nem os restantes nomes.
- `npm run check`, `npm run lint` e `npm run build` saem com código 0.
- Página `/` e qualquer página com rodapé renderizam sem erros.

## Deploy

Após verificação local, commit em `main` no repo `radio-06.git`; o Vercel faz o deploy automático.
