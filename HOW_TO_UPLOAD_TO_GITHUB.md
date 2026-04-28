# Как да качиш проекта в GitHub

## 1. Разархивирай ZIP файла

Отвори папката `toncho_tonev_76_github_project`.

## 2. Провери commit-ите

В терминал/CMD в папката напиши:

```bash
git log --oneline
```

Трябва да видиш 20 commit-а.

## 3. Създай празно repository в GitHub

В GitHub натисни:
New repository → Repository name → Create repository

Не добавяй README, защото проектът вече има.

## 4. Свържи проекта с GitHub

Смени `USERNAME` и `REPO-NAME`:

```bash
git remote add origin https://github.com/USERNAME/REPO-NAME.git
git branch -M main
git push -u origin main
```

## 5. Проверка

В GitHub отвори repository-то и провери:
- има README;
- има docs;
- има diagrams;
- има 20 commit-а.
