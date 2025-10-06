# EKS VPC Cluster (Terraform)

Проєкт створює VPC та EKS кластер в AWS за допомогою офіційних модулів Terraform.

## Вимоги
- Terraform >= 1.5
- AWS CLI, налаштований профіль (`aws configure --profile <profile>`)
- kubectl

## Структура
```
eks-vpc-cluster/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tf
├── backend.tf
├── vpc/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── terraform.tf
│   └── backend.tf
├── eks/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── terraform.tf
│   └── backend.tf
└── README.md
```

## Швидкий старт
1. Заповніть бекенд S3/DynamoDB у `backend.tf` (корінь, `vpc/`, `eks/`).
2. Налаштуйте значення у `variables.tf` або через `terraform.tfvars`.
3. Ініціалізуйте та застосуйте:
```bash
terraform init
terraform apply -auto-approve
```
4. Оновіть kubeconfig та перевірте ноди:
```bash
aws eks --region <region> update-kubeconfig --name <cluster_name> --profile <profile>
kubectl get nodes -o wide
```

## Знищення ресурсів
```bash
terraform destroy
```
УВАГА: `destroy` також видалить S3-бакет бекенду, якщо він створений у цьому ж обліковому записі та не захищений. Рекомендується створювати бекенд заздалегідь/окремо.

## Гілка
Працюйте у гілці `lesson-5-6`. Після завершення запакуйте у zip: `zip -r ДЗ5_Прізвище_Імʼя.zip .` та перевірте `unzip -l`.
