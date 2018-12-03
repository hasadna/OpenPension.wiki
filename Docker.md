# FAQ:

### Q:
I want to run stuff on the server like manage.py, custom scrits etc...
### A:
Two ways:
1. Run a one-off command in the container you want `docker-compose exec <service name> <commands>`
2. Enter the shell inside the service's container `docker-compose exec <service name> /bin/sh`