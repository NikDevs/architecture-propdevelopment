### Создание пользователей
```shell
kubectl apply -f 01-create-users.yaml
```

### Создание ролей
```shell
kubectl apply -f 02-create-roles.yaml
```

### Привязка ролей к пользователям
```shell
kubectl apply -f 03-bind-users.yaml
```