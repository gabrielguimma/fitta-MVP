# fittahub · MVP

Site de teste da **fittahub**, o hub dos studios de bronzeamento de Salvador.
Tudo roda num único arquivo (`index.html`), sem servidor: os dados ficam no navegador (localStorage).

## O que dá para testar

- **Cliente (sem login):** buscar por bairro e tipo de bronze, ver "Livres hoje/amanhã", abrir a página do studio, agendar em 3 passos (horário → ficha de saúde → dados) e receber o código do agendamento.
- **Avaliar:** na aba *Avaliar*, digite o código (ex.: `FH-DEMO1`) e dê de 1 a 5 estrelas com comentário.
- **Área do studio:** login de demonstração
  - e-mail: `contato@studiosoldebarra.com.br`
  - senha: `fitta2026`
  - Abas: Agenda (ficha + PDF), Horários, Visitas, Avaliações e Minha página.

> Os studios, notas e preços são **exemplos**. Os agendamentos de teste ficam só no navegador de quem testou.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `fittahub-mvp`).
2. Envie os arquivos desta pasta (`index.html`, `README.md` e `.nojekyll`) para a branch `main`.
3. No repositório: **Settings → Pages → Build and deployment**
   - *Source:* **Deploy from a branch**
   - *Branch:* `main` / pasta `/ (root)` → **Save**
4. Em 1 a 2 minutos o site fica em `https://SEU-USUARIO.github.io/fittahub-mvp/`.

Pelo terminal:

```bash
git init
git add .
git commit -m "fittahub MVP"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/fittahub-mvp.git
git push -u origin main
```

## Zerar os dados de teste

Abra o console do navegador e rode `localStorage.removeItem('fitta-v4')`, depois recarregue a página.

---
Powered by Cotaí
