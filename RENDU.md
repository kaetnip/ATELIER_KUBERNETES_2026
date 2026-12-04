# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** LEE Guy-Bom
**Groupe :** RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >kubectl get nodes affiche 3 nœuds : k3d-lab-server-0 (control-plane) le nœud maître qui pilote le cluster et héberge l'API Server, k3d-lab-agent-0 et k3d-lab-agent-1 les deux nœuds workers chargés d'exécuter les pods applicatifs.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >docker ps montre 4 conteneurs Docker en cours d'exécution : les 3 nœuds du cluster (k3d-lab-server-0, k3d-lab-agent-0, k3d-lab-agent-1) utilisant l'image rancher/k3s:v1.35.5-k3s1, ainsi qu'un conteneur proxy/load balancer (k3d-lab-serverlb avec l'image ghcr.io/k3d-io/k3d-proxy:5.9.0). Concrètement, dans k3d, un « nœud » est un conteneur Docker qui exécute k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >La commande kubectl create deployment web --image=nginx a créé trois objets : un Deployment (deployment.apps/web), un ReplicaSet (replicaset.apps/web-68d995574fUn) et un Pod (pod/web-68d995574f-tpxlv (remplacé ensuite par pod/web-68d995574f-mjrfs) 
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Dès que le pod web-68d995574f-tpxlv est passé en statut Terminating, Kubernetes a immédiatement créé un nouveau pod avec un nouveau suffixe (web-68d995574f-mjrfs), qui est passé de Pending à ContainerCreating puis Running en 1 seconde. Cela s'explique par la boucle de réconciliation de Kubernetes : le Deployment gère un ReplicaSet dont l'état désiré est de maintenir 1 réplica en vie (DESIRED: 1). Dès qu'il constate que le pod disparaît, il en recrée automatiquement un nouveau pour rétablir l'état désiré.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non, la page par défaut Welcome to nginx! est revenue. Le système de fichiers d'un conteneur est éphémère : lorsque le ReplicaSet recrée un pod, celui-ci repart de zéro à partir de l'image nginx d'origine, ce qui efface toute modification manuelle effectuée dans l'ancien conteneur.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Même lorsqu'il cible un Service, kubectl port-forward s'attache en réalité à un seul pod précis. Dès que ce pod est supprimé, le tunnel est rompu et cesse de fonctionner.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create relève d'une approche impérative : on ordonne la création d'une ressource précise (et la commande échoue si elle existe déjà). kubectl apply relève d'une approche déclarative : on décrit l'état désiré dans des fichiers YAML ; Kubernetes crée les ressources manquantes ou met à jour celles qui existent déjà pour correspondre aux manifestes.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector permet au Service d'identifier les pods vers lesquels rediriger le trafic, en s'appuyant sur leurs labels. S'il ne correspond à aucun pod, le Service n'a aucun endpoint associé (kubectl get endpoints reste vide) et aucune requête ne peut être acheminée.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-75775484b-dxwf7   1/1     Running   0          4m42s   10.42.1.5   k3d-lab-agent-1    <none>           <none>
   site-75775484b-f24sc   1/1     Running   0          8s      10.42.0.8   k3d-lab-agent-0    <none>           <none>
   site-75775484b-fdr7c   1/1     Running   0          9s      10.42.2.6   k3d-lab-server-0   <none>           <none>
   ```

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le nouveau pod (site-fc576997-rtxq2) était en statut Pending avec le conteneur en état Waiting pour la raison ErrImagePull (qui passe ensuite en ImagePullBackOff), car l'image nginx:9.99 est introuvable.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui, le site restait accessible. Lors d'une mise à jour progressive (rolling update), Kubernetes ne supprime pas les anciens pods tant que le nouveau pod n'est pas prêt (Running / Ready). Comme le nouveau pod échoue à télécharger son image, les anciens réplicas sains restent actifs et continuent de servir le trafic sans interruption.   

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://silver-telegram-vgrx9r5qvjx24qq-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >Oui, le Deployment mario créé depuis l'interface graphique est un objet Kubernetes standard parfaitement visible via kubectl get deploy mario. Portainer et kubectl communiquent tous les deux avec le même composant : l'API Server de Kubernetes.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
