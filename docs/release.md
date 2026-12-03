# Релизная сборка и публикация

## Ключи подписи

Для публикации AAB в RuStore нужны два ключа в одном хранилище PKCS12:

- `sign` — ключ подписи приложения. Им RuStore подписывает APK, которые собирает из AAB; в RuStore он передаётся один раз, зашифрованным утилитой PEPK. Им же подписывается запасной APK, если публиковать без AAB.
- `upload` — ключ загрузки, им подписывается AAB. По его сертификату RuStore проверяет, что сборку прислал разработчик.

Хранилище создаётся один раз и живёт вне репозитория (`*.keystore`, `*.jks` и `app/android/key.properties` в `.gitignore`). Без него не выпустить обновление, поэтому хранилище и пароль нужно держать в резервной копии.

```bash
keytool -genkeypair -storetype PKCS12 -keystore ~/norma-ryadom-keys/norma-ryadom.keystore -alias sign -keyalg RSA -keysize 2048 -validity 10950
keytool -genkeypair -storetype PKCS12 -keystore ~/norma-ryadom-keys/norma-ryadom.keystore -alias upload -keyalg RSA -keysize 2048 -validity 10950
keytool -exportcert -rfc -keystore ~/norma-ryadom-keys/norma-ryadom.keystore -alias upload -file ~/norma-ryadom-keys/upload-certificate.pem
```

Для локальной сборки рядом с `app/android/build.gradle.kts` кладётся `app/android/key.properties` (в PKCS12 пароль ключа совпадает с паролем хранилища):

```
storeFile=/Users/.../norma-ryadom-keys/norma-ryadom.keystore
storePassword=...
keyAlias=upload
keyPassword=...
```

Без этого файла релизная сборка подписывается отладочным ключом — так работают CI и демо-APK.

## Сборка

```bash
cd app && flutter build appbundle --release --flavor store --dart-define=DEMO_SERVER=true --dart-define=TILE_URL_TEMPLATE= --dart-define=SUPPORT_EMAIL=zen5133553@gmail.com
```

Сборка для RuStore работает на встроенном демо-каталоге и офлайн-карте (публичного сервера у курсового проекта нет), поэтому ничего не отправляет в сеть. `SUPPORT_EMAIL` включает строку «Написать разработчикам» в «О приложении». Версия — `version` в `app/pubspec.yaml` (`1.0.0+10`: имя версии и номер сборки, номер растёт с каждой загрузкой).

Если в Android SDK нет `cmdline-tools`, Flutter после сборки пишет «Release app bundle failed to strip debug symbols»: ему нечем проверить бандл (`apkanalyzer`). Сам AAB при этом собран в `build/app/outputs/bundle/storeRelease/`; что отладочные символы убраны, проверяется `llvm-readelf -S` из NDK по `.so` внутри бандла (секций `.debug_*` и `.symtab` быть не должно).

Запасной APK собирается той же командой с `apk` вместо `appbundle` и `keyAlias=sign` в `key.properties`.

## Публикация в RuStore

1. RuStore Консоль → «Приложения» → «Добавить приложение» → «Загрузить версию».
2. Напротив «Подпись не загружена» → «Загрузить». Скачать `pepk.jar`, скопировать команду запуска PEPK (в ней уже есть ключ шифрования аккаунта), подставить хранилище `~/norma-ryadom-keys/norma-ryadom.keystore`, ключ `sign` и папку для архива, выполнить и ввести пароль.
3. Загрузить получившийся ZIP и `~/norma-ryadom-keys/upload-certificate.pem`, «Отправить подпись».
4. Загрузить AAB, заполнить карточку, отправить на модерацию.

Без PEPK можно загрузить запасной APK: он уже подписан ключом `sign`, и если позже перейти на AAB, ключ подписи останется тем же.

## Иконка и заставка

Исходники — `app/assets/brand/` (генерирует `tool/brand/make_icons.py`, нужен Pillow). Платформенные файлы обновляются командами:

```bash
cd app && dart run flutter_launcher_icons && dart run flutter_native_splash:create
```

После `flutter_launcher_icons` надо откатить его правку `ios/Runner.xcodeproj/project.pbxproj` (он ошибочно меняет `ASSETCATALOG_COMPILER_GENERATE_SWIFT_ASSET_SYMBOL_EXTENSIONS`).

## Политика конфиденциальности

Текст — `docs/privacy.md`, ссылка для карточки RuStore: https://github.com/ilzen6/norma-ryadom/blob/main/docs/privacy.md. Дата и почта заполнены 3 декабря 2026 года. Если сервер когда-нибудь будет опубликован, на его странице `/privacy` дату и почту задают настройки `privacy.published-on` и `privacy.contact-email`.
