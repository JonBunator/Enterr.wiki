When you are not using docker compose like [Portainer](https://portainer.io) or [Unraid](https://unraid.net/), you have to access the container's console and launch the user management script directly.

# 1. Access container
## Portainer
To access the container's console, follow this guide: https://docs.portainer.io/user/docker/containers/console

## Unraid / Docker
1. Open a terminal on your host
2. Run the following command
```
docker ps
```
3. Note the ID of the Enterr container
4. Run the following command
```
docker exec -it NOTED_ID /bin/bash
```
*NOTED_ID should be replaced with the ID of the container*

# 2. Run the user management script
### Create a user
```bash
python /app/backend/src/user_management.py create_user <USERNAME> <PASSWORD>
```
```bash
python /app/backend/src/user_management.py create_user my_username 123456
```

### Delete a user
```bash
python /app/backend/src/user_management.py delete_user <USERNAME>
```
```bash
python /app/backend/src/user_management.py delete_user my_username
```

### Set a different password
```bash
python /app/backend/src/user_management.py set_password <USERNAME> <NEW_PASSWORD>
```
```bash
python /app/backend/src/user_management.py set_password my_username 456789
```


