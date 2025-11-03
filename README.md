### 1. Définir le tag d'image

Avant de construire les images Docker, définissez le tag à utiliser :

```bash
export IMAGE_TAG="v1.0.0"
```

### 2. Construire les images

Utilisez Docker Compose pour construire toutes les images :

```bash
docker-compose build
```

### 3. Vérifier la configuration

Pour vérifier que le tag d'image est bien défini :

```bash
echo $IMAGE_TAG
```


## Déploiement sur MicroK8s
#### 1. Construire l'image avec build direct

```bash
# Pour cycling-network
docker build --no-cache -t mgl7361/cycling-network-img:v1.0.0 ./cycling-network-img/

# Pour large-parks-and-public-spaces  
docker build --no-cache -t mgl7361/large-parks-and-public-spaces-img:v1.0.0 ./large-parks-and-public-spaces-img/
```

#### 2. Sauvegarder les images en archives tar

```bash
# Cycling network
docker save mgl7361/cycling-network-img:v1.0.0 > cycling-network-img-v1.0.0.tar

# Large parks and public spaces
docker save mgl7361/large-parks-and-public-spaces-img:v1.0.0 > large-parks-and-public-spaces-img-v1.0.0.tar
```

#### 3. Transférer les archives vers la VM MicroK8s

```bash
# Transférer cycling network
multipass transfer cycling-network-img-v1.0.0.tar microk8s:/tmp/

# Transférer large parks
multipass transfer large-parks-and-public-spaces-img-v1.0.0.tar microk8s:/tmp/
```

#### 4. Importer les images dans MicroK8s

```bash
# Importer cycling network
multipass exec microk8s -- sudo microk8s ctr images import /tmp/cycling-network-img-v1.0.0.tar

# Importer large parks
multipass exec microk8s -- sudo microk8s ctr images import /tmp/large-parks-and-public-spaces-img-v1.0.0.tar
```

#### 5. Vérifier l'import

```bash
multipass exec microk8s -- sudo microk8s ctr images list | grep mgl7361
```

#### 6. Nettoyer les fichiers temporaires (optionnel)

```bash
# Sur la machine hôte
rm cycling-network-img-v1.0.0.tar large-parks-and-public-spaces-img-v1.0.0.tar

# Dans la VM MicroK8s
multipass exec microk8s -- sudo rm /tmp/cycling-network-img-v1.0.0.tar
multipass exec microk8s -- sudo rm /tmp/large-parks-and-public-spaces-img-v1.0.0.tar
```
