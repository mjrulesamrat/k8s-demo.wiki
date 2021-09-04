Welcome to the k8s-demo wiki!

# Build images on cloud shell

Clone the repository. **It's Open source and Free!**

```
docker build -t bank-service:latest bank-service/

docker build -t professor-service:latest professor-service/
```

# Tag image with gcr.io/[project-name]

```
docker tag bank-service gcr.io/[project-name]/bank-servie

docker tag professor-service gcr.io/[project-name]/professor-servie
```

# Push images to Google Container Registries

```
docker push grc.io/[project-name]/bank-service

docker push grc.io/[project-name]/professor-service
```