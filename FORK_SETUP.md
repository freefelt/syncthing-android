# Настройка форка `freefelt/syncthing-android`

Этот файл описывает изменения форка, нужные секреты GitHub и настройки Obtainium.

## Что изменено

| Файл | Назначение |
| --- | --- |
| `patches/fix-completion-95.patch` | Патч Go-ядра Syncthing: `Completion` больше не занижается до `95`, когда остались только `needDeletes > 0` (например, из-за `ignoreDelete`). |
| `.github/workflows/build-fork.yml` | Сборка подписанного Release APK и публикация в GitHub Releases. |
| `.github/workflows/sync-upstream.yml` | Ежедневный merge `researchxxl/syncthing-android` в `main` форка, синхронизация тегов и запуск сборки. |

Патч применяется к сабмодулю в каталоге
`syncthing/src/github.com/syncthing/syncthing/` (именно там сабмодуль лежит в
этом репозитории; он не в корне `syncthing/`). Изменение минимальное: условие

```go
if comp.NeedBytes == 0 && comp.NeedDeletes > 0 {
    comp.CompletionPct = 95
}
```

становится

```go
if comp.NeedBytes == 0 && comp.NeedItems > 0 && comp.NeedDeletes > 0 {
    comp.CompletionPct = 95
}
```

То есть если `needBytes == 0` и `needItems == 0`, а остались только
`needDeletes > 0`, процент завершения остаётся `100`. Если же есть ещё
несинхронизированные файлы или каталоги (`needItems > 0`, например файлы
нулевого размера), поведение `95` сохраняется. Ожидание unit-теста
`TestCompletionEmptyGlobal` обновлено с `95` на `100`.

Проверить патч вручную:

```bash
git -C syncthing/src/github.com/syncthing/syncthing apply --check "$PWD/patches/fix-completion-95.patch"
```

## Идентификатор и название приложения

Форк — отдельное приложение:

- `applicationId` = `com.github.freefelt.syncthing` (`app/build.gradle.kts`);
- отображаемое имя = `Syncthing` (ресурс `app_name`, во всех локалях);
- debug-сборка получает package id `com.github.freefelt.syncthing.debug`.

Пакет больше не совпадает с апстримовым, поэтому форк можно устанавливать рядом
с апстримом. Настройки Syncthing при этом не переносятся: у нового пакета свой
приватный каталог (используйте экспорт/импорт конфигурации или настройте
заново). Пути `Android/media/<package>` для Syncthing Camera тоже изменятся
вместе с package id.

## 1. GitHub Secrets для подписи

Откройте **Settings → Secrets and variables → Actions → New repository secret**
и создайте ровно четыре секрета:

| Secret | Значение |
| --- | --- |
| `KEYSTORE_BASE64` | Ваш release-keystore (`.jks`), закодированный в base64 **в одну строку**. |
| `KEYSTORE_PASSWORD` | Пароль хранилища keystore (`-storepass`). |
| `KEY_ALIAS` | Alias ключа внутри keystore (в примере ниже `Syncthing`). |
| `KEY_PASSWORD` | Пароль ключа (`-keypass`). Может совпадать с `KEYSTORE_PASSWORD`. |

Это имена, которые использует `build-fork.yml` (апстримовые
`SIGNING_KEYSTORE_JKS_BASE64` / `SIGNING_PASSWORD` и alias `Syncthing-Fork` из
`common-sign.yaml` **не** используются — сборка форка самодостаточна).

### Генерация keystore и base64 одной серией команд (macOS)

```bash
# 1) Сгенерировать keystore. Документ и пароли храните в надёжном месте:
#    без этого keystore новые версии приложения не установятся поверх старых.
keytool -genkeypair -v -storetype JKS \
  -keystore syncthing-fork-release.jks \
  -alias Syncthing \
  -keyalg RSA -keysize 4096 -validity 10000 \
  -storepass 'CHANGE_ME_PASSWORD' \
  -keypass 'CHANGE_ME_PASSWORD' \
  -dname 'CN=freefelt syncthing'

# 2) Получить base64 в одну строку и сразу положить в буфер обмена macOS
base64 -i syncthing-fork-release.jks | tr -d '\n' | pbcopy

# 3) (необязательно) если установлен GitHub CLI и выполнен gh auth login:
base64 -i syncthing-fork-release.jks | tr -d '\n' | gh secret set KEYSTORE_BASE64
gh secret set KEYSTORE_PASSWORD --body 'CHANGE_ME_PASSWORD'
gh secret set KEY_ALIAS --body 'Syncthing'
gh secret set KEY_PASSWORD --body 'CHANGE_ME_PASSWORD'
```

