# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : Ghlouci Merwan**
**Groupe : RS1 **

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 noeuds, k3d-lab-server-0= control-plane, c'est le cerveau du cluster, Il décide où placer les pods et surveille l'état du cluster.  k3d-lab-agent-0 et k3d-lab-agent-1 = ils exécutent les pods applicatifs que le control-plane confie. 
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > Docker ps montre 4 conteneurs Docker k3d-lab-server-0, k3d-lab-agent-0, k3d-lab-agent-1 et k3d-lab-serverlb. un nœud est un conteneur Docker qui fait tourner k3s

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >deployment.apps/we  replicaset.apps/web-68d995574f pod/web-68d995574f-xxxxx
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >un nouveau pod est redeployer, car un programme compare l'etat voulu et l'etat réel et il change si besoin

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >non le message bienvenue part la page par défaut « Welcome to nginx! » revient. On a écrit index.html dans le système de fichiers du conteneur, et ce système de fichiers est éphémère, au redeploiment du pod il se perd.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le tunnel reste attaché à l'ancien pod et ne vérifie plus le Service

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create est impératif : il crée un objet, et il échoue avec l'erreur AlreadyExists si cet objet existe déjà. kubectl apply est déclaratif : il compare le fichier YAML à l'état du cluster, puis crée ou met à jour l'objet pour que les deux correspondent
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >e selector dit au Service vers quels pods envoyer le trafic.S'il ne correspond à aucun pod, le Service est quand même créé, mais il n'a aucun endpoint

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS             RESTARTS   AGE    IP          NODE               NOMINATED NODE   READINESS GATES
site-75775484b-lkczs   1/1     Running            0          48s    10.42.1.8   k3d-lab-agent-0    <none>           <none>
site-75775484b-nmwcm   1/1     Running            0          5m1s   10.42.2.7   k3d-lab-agent-1    <none>           <none>
site-75775484b-vfhj4   1/1     Running            0          48s    10.42.0.5   k3d-lab-server-0   <none>           <none>

   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le nouveau pod passe en ErrImagePull, puis en ImagePullBackOff : Kubernetes n'arrive pas à télécharger l'image, puis réessaie à intervalles de plus en plus longs. Le tag 9.99 n'existe pas sur Docker Hub.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui, le site est resté en ligne. Pendant un rolling update, Kubernetes crée d'abord un nouveau pod et attend qu'il soit Ready avant de supprimer un ancien pod

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://fantastic-journey-gvp4grpv54439g6g-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >Oui, Portainer et kubectl parlent au même composant : l'API server (kube-apiserver) du control-plane, qui tourne sur k3d-lab-server-0

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
