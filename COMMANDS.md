## DOCKER COMMANDS

1. List containers
```
docker ps
docker ps --all
```

2. To see logs for debugging
```
docker logs <container-id>
```

3. Run a container
```
docker run <image-name>
```

4. Stop a container - SIGTERM
```
docker stop <container-id>
```

5. Kill a container - SIGKILL
```
docker kill <container>
```