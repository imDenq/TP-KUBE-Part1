# TP Kubernetes – KASZAK Théo – Découverte et prise en main avec Minikube

## Environnement

- VM Debian 13 sous VMware Workstation (NAT, 4 Go RAM, 4 CPU)
- Docker 29.10.1, kubectl v1.37.3, Minikube v1.39.0
- Les fichiers YAML sont dans le dossier [`yaml/`](yaml/) et les captures dans [`screenshots/`](screenshots/)

![Prérequis](screenshots/P0-prerequis.png)

---

## Partie 1 – Démarrage de Minikube

**Q1** – Minikube est bien installé dans `/usr/local/bin`.

![P1 Q1](screenshots/P1-Q1.png)

**Q2** – Démarrage du cluster avec le driver Docker.

![P1 Q2](screenshots/P1-Q2.png)

**Q3** – Le cluster tourne : host, kubelet et apiserver en Running.

![P1 Q3](screenshots/P1-Q3.png)

**Q4** – Kubernetes en version **v1.37.0** (Server Version).

![P1 Q4](screenshots/P1-Q4.png)

---

## Partie 2 – Découverte de kubectl

**Q1 / Q2** – Un seul nœud `minikube` (control-plane, Ready), puis le détail du nœud : conditions, IP, ressources, pods système.

![P2 Q1 Q2](screenshots/P2-Q1-Q2a.png)
![P2 Q2](screenshots/P2-Q2b.png)

On remarque que l'OS Image est Debian 12 alors que la VM est en Debian 13 : avec le driver Docker, le nœud Minikube est en fait un conteneur.

**Q3** – Namespaces existants : `default`, `kube-node-lease`, `kube-public`, `kube-system`.

![P2 Q3](screenshots/P2-Q3.png)

**Q4** – Le namespace utilisé par défaut est `default`.

![P2 Q4](screenshots/P2-Q4.png)

---

## Partie 3 – Création d'un Pod

**Q1** – Fichier [`pod-nginx.yaml`](yaml/pod-nginx.yaml) :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

![P3 Q1](screenshots/P3-Q1.png)

**Q2 / Q3** – Création du Pod et vérification, il est en Running.

![P3 Q2 Q3](screenshots/P3-Q2-Q3.png)

**Q4** – État du Pod : Running, Ready, et les events montrent tout le cycle (Scheduled, Pulling, Pulled, Created, Started).

![P3 Q4](screenshots/P3-Q4.png)

**Q5** – Logs du Pod, on voit le démarrage de nginx.

![P3 Q5](screenshots/P3-Q5.png)

---

## Partie 4 – Déploiement avec un Deployment

Avant de commencer, j'ai supprimé le Pod de la partie 3 (`kubectl delete pod nginx-pod`). Il n'a jamais été recréé (on le voit dans les events de la partie 6 : `Killing pod/nginx-pod`).

**Q1** – Fichier [`deployment-nginx.yaml`](yaml/deployment-nginx.yaml) :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

![P4 Q1](screenshots/P4-Q1.png)

**Q2 / Q3** – Application du Deployment, 3 Pods créés.

![P4 Q2 Q3](screenshots/P4-Q2-Q3.png)

**Q4 / Q5** – Passage à 5 réplicas avec `kubectl scale`, les 3 anciens Pods sont gardés et 2 nouveaux sont créés.

![P4 Q4 Q5](screenshots/P4-Q4-Q5.png)

---

## Partie 5 – Exposition de l'application

**Q1** – Fichier [`service-nginx.yaml`](yaml/service-nginx.yaml) :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

![P5 Q1](screenshots/P5-Q1.png)

**Q2** – Le Service est de type **NodePort** : il ouvre le port 30080 sur le nœud pour accéder à l'appli depuis l'extérieur du cluster.

![P5 Q2](screenshots/P5-Q2.png)

**Q3** – Le Service est bien créé, il a 5 endpoints (un par Pod).

![P5 Q3](screenshots/P5-Q3.png)

**Q4** – L'IP du nœud Minikube (192.168.49.2) n'est accessible que depuis la VM, donc j'ai utilisé `kubectl port-forward` pour exposer l'appli sur l'IP de la VM.

![P5 Q4](screenshots/P5-Q4.png)

**Q5** – Test avec `curl` depuis la VM, puis depuis le navigateur sur Windows.

![P5 Q5 curl](screenshots/P5-Q5a.png)
![P5 Q5 navigateur](screenshots/P5-Q5b.png)

---

## Partie 6 – Observation et diagnostic

**Q1** – Toutes les ressources : 5 Pods, le Service, le Deployment et son ReplicaSet.

![P6 Q1](screenshots/P6-Q1.png)

