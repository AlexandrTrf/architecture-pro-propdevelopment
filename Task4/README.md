## Порядок выполнения (Git Bash)

1. **Запустите Minikube:**
   ```bash
   minikube start
   ```

2. **Создайте пользователей:**
   ```bash
   ./create_users.sh
   ```

3. **Создайте роли:**
   ```bash
   ./create_roles.sh
   ```

4. **Свяжите пользователей с ролями:**
   ```bash
   ./bind_users_roles.sh
   ```