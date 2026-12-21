[![LINT-TEST-BUILD-CHECK](https://github.com/murzakaevaa/devops11/actions/workflows/cicd.yml/badge.svg)](https://github.com/murzakaevaa/devops11/actions/workflows/cicd.yml)

# Lab 11. CI/CD — непрерывная интеграция, развёртывание и доставка (П11)

## Что было сделано
1. Настроен репозиторий `murzakaevaa/devops11` со стратегией ветвления `dev` → `main` → `release`, проверены SSH-ключи, добавлены приложение `server/application.py`, юнит-тесты `server/test_application.py`, зависимости `requirements.txt` и `server/dockerfile`, а также активировано правило защиты ветки `main` (`main-protect`).
2. Настроены рабочие процессы GitHub Actions: ознакомительный `devops_course_pipeline.yml` (`Github Actions DevOps course`) и конвейер проверок `cicd.yml` (`LINT-TEST-BUILD-CHECK` с этапами `lint`, `unit-tests`, `build-test`), устранены предупреждения `pylint` по docstring и добавлен бейдж статуса в `README.md`.
3. Создан репозиторий `nasty8576/devops-psu` на Docker Hub, сгенерирован Access Token, добавлены секреты `DOCKER_USERNAME` и `DOCKER_TOKEN`, подготовлены манифесты `server-k8s-manifests/devops-psu.yml` и релизный пайплайн `.github/workflows/release.yml` (`Publish Docker image`) с подстановкой `release-date` и принудительным обновлением ветки `release`.
4. Установлен и настроен Argo CD (`argocd-server`), подключён репозиторий по SSH и создано приложение `devops-psu` с отслеживанием ветки `release` и пути `server-k8s-manifests`.
5. Выполнено обновление приложения до версии 2 (`Hello! I'm version 2`), устранена причина отсутствия `index.html` в сборках (указан `file: ./server/dockerfile` в `release.yml` и удалён дублирующий `server/Dockerfile`), проведены Pull Request и подтверждён запуск пода `devops-psu-6b6b6b5485-vww7g`, отдача по порту `12345` и статусы `Healthy` / `Synced` в Argo CD.

## Структура проекта и назначение файлов
- `.github/workflows/` — сценарии CI/CD в GitHub Actions:
  - `cicd.yml` 
  - `devops_course_pipeline.yml` 
  - `release.yml` 
- `server/` — исходный код приложения, тесты и сборка контейнера:
  - `application.py` 
  - `dockerfile`
  - `index.html`
  - `test_application.py`
- `server-k8s-manifests/` — манифесты Kubernetes для развёртывания через Argo CD:
  - `devops-psu.yml` 
- `README.md` 
- `requirements.txt` — зависимости для линтинга и тестирования (`pylint`, `pytest`)

## Скриншоты
| Файл | Что изображено |
| :--- | :--- |
| `01-ssh-keys-check.png` | Проверка `~/.ssh` и наличие ключа `Ubuntu VM` в настройках GitHub |
| `02-git-clone-devops11.png` | Клонирование репозитория `murzakaevaa/devops11.git` по SSH |
| `03-server-files-stage.png` | Создание файлов приложения, тестов и `dockerfile` в `server/` и добавление в индекс |
| `04-initial-main-push.png` | Коммит и отправка базовых файлов в ветку `main` |
| `05-create-dev-branch.png` | Создание ветки `dev` и отправка её в `origin` |
| `06-main-ruleset-active.png` | Активное правило защиты ветки `main` (`main-protect`) в GitHub Rulesets |
| `07-course-pipeline-push.png` | Создание и пуш `.github/workflows/devops_course_pipeline.yml` в ветку `dev` |
| `08-actions-course-run.png` | Успешный первый прогон `Github Actions DevOps course` в GitHub Actions |
| `09-cicd-yml-commit.png` | Создание и коммит `.github/workflows/cicd.yml` в ветке `dev` |
| `10-cicd-yml-push.png` | Отправка коммита с `cicd.yml` в `origin/dev` |
| `11-actions-lint-failed.png` | Вкладка Actions: `LINT-TEST-BUILD-CHECK #1` упал на коммите `a2e216d` |
| `12-pylint-docstring-errors.png` | Лог `pylint` с ошибками `C0114`/`C0115`/`C0116` (оценка `6.92/10`) |
| `13-cicd-all-checks-passed.png` | Успешный прогон `LINT-TEST-BUILD-CHECK #4` (`lint`, `unit-tests`, `build-test`) |
| `14-readme-badge-file.png` | Содержимое `README.md` с Markdown-бейджем статуса workflow |
| `15-readme-badge-github.png` | Отображение зелёного бейджа `LINT-TEST-BUILD-CHECK passing` в ветке `dev` |
| `16-dockerhub-repo-created.png` | Созданный репозиторий `Nasty8576/DevOps-PSU` на Docker Hub |
| `17-minikube-pods-check.png` | Проверка Minikube (с `ingress`) и списка текущих подов |
| `18-apply-devops-psu-manifests.png` | Создание namespace `devops-psu` и применение `devops-psu.yml` |
| `19-minikube-tunnel-start.png` | Запуск `minikube tunnel --bind-address 10.0.2.15` |
| `20-minikube-image-build.png` | Сборка образа `nasty8576/devops-psu:latest` через `minikube image build` |
| `21-minikube-build-steps.png` | Ход сборки образа в Minikube (`RUN mkdir`, `useradd`, `WORKDIR`, `ADD application.py`) |
| `22-apply-v1-pod-running.png` | Завершение сборки `devops-psu:latest`, применение `devops-psu.yml` и запуск пода |
| `23-curl-directory-listing.png` | Проверка по `curl` — возвращается листинг каталога без `index.html` |
| `24-browser-directory-listing.png` | Листинг каталога `/` с `application.py` в браузере |
| `25-dockerhub-create-token.png` | Форма создания Personal Access Token на Docker Hub |
| `26-dockerhub-token-created.png` | Сгенерированный Access Token для Docker Hub |
| `27-github-secret-token.png` | Добавление секрета `DOCKER_TOKEN` в GitHub Actions Secrets |
| `28-github-secret-username.png` | Добавление секрета `DOCKER_USERNAME` (`nasty8576`) в GitHub Actions Secrets |
| `29-release-pipeline-success.png` | Успешный запуск `Publish Docker image` (`#5`, коммит `c15ceb5`) |
| `30-dockerhub-latest-tag.png` | Тег `latest` (`44.95 MB`) в репозитории `nasty8576/devops-psu` на Docker Hub |
| `31-argocd-install-start.png` | Создание namespace `argocd` и запуск установки манифестов Argo CD |
| `32-argocd-install-crd-warning.png` | Завершение создания ресурсов Argo CD (предупреждение по размеру аннотации `applicationsets.argoproj.io`) |
| `33-argocd-deployments-ready.png` | Проверка деплойментов Argo CD — все компоненты `1/1` READY |
| `34-argocd-password-patch.png` | Получение пароля `admin`, патч `argocd-server` (`LoadBalancer`, `10.0.2.15`) и проверка туннеля |
| `35-argocd-ui-empty.png` | Веб-интерфейс Argo CD (`v3.6.7`), раздел Applications до создания приложения |
| `36-ssh-private-key.png` | Вывод приватного SSH-ключа `~/.ssh/id_ed25519` для подключения репозитория |
| `37-argocd-repo-connected.png` | Подключённый репозиторий `git@github.com:murzakaevaa/devops11.git` (`Successful`) |
| `38-argocd-app-devops-psu.png` | Карточка приложения `devops-psu` (`Healthy`, `Synced`, ветка `release`) |
| `39-argocd-tree-rev6.png` | Дерево ресурсов `devops-psu` в Argo CD (`Sync OK` to `3f3939a`, `rev:6`) |
| `40-server-v2-files.png` | Содержимое `server/index.html` (`Hello! I'm version 2`) и `server/dockerfile` |
| `41-release-pr5-success.png` | Успешный запуск `Publish Docker image` (`#8`, PR `#5`, коммит `f4e99c7`) |
| `42-browser-hello-v2.png` | Ответ `Hello! I'm version 2` в браузере по `http://127.0.0.1:12345` |
| `43-argocd-synced-final.png` | Итоговое состояние `devops-psu` в Argo CD (`Healthy`, `Synced` to `dfa95f7`, `rev:10`) |