**Q2** – Description d'un Pod. La différence avec le Pod de la partie 3 c'est la ligne `Controlled By: ReplicaSet/nginx-deployment-75cc477c85`, le Pod est géré par le ReplicaSet.

![P6 Q2](screenshots/P6-Q2a.png)
![P6 Q2](screenshots/P6-Q2b.png)

**Q3** – Events du Deployment (scale de 0 à 3 puis de 3 à 5) et events du namespace.

![P6 Q3 deployment](screenshots/P6-Q3a.png)
![P6 Q3 events](screenshots/P6-Q3b.png)

**Q4** – Suppression d'un Pod avec `kubectl get pods -w` dans un autre terminal. Le Pod `2qzmz` passe en Terminating et un nouveau Pod `sbspx` est créé direct, on reste à 5 Pods.

![P6 Q4](screenshots/P6-Q4a.png)
![P6 Q4](screenshots/P6-Q4b.png)
![P6 Q4](screenshots/P6-Q4c.png)
![P6 Q4](screenshots/P6-Q4d.png)

---

## Partie 7 – Nettoyage

**Q1** – Suppression du Deployment, les Pods sont supprimés avec.

![P7 Q1](screenshots/P7-Q1.png)

**Q2 / Q3** – Suppression du Service. Il ne reste que `service/kubernetes`, c'est le service de l'API server créé par défaut.

![P7 Q2 Q3](screenshots/P7-Q2-Q3.png)

**Q4** – Arrêt de Minikube.

![P7 Q4](screenshots/P7-Q4.png)

---

## Questions de réflexion

**1. Quel est l'intérêt d'utiliser un Deployment plutôt qu'un Pod seul ?**

Un Deployment crée un ReplicaSet qui permet de manager les Pods. Sans ça, si le Pod tombe, rien n'est là pour le relancer. On l'a vu dans le TP : le Pod seul supprimé n'a jamais été recréé, alors que le Pod du Deployment a été recréé direct. En plus, on peut changer le nombre de réplicas facilement.

**2. Quel est le rôle d'un Service dans Kubernetes ?**

Un Service permet de fournir un accès réseau stable à un groupe de Pods, qui eux changent d'IP aux redémarrages, etc. Il trouve les Pods grâce aux labels (ici `app=nginx`) et répartit le trafic entre eux. Il s'appuie sur le DNS intégré au cluster, ce qui permet d'y accéder par son nom.

**3. En quoi Minikube est-il utile pour l'apprentissage de Kubernetes ?**

Minikube permet d'avoir un vrai cluster Kubernetes en local sur une seule machine, sans avoir besoin de plusieurs serveurs ou d'un cloud. Ça s'installe et se lance en une commande, et si on casse quelque chose on peut tout supprimer et repartir de zéro. C'est pratique pour tester et apprendre sans risque.

**4. Quels seraient les impacts d'une panne d'un Pod dans un Deployment ?**

Si un Pod tombe, le ReplicaSet voit qu'il n'y a plus le nombre de réplicas demandé et en recrée un automatiquement (vu en partie 6). Si c'est le conteneur qui plante, c'est le kubelet qui le redémarre, avec un délai qui augmente à chaque échec (CrashLoopBackOff). Comme les autres Pods tournent toujours et que le Service n'envoie plus de trafic au Pod en panne, l'appli reste accessible.

---

## Commandes exécutées

```bash
# Partie 1
minikube version
which minikube
minikube start --driver=docker
minikube status
kubectl version

# Partie 2
kubectl get nodes
kubectl describe node minikube
kubectl get namespaces
kubectl config get-contexts
kubectl get pods

# Partie 3
cat pod-nginx.yaml
kubectl apply -f pod-nginx.yaml
kubectl get pods -o wide
kubectl describe pod nginx-pod
kubectl logs nginx-pod

# Partie 4
kubectl delete pod nginx-pod
cat deployment-nginx.yaml
kubectl apply -f deployment-nginx.yaml
kubectl get deployments
kubectl get pods
kubectl scale deployment nginx-deployment --replicas=5

# Partie 5
cat service-nginx.yaml
kubectl apply -f service-nginx.yaml
kubectl get service nginx-service
kubectl describe service nginx-service
minikube service nginx-service --url
kubectl port-forward --address 0.0.0.0 service/nginx-service 8080:80
curl http://192.168.49.2:30080

# Partie 6
kubectl get all
kubectl describe pod nginx-deployment-75cc477c85-2qzmz
kubectl describe deployment nginx-deployment
kubectl get events
kubectl get pods -w
kubectl delete pod nginx-deployment-75cc477c85-2qzmz

# Partie 7
kubectl delete deployment nginx-deployment
kubectl delete service nginx-service
kubectl get all
minikube stop
minikube status
```
