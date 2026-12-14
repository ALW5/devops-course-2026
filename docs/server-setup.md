## 10. Ansible

Управляющий узел Linux или WSL запускает Ansible из devops-course-2026/ansible. Цель — Ubuntu Server 24.04 на devops-vm, 192.168.56.102, SSH на порту 22. Первичный inventory/bootstrap.ini использует alw по паролю. Штатный inventory/prod.ini выбирает devops и ключ ~/.ssh/devops_vm.

Роль base устанавливает Docker CE и зависимости. Роль ssh добавляет открытый ключ, настраивает sudo, SSH и UFW. Роль nginx принимает HTTP на порту 80. Роль app публикует контейнер на 127.0.0.1:5000 и проверяет /health.

Образ ghcr.io/alw5/devops-ci-app:5341dd7858d7c51b66d75a5f37b894c694597ff5

```bash
cd ~/devops-course-2026/ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
ansible-playbook site.yml
ansible-playbook verify.yml
curl -fsS http://192.168.56.102/health
```
