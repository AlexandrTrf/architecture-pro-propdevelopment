## Команды для запуска

Применение namespace:
```bash
kubectl apply -f 01-create-namespace.yaml
```

Установка Gatekeeper
```bash
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/release-3.14/deploy/gatekeeper.yaml
```

Загрузка ConstraintTemplates и Constraints
```bash
kubectl apply -f gatekeeper/constraint-templates/
kubectl apply -f gatekeeper/constraints/
```

Запуск верификации
```bash
cd verify
./verify-admission.sh  
./validate-security.sh 
```