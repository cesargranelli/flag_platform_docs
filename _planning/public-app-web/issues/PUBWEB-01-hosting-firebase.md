# PUBWEB-01: Configurar Firebase Hosting no flag_public_app

> **Type:** infra
> **Status:** resolved
> **Effort:** public-app-web
> **Repo(s):** flag_public_app

## Contexto

O `flag_public_app` já compila para web (`flutter build web --release` validado) e já possui
`web/` (index.html, manifest.json, ícones) e `firebase_options.dart` com configuração web do
projeto `flag-platform`. Falta a configuração de Hosting.

## Decisões

- Site Firebase: **`flagplay`** (novo) → `https://flagplay.web.app`, no projeto `flag-platform`.
- Deploy publicado a partir do Hub (ver PUBWEB-02).

## Critérios de aceitação

- [ ] `firebase.json` com seção `hosting` (site `flagplay`, público `build/web`, rewrite SPA).
- [ ] `.firebaserc` apontando o projeto `flag-platform`.
- [ ] Cabeçalhos de cache: assets imutáveis com cache longo; `index.html`,
      `flutter_bootstrap.js` e `main.dart.js` sem cache.
- [ ] `firebase deploy --only hosting` funciona localmente (após aprovação).
