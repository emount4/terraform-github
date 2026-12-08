# Практическая работа №13 — Terraform и GitHub

Конфигурация управляет учебным репозиторием devops-terraform-lab,
защитой ветки main и вебхуком. Использован провайдер GitHub 6.7.5.

Скопируйте terraform.tfvars.example в terraform.tfvars и задайте свои
значения. Передайте действующий токен GitHub через переменную GITHUB_TOKEN.

Выполните terraform init, terraform validate и terraform plan.
Перед terraform apply проверьте список запланированных изменений.

Токен, рабочий terraform.tfvars, сохранённые планы и состояние Terraform
хранятся локально. В итоговой конфигурации вебхук отключён.