Для Linux замените `base64 -i` на `base64 -w0`. После генерации:
`KEYSTORE_BASE64` — содержимое буфера обмена, `KEYSTORE_PASSWORD` и
`KEY_PASSWORD` — пароли из команды, `KEY_ALIAS` — `Syncthing`.

> **Не коммитьте `.jks` в репозиторий.** Держите резервную копию keystore и
> паролей: если потерять ключ подписи, уже установленное приложение нельзя
> будет обновить — придётся удалять его и устанавливать заново.

Также проверьте **Settings → Actions → General → Workflow permissions**:
должно быть разрешено **Read and write permissions**, иначе workflow не сможет
пушить `main`/теги и создавать Releases.

## 2. Как работают workflow

### `Build Fork Release` (`.github/workflows/build-fork.yml`)

| Событие | Что делает |
| --- | --- |
| `push` тега `v*` | Собирает, подписывает и создаёт/обновляет GitHub Release с тем же тегом. |
| `workflow_dispatch` | Собирает выбранный ref. Если указать input `tag` — дополнительно публикует Release для этого тега. |

Обычный `push` в `main` сборку не запускает. Унаследованный `Build App`
(debug) тоже переведён в ручной режим (`workflow_dispatch`). Проверочная сборка
`main` запускается только из `Sync Upstream` после того, как он действительно
обновил `main` из апстрима.

Внутри build job'а: checkout с `submodules: recursive` → применение
`patches/fix-completion-95.patch` к сабмодулю → установка Python/Java/Go/NDK →
`./gradlew --no-daemon buildNative lintRelease assembleRelease` → подпись
`apksigner` → artifact `fork-release-apks`. Патч применяется строго перед
компиляцией Go-ядра; шаг падает с понятной ошибкой, если патч перестал
применяться. Release job создаёт/обновляет Release (идемпотентно) с APK и
`SHA256SUMS.txt`; теги с `-rc`/`-beta`/`-alpha` помечаются как prerelease.

Старые теги, пришедшие из апстрима до этой настройки (и любые теги, указывающие
на коммиты апстрима), не содержат изменений форка. Поэтому при сборке такого
тега workflow сначала делает checkout дерева тега (чтобы version name и version
code точно соответствовали тегу), а затем:

- подкладывает `patches/fix-completion-95.patch` из `main` форка;
- получает `upstream/main` (researchxxl) и `origin/main` (форк), строит
  `git diff upstream/main...origin/main -- app` — все форковые изменения
  каталога `app/` относительно апстрима — и применяет их к дереву тега через
  `git apply --3way`. Так переносятся все форковые правки приложения
  (переименование, строки уведомлений, настройка offline warning и т.д.), а не
  только жёстко перечисленные в скрипте.

Если `git apply --3way` не может применить патч к тегу, сборка падает.
Остальные файлы тега не подменяются версиями из `main`, поэтому version name и
version code остаются от тега. Для сборки из `main` (`workflow_dispatch` без
`tag`) и для тегов, созданных непосредственно в форке, всё это уже на месте и
шаг ничего не делает.

Кэш нативных библиотек учитывает SHA-256 патча, поэтому непропатченные
библиотеки (например, из debug-сборки апстрима) не могут быть переиспользованы
вместо пропатченных.

### `Sync Upstream` (`.github/workflows/sync-upstream.yml`)

Запуски: ежедневно в `04:00 UTC` и вручную (`workflow_dispatch`).

1. Забирает `researchxxl/syncthing-android:main` и все теги.
2. Делает merge в `main` форка. Файлы `patches/`, `.github/workflows/build-fork.yml`
   и `.github/workflows/sync-upstream.yml` защищены: если апстрим их изменил,
   восстанавливаются версии форка. Остальные файлы (включая workflow апстрима)
   обновляются как обычно.
3. Проверяет, что `fix-completion-95.patch` всё ещё чисто применяется к новому
   сабмодулю. Если нет — **ничего не пушится**, а запуск падает; ссылка на него
   пишется в Summary (Issues в форке могут быть отключены).
