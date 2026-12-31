# vinisoaresti.github.io

Main repo for my content.📑

## Deploy (GitHub Actions — self-hosted)

O site é publicado pelo workflow [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml), executado em um runner **self-hosted Windows**.

- **Gatilhos:** `push` na branch `master` ou manual (`workflow_dispatch`, em *Actions → Deploy GitHub Pages (self-hosted) → Run workflow*).
- **build:** copia `index.html`, `privacidade.html`, `css/`, `js/` e `assets/` para `_site`, adiciona `.nojekyll` (sem Jekyll), gera `artifact.tar` com o `tar.exe` nativo do Windows e faz upload como artifact `github-pages`.
- **deploy:** publica o artifact com `actions/deploy-pages` no ambiente `github-pages`.

### Pré-requisitos

1. Runner self-hosted registrado no repositório com os labels `self-hosted` e `Windows`, rodando (ex.: como serviço).
2. *Settings → Pages → Source* = **GitHub Actions**.
3. *Settings → Environments → github-pages*: a branch `master` deve ter permissão de deploy.

> ⚠️ Repositório público + runner self-hosted: o workflow **não** roda em `pull_request` para evitar que código de forks seja executado na máquina do runner. Mantenha *Settings → Actions → General → Fork pull request workflows* exigindo aprovação.

Novos arquivos/pastas que precisem ser publicados devem ser adicionados à lista `$itens` no workflow.

## Additional notes:

During the preparation of this work, the author used ChatGPT and GitHub Copilot, versions 5 and 1.380.1802 (specifically Visual Studio Code) respectively, to accelerate the development process with code suggestions or documentation writing.

After using these templates, the author reviewed and edited the content, and assumes full responsibility for the repository's content.

Full credit to the creators and copyright holders of related software.
