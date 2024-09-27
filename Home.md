Welcome to the dvpwa wiki!


Building:

```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64

docker compose build
docker tag dvpwa-sqli:latest insecureapps/dvpwa-sqli:latest
docker push insecureapps/dvpwa-sqli:latest
```