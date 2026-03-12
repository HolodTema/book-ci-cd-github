## Workflow yml-скрипт

Workflow - скрипт YML, который запускается автоматически. Лежит в папке .github/workflows/myscript.yml

Event - событие, запускающее workflow. Обычно это PR или push и тд.

### Пример простого workflow скрипта

```yaml
# .github/workflows/example.yml
# любое имя, которое хотим
name: CI Pipeline

# Events при которых workflow запустится
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

# Наша Job с id = build
# У каждой jobs есть id - имя job
jobs:
  build: # ID джобы
    # Job запускается на github-runner с Ubuntu под капотом
    runs-on: ubuntu-latest

    # Job состоит из шагов
    # у каждого step есть name
    # uses - запуск действия из Github Marketplace
    # run - запустить команду в терминале
    steps:
    - name: Checkout code # Скачиваем код репозитория
      uses: actions/checkout@v4

    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm ci

    - name: Run tests
      run: npm test
```

