# patches

Патчи для сабмодуля `syncthing` (`syncthing/src/github.com/syncthing/syncthing`).

- `fix-completion-95.patch` — Syncthing core: `FolderCompletion` остаётся `100%`,
  когда `needBytes == 0 && needItems == 0` и остались только `needDeletes > 0`
  (например, при `ignoreDelete` на принимающей стороне). Затрагивает
  `lib/model/model.go` и `lib/model/model_test.go`.

Патч автоматически применяется в `.github/workflows/build-fork.yml` до
компиляции Go-ядра и проверяется в `.github/workflows/sync-upstream.yml`.
Подробности — в `FORK_SETUP.md`.

Проверка вручную из корня репозитория:

```bash
git -C syncthing/src/github.com/syncthing/syncthing apply --check "$PWD/patches/fix-completion-95.patch"
```
