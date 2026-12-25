# Git-сервіс: Vagrant + Ansible + Traefik + Gitea + PostgreSQL

## Запуск
1. Встановіть VirtualBox 7.1+ і Vagrant.
2. Завантажити `box vagrant box add bento/ubuntu-24.04 --provider virtualbox --architecture amd64`
3. У теці проєкту: `vagrant up`
4. Додайте в hosts: `192.168.56.10 git.local.test`
   - Linux/macOS: `/etc/hosts`
   - Windows: `C:\Windows\System32\drivers\etc\hosts` (від адміністратора)
5. Відкрийте https://git.local.test (сертифікат самопідписаний). Логін `gitadmin`, пароль:
   `vagrant ssh -c "sudo cat /etc/gitea-stack/secrets/admin_password"`

## Перевірка
- `vagrant provision` — очікується `changed=0`
- `vagrant reload` — сервіси мають стартувати самі
- `vagrant ssh -c "sudo docker compose -f /opt/gitea-stack/compose.yaml ps"` — стан контейнерів

`vagrant destroy` видаляє VM разом з усіма даними.

## Перевірки в GitHub Actions
Запускаються на кожен push і pull request (`.github/workflows/ci.yml`).

| Job | Інструмент | Коли падає | Артефакт |
|---|---|---|---|
| Ansible and Compose | syntax-check, ansible-lint, `docker compose config` | будь-яка помилка | `lint-reports` |
| CVE | Grype, окремо для кожного образу з Compose | High/Critical, для яких є виправлення | `cve-*` |
| IaC misconfigurations | KICS | High/Critical | `iac-report` |
| Secret scan | Gitleaks, уся історія Git | знайдено секрет | `secrets-report` |
| Deploy test | два запуски Ansible | помилка або зміни на другому запуску | `deploy-logs` |

Щоб зміни з проваленими перевірками не потрапляли в `main`, увімкніть Ruleset з обов'язковими status checks.
