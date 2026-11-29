# terraform-aws-novasphere-web

Module Terraform de l'équipe NovaSphere : la **pile web** commune aux environnements dev et prod.

Il crée, dans un VPC existant :

- un **Security Group de l'ALB** : HTTP 80 depuis Internet, sortie uniquement vers les instances ;
- un **Security Group des instances** : HTTP 80 **uniquement depuis le SG de l'ALB**, aucun port SSH, sortie limitée à 80 et 443 (paquets, SSM) ;
- un **Launch Template** : AMI fournie, profil IAM, **IMDSv2 obligatoire** (`http_tokens = "required"`, hop limit 1), IP publique, script de démarrage `bootstrap.sh` ;
- un **Application Load Balancer** (`drop_invalid_header_fields = true`), un **target group** (health check sur `/`) et un **listener** HTTP 80 ;
- un **Auto Scaling Group** (au moins 2 instances par défaut, `health_check_type = "ELB"`, rafraîchissement progressif des instances à chaque nouvelle version du Launch Template).

Le module ne contient **aucun bloc `provider`** : c'est l'environnement appelant qui configure le provider AWS et la région.

## Prérequis

- Terraform **1.14 ou plus**, provider `hashicorp/aws` **6.x** ;
- un VPC avec au moins deux **subnets publics** (deux zones de disponibilité) ;
- une **image Amazon Linux 2023** : `bootstrap.sh` utilise `dnf` et l'AWS CLI, présents d'origine sur cette image ;
- un **profil d'instance IAM** autorisé à faire `ssm:GetParameter` sur le chemin du secret (et, idéalement, `AmazonSSMManagedInstanceCore` pour Session Manager) ;
- un **paramètre SSM** (SecureString) au chemin `/<project>/<environment>/<secret_name>`, créé par l'environnement appelant.

## Utilisation

Toujours appeler le module **par un tag**, et le même tag dans dev et prod :

```hcl
module "web" {
  source = "git::https://github.com/adam-gouard/terraform-aws-novasphere-web.git?ref=v0.1.1"

  project               = "novasphere"
  environment           = var.environment          # "dev" ou "prod"
  vpc_id                = module.vpc.vpc_id
  subnet_ids            = module.vpc.public_subnets
  ami_id                = data.aws_ami.al2023.id
  instance_type         = var.instance_type
  instance_profile_name = aws_iam_instance_profile.web.name
}
```

## Entrées

| Nom | Type | Défaut | Description |
|---|---|---|---|
| `project` | `string` | — (obligatoire) | Nom du projet, utilisé dans les noms des ressources et le chemin SSM |
| `environment` | `string` | — (obligatoire) | `dev` ou `prod` ; **validation** : toute autre valeur est refusée |
| `vpc_id` | `string` | — (obligatoire) | ID du VPC |
| `subnet_ids` | `list(string)` | — (obligatoire) | Subnets publics de l'ALB et de l'ASG (deux zones) |
| `ami_id` | `string` | — (obligatoire) | AMI Amazon Linux 2023 du Launch Template |
| `instance_type` | `string` | `"t3.micro"` | Type d'instance |
| `instance_profile_name` | `string` | — (obligatoire) | Profil IAM des instances |
| `min_size` | `number` | `2` | Taille minimale de l'ASG |
| `max_size` | `number` | `4` | Taille maximale de l'ASG |
| `secret_name` | `string` | `"app-secret"` | Nom du paramètre SSM ; chemin complet : `/<project>/<environment>/<secret_name>` |

## Sorties

| Nom | Description |
|---|---|
| `alb_dns_name` | Nom DNS de l'ALB, l'adresse du site |
| `target_group_arn` | ARN du target group |
| `asg_name` | Nom de l'Auto Scaling Group |

## Ce que fait `bootstrap.sh`

Le script est rendu par `templatefile` : il reçoit `project`, `environment`, `region` et le **chemin** du secret, jamais sa valeur. Au démarrage de chaque instance, il :

1. installe nginx ;
2. lit le secret dans Parameter Store (`aws ssm get-parameter --with-decryption`, jusqu'à 10 essais) grâce au profil IAM, et l'écrit dans `/etc/<project>/secret` (droits 600) ;
3. écrit une page qui affiche le projet, l'environnement, le nom de l'instance et `Secret chargé : oui` suivi d'une empreinte tronquée (`sha256sum | cut -c1-8`), **jamais la valeur** ;
4. démarre nginx.

## Versions

Chaque évolution est publiée sous un **nouveau tag**. Un tag publié n'est jamais modifié.

| Tag | Changement |
|---|---|
| `v0.1.0` | Pile web complète : SG, Launch Template, ALB, target group, listener, ASG, bootstrap |
| `v0.1.1` | Correctif : description de règle de SG sans apostrophe (refusée par AWS) |
