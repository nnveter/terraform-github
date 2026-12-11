# terraform-github

Учебный проект (ПР № 13, «Инструменты девопс»): декларативное управление ресурсами GitHub
средствами Terraform и провайдера `integrations/github`.

Управляемые ресурсы:

| Адрес | Назначение |
|---|---|
| `github_repository.lab` | публичный репозиторий `devops-terraform-lab` (README, Issues) |
| `github_branch_protection.main` | защита `main`: 1 одобрение, `dismiss_stale_reviews`, `enforce_admins` |
| `github_repository_collaborator.reviewer` | коллаборатор с правом `push` |
| `github_repository_webhook.events` | webhook на события `issues`, `pull_request` |

## Запуск

```bash
umask 077
cp terraform.tfvars.example terraform.tfvars
# замените заглушки: github_owner, collaborator_login, webhook_url (HTTPS)

# токен (classic, public_repo, короткий срок) — только в переменной окружения текущего терминала
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN

terraform init
terraform plan -out=lab.tfplan   # проверьте действия и числа add/change/destroy
terraform apply lab.tfplan
rm -f lab.tfplan
unset GITHUB_TOKEN
```

Для новой инфраструктуры имя репозитория должно быть свободно. Для уже существующей нужен
исходный `terraform.tfstate` либо импорт объектов (`terraform import github_repository.lab devops-terraform-lab`).
Клонирование этого Git-репозитория **не** восстанавливает состояние Terraform.

В Git не хранятся: `terraform.tfstate*`, `*.tfplan`, `terraform.tfvars`, `.terraform/` (см. `.gitignore`).
`.terraform.lock.hcl` хранится в Git: он фиксирует версию и контрольные суммы провайдера.

Примечание: провайдер 6.7.2 из методички падает с `InternalValidate` (issue #2838/#2839),
поэтому закреплена исправленная версия 6.7.3.
