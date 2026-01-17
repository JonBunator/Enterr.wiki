When you are **not** using Docker Compose, or management tools like [Portainer](https://portainer.io) or [Unraid](https://unraid.net), you need to access the container's console and manually launch the user management script.


# 1. Access the container
## Portainer
To access the container's console, follow this guide: [Access a container's console in Portainer](https://docs.portainer.io/user/docker/containers/console)

## Unraid / Docker
1. Open a terminal on your host machine.
2. Run the following command:
```
docker ps
```
3. Note the ID of the **Enterr** container.
4. Run the following command, replacing *NOTED_ID* with the actual container ID:
```
docker exec -it NOTED_ID /bin/bash
```

# 2. Run the user management script
### Create a user
```bash
/app/backend/venv/bin/python /app/backend/src/user_management.py create_user <USERNAME> <PASSWORD>
```
```bash
/app/backend/venv/bin/python /app/backend/src/user_management.py create_user my_username 123456
```

### Delete a user
```bash
/app/backend/venv/bin/python /app/backend/src/user_management.py delete_user <USERNAME>
```
```bash
/app/backend/venv/bin/python /app/backend/src/user_management.py delete_user my_username
```

### Set a different password
```bash
/app/backend/venv/bin/python /app/backend/src/user_management.py set_password <USERNAME> <NEW_PASSWORD>
```
```bash
/app/backend/venv/bin/python /app/backend/src/user_management.py set_password my_username 456789
```


