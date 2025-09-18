# Порт для StaticJinjaPlus

Этот репозиторий содержит "порт" для [StaticJinjaPlus](https://github.com/MrDave/StaticJinjaPlus), позволяющий собирать и публиковать Docker-образы с разными версиями приложения и на разных базовых образах.

## Использование

Чтобы собрать образ, используйте одну из следующих команд.

### Версия 0.1.1 (на базе Ubuntu)
```
bash
docker build -t static-jinja-plus:0.1.1 --file Dockerfile.ubuntu-0.1.1 .
```

### Версия 0.1.0 (на базе Ubuntu)
```
bash
docker build -t static-jinja-plus:0.1.0 --file Dockerfile.ubuntu-0.1.0 .
```

### Версия 0.1.1 (на базе Python slim)
```
bash
docker build -t static-jinja-plus:0.1.1-slim --file Dockerfile.slim-0.1.1 .
```

### Версия 0.1.0 (на базе Python slim)
```
bash
docker build -t static-jinja-plus:0.1.0-slim --file Dockerfile.slim-0.1.0 .
```

