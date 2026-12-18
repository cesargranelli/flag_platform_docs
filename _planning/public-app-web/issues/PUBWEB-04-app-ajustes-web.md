# PUBWEB-04: Ajustes web do app e validação

> **Type:** frontend
> **Status:** resolved
> **Effort:** public-app-web
> **Repo(s):** flag_public_app

## Contexto

O build web funciona, mas a identidade do `web/manifest.json` ainda usa as cores padrão do
Flutter (`#0175C2`) em vez da marca (`brandNavy #083879`). Plugins sem suporte web já são
guardados (`InAppUpdateService` checa `kIsWeb`).

## Critérios de aceitação

- [ ] Manifest com nome, cores e descrição da marca Flag Play.
- [ ] `flutter analyze` sem erros/avisos.
- [ ] Build web de release gerado e smoke test no navegador (login/sessão via
      `flutter_secure_storage_web`, navegação, chamadas à API).
- [ ] `docs/` do `flag_public_app` atualizado com o comando de build/deploy web.
