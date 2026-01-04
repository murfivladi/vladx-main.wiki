# Установка VladX

## Системные требования

- Node.js версии 18.0 или выше
- npm, yarn или pnpm
- curl или wget (для install.sh)

## Установка через install.sh

### Быстрая установка (рекомендуется)

Установочный скрипт автоматически:
- Скачает VladX и VladPM (менеджер пакетов)
- Установит Node.js, если он отсутствует
- Настроит все необходимые зависимости

```bash
curl -fsSL https://vladislavb.ru/vladx/install.sh | bash
```

### Установка из локального файла

```bash
# Скачайте скрипт
curl -O https://vladislavb.ru/vladx/install.sh

# Запустите установку
chmod +x install.sh
./install.sh
```

### Установка из другого URL

```bash
VLADX_DOWNLOAD_URL=https://example.com/vladx.zip ./install.sh
```

### Что устанавливается

- **VladX** — интерпретатор языка
- **VladPM** — менеджер пакетов

Установка производится в директорию `~/.vladx/`

### Установка из ZIP архива

```bash
# Скачайте архив
wget https://vladislavb.ru/vladx/vladx-latest.zip

# Распакуйте
unzip vladx-latest.zip

# Запустите установку
cd vladx
./install.sh
```
## Проверка установки

Создайте файл `test.vx`:

```vlad
печать("VladX успешно установлен!")
```

Запустите:

```bash
vlad test.vx
```

Если видите сообщение, установка прошла успешно!

## Следующие шаги

- [Синтаксис](Syntax.md) — изучите основы языка
- [Примеры](Examples.md) — посмотрите примеры кода
- [Built-ins](Built-ins.md) — ознакомьтесь с встроенными функциями

## Устранение проблем

### Команда vlad не найдена

Если после глобальной установки команда `vlad` не работает:

1. Проверьте, что npm глобальная директория в PATH:
   ```bash
   npm config get prefix
   ```

2. Добавьте глобальную директорию npm в PATH:
   ```bash
   export PATH=$PATH:$(npm config get prefix)/bin
   ```

3. Для постоянной настройки добавьте эту строку в `~/.bashrc` или `~/.zshrc`

### Ошибка версии Node.js

VladX требует Node.js 18.0 или выше:

```bash
node --version
```

Если версия меньше 18.0, установите актуальную версию с [nodejs.org](https://nodejs.org/).
