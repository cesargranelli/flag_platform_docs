# PUBWEB-02: Pipeline de build/deploy web no Hub

> **Type:** infra
> **Status:** resolved
> **Effort:** public-app-web
> **Repo(s):** flag_public_app, flag_platform_infra

## Contexto

O Hub (`platform-deploy-hub.yml`) já compila Flutter Web para os frontends administrativos e
publica no Cloudflare Pages, e já compila o `flag_public_app` para Android. Falta o destino
Firebase Hosting do app público.

## Desenho

1. O dispatch `deploy_public_app` já existente passa a acionar **dois jobs** no Hub:
   o de publicação Android (Google Play) e o novo `deploy-public-app-web`.
2. O job `deploy-public-app-web`:
   - checkout do `flag_public_app` no commit publicado;
   - `flutter build web --release` com `--dart-define` de ambiente e API;
   - deploy no Firebase Hosting do site `flagplay` com credencial de service account
     (`GOOGLE_APPLICATION_CREDENTIALS` + `firebase-tools@15.16.0`).

## Pendências operacionais

- A service account do secret `FIREBASE_CREDENTIALS` precisa do papel **Firebase Hosting Admin**
  no projeto `flag-platform` (o mesmo secret já usado para o espelho Firestore).
- Staging e produção publicam no mesmo site `flagplay` (canal live único). Um site
  `flagplay-staging` pode ser criado depois se for necessário separar os ambientes.

## Critérios de aceitação

- [ ] Evento `deploy_public_app_web` aceito no `repository_dispatch` do Hub.
- [ ] Job compila o web e publica no site `flagplay`.
- [ ] Credencial de CI configurada (service account com papel de Hosting) e falha explícita
      quando ausente (sem fallback).
- [ ] `promote-main` considera o novo job.