4. Пушит `main`, затем пушит недостающие теги апстрима в форк. Новый тег
   указывается не на апстрим-коммит, а на `main` форка (в нём уже есть и этот
   коммит апстрима, и все правки форка). Иначе GitHub отклоняет push с
   `GITHUB_TOKEN`: дерево тега отличается от `main` файлами `.github/workflows`,
   а токену Actions нельзя создавать/менять workflow-файлы.
5. Запускает сборки: для тега `main` (если `main` изменился, без Release), а также
   для последнего стабильного тега апстрима, если для него ещё нет GitHub
   Release. Теги с `-rc`, `-beta`, `-alpha` автоматически пропускаются; такой
   релиз можно собрать только вручную через `workflow_dispatch`.

Почему не полагаемся на «push → workflow» от sync: push, сделанный с
`GITHUB_TOKEN` внутри Actions, не запускает другие workflow (ограничение
GitHub). Поэтому `sync-upstream.yml` после пуша явно вызывает
`gh workflow run build-fork.yml --ref main` (в том числе с `-f tag=<тег>`).
Для этого в workflow выданы `permissions: actions: write`, `contents: write`.

> После первого запуска sync в форк переедут все 58 исторических тегов
> апстрима; автоматическая сборка запустится только для последнего
> стабильного тега — на момент настройки это `v2.2.0.2`.

### Первый запуск после добавления секретов

1. Добавьте четыре секрета из раздела 1.
2. **Actions → Build Fork Release → Run workflow**:
   - ветка `main`,
   - `tag` = `v2.2.0.2` (последний стабильный тег апстрима на момент настройки) —
     тогда будет опубликован обычный Release.
   - либо оставьте `tag` пустым, чтобы только собрать artifact.
3. Либо просто дождитесь ежедневного `Sync Upstream`: он сам запустит сборку,
   если для тега ещё нет Release. (Если теги уже были запушены, а секреты
   добавлены позже, следующий запуск sync повторит dispatch.)

Запуск workflow до добавления секретов завершит job `Prepare` ошибкой
`Missing GitHub Actions secret: …` — это ожидаемо, после добавления секретов
перезапустите workflow.

## 3. Настройки Obtainium

- **App source URL:** `https://github.com/freefelt/syncthing-android`
  (источник — GitHub Releases).
- **Package ID приложения:** `com.github.freefelt.syncthing`.
- **Include prereleases:** оставьте выключенным — автоматические релизы
  форка собираются только со стабильных тегов, например `v2.2.0.2`.
  RC-релизы, собранные вручную, помечаются как prerelease.
- **APK filter regex:** можно оставить пустым (подойдёт universal APK
  `com.github.freefelt.syncthing_release_v<версия>.apk`) или указать
  `arm64-v8a` для телефонов на arm64 — тогда будет скачиваться меньший
  `..._arm64-v8a.apk`. Имена ассетов совпадают с апстримовыми.
- **Verify latest tag / проверка хэша:** можно включить `verifyLatestTag`; файл
  `SHA256SUMS.txt` прикладывается к каждому Release.

> **Про установку.** Пакет `com.github.freefelt.syncthing` отличается от пакета
> апстрима, а подпись — свой keystore. Форк ставится отдельным приложением и
> не конфликтует с установленным апстримом. Но данные приложения не
> переносятся: у нового пакета свой приватный каталог. При первом запуске
> импортируйте конфигурацию через экспорт/импорт настроек или настройте
> Syncthing заново; сами синхронизируемые папки на диске остаются на месте.
> Дальше обновления через Obtainium подхватываются, пока используется тот же
> keystore.

## 4. Если апстрим изменил код `Completion`

`sync-upstream.yml` упадёт до пуша, причина будет в Summary запуска. Обновите патч:

```bash
cd syncthing/src/github.com/syncthing/syncthing
# ... поправьте lib/model/model.go и lib/model/model_test.go под новый код ...
git diff > ../../../../../patches/fix-completion-95.patch   # путь от каталога сабмодуля
git checkout -- .
cd ../../../../..
git -C syncthing/src/github.com/syncthing/syncthing apply --check "$PWD/patches/fix-completion-95.patch"
```

Затем закоммитьте новый патч и пушните `main` (или дождитесь sync: он
подхватит изменение и снова проверит патч).
