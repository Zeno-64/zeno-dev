# Página "Sobre" — arquivada

Tirada do ar a pedido. Fica aqui, **fora de `src/`**, então não entra no build,
não vira rota, não aparece no menu, no sitemap nem nas prévias de link.

## Para recolocar no ar

1. `git mv arquivo/sobre/Sobre.tsx src/pages/Sobre.tsx`
   `git mv arquivo/sobre/sobre.ts src/data/sobre.ts`
2. `src/App.tsx`: adicionar
   `{ path: 'sobre', lazy: pagina(() => import('./pages/Sobre')) },`
3. `src/data/site.ts`:
   - em `navegacao`, depois de Serviços: `{ rota: '/sobre', rotulo: 'Sobre' },`
   - em `metaPaginas`:
     ```ts
     '/sobre': {
       titulo: 'Sobre · Zeno',
       descricao: 'Quem está por trás do Zeno: trajetória, certificações e o que move os projetos.',
     },
     ```
4. `src/components/TerminalInterativo.tsx`: `sobre: '/sobre',` em `PAGINAS`.
5. `scripts/og.ts`: `'/sobre': 'Sobre',` em `NOMES_PAGINA`, e rodar `npm run og`.
6. Opcional: o contador "certificações AWS" da home (`certificacoes.length`,
   de `sobre.ts`) e o link "trajetória" da frente "Backend que aguenta produção".

`perfil.nome` (em `site.ts`) só era usado por esta página.
