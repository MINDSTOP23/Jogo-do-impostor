# Impostor — Jogo das Palavras

Aplicação web estática em português de Portugal, preparada para GitHub Pages.

## Publicar no GitHub Pages

1. Cria um repositório público no GitHub, por exemplo `impostor`.
2. Extrai este ZIP e envia todos os ficheiros e pastas para a raiz do repositório.
3. Confirma que o ficheiro `index.html`, `package.json`, `vite.config.js`, `src/` e `.github/` estão na raiz.
4. Abre **Settings → Pages** no repositório.
5. Em **Build and deployment**, escolhe **GitHub Actions** como Source.
6. Vai ao separador **Actions** e espera que o workflow **Deploy to GitHub Pages** termine com sucesso.
7. O endereço será `https://TEU-UTILIZADOR.github.io/NOME-DO-REPOSITORIO/`.

## Desenvolvimento local

Requer Node.js 20 ou superior.

```bash
npm install
npm run dev
```

## Nota importante

Esta versão é um jogo local num único dispositivo. Não tem salas online nem sincronização em tempo real entre telemóveis. O código de cada partida é executado no navegador. Para jogar cada pessoa no seu próprio dispositivo será necessário acrescentar backend (por exemplo Supabase) e autenticação/gestão de salas.
