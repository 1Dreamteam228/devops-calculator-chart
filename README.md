# Helm-чарт калькулятора

Чарт для https://github.com/1Dreamteam228/devops-calculator

Версію образу в `values.yaml` оновлює GitHub Actions, зміни в кластер переносить Argo CD.

Перевірка:

    helm lint devops-calculator
    helm template devops-calculator devops-calculator
