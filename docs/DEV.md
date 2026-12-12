# Разработка AtlasOS

## Что где
- Тестовая ВМ: VirtualBox `AtlasOS-Test`, вход по SSH через алиас `atlasvm` в `~/.ssh/config` (127.0.0.1:2222, пользователь `atlas`). Путь к `VBoxManage` — переменная `VBM`.
- Sudo в ВМ без пароля (`/etc/sudoers.d/90-atlas-test`) — только для тестовой ВМ.
- Снапшот `atlasos-stage1-signed`: чистая ВМ на подписанном `atlasos:latest`.

## Как собирается образ
- `.github/workflows/build.yml` (BlueBuild) собирает `recipe.yml` → `ghcr.io/mrpastio/atlasos` и `recipe-nvidia.yml` → `atlasos-nvidia` на каждый push, PR, раз в день и по кнопке. Сборка ~4–5 минут.
- Теги: `latest` и дата — с `main`; `br-<ветка>-44` — с ветки (`/` заменяется на `_`); `pr-<N>-44` — с PR.
- Все сборки подписаны cosign (секрет `SIGNING_SECRET`, публичный ключ `cosign.pub`), поэтому ВМ ставит их через `ostree-image-signed`.
- Образ собирается только в CI.

## Цикл работы
1. **Быстро, без сборки** — для файлов из `files/system`: правка → `scripts/vm.sh sync` → смотреть в ВМ.
   `/usr` в ВМ становится временно записываемым и сбрасывается при перезагрузке; `/etc` пишется насовсем (откат — `scripts/vm.sh reset`).
   Настройки KDE удобно сначала подобрать руками в ВМ, потом перенести в `files/system`.
2. **Настоящий образ** — для пакетов, модулей рецепта и всего, что сборка меняет в `/usr`:
   ветка → push → дождаться CI (`gh run watch`) → `scripts/vm.sh try <ветка>` → `scripts/vm.sh check`.
3. **После слияния в main**: `scripts/vm.sh main` (или `upgrade`, если ВМ уже на `latest`).
4. Если ВМ сломалась: `scripts/vm.sh reset && scripts/vm.sh start`.

## Хост
VirtualBox заметно быстрее с прямой аппаратной виртуализацией (AMD-V / VT-x), а не поверх Hyper-V.

## Грабли
- Живой снапшот ВМ (`snapshot take --live`) с 8 ГБ ОЗУ зависает: снапшоты делать только на выключенной ВМ.
- В госте нет Guest Additions — управление только по SSH (или `VBoxManage controlvm … keyboardputstring`).
