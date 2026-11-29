# Déploiement d'Argo CD en haute disponibilité

> Projet de laboratoire DevOps --- Kubernetes, GitOps, RBAC, SSO OIDC et
> observabilité.

## 1. Présentation

Ce projet met en place une plateforme GitOps basée sur **Argo CD** sur
un cluster Kubernetes de laboratoire créé avec **KIND**. La plateforme
est complétée par :

-   une configuration Argo CD multi-réplicas et Redis HA ;
-   l'exposition des interfaces via Ingress NGINX ;
-   le déploiement d'une application depuis un dépôt Git avec Kustomize
    ;
-   le contrôle d'accès RBAC ;
-   l'authentification centralisée via Keycloak et OIDC ;
-   la collecte et la consultation des journaux avec Grafana Alloy, Loki
    et Grafana.

**Important :** les validations décrites dans ce dépôt ont été réalisées
dans un environnement KIND. Elles ne constituent pas une qualification
de production sur le cluster Kubernetes on-premises cible.

## 2. Architecture globale

``` text
                         Utilisateur / Navigateur
                                  |
                           Ingress NGINX
                             /       \
                            /         \
                       Argo CD      Keycloak
                          |          (OIDC)
                          |             |
                    Dépôt Git       PostgreSQL
                    (Kustomize)     (base Keycloak)
                          |
                    Cluster Kubernetes
                          |
              +-----------+-----------+
              |                       |
         Application              Journaux Pods
              |                       |
           GitOps                 Grafana Alloy
                                      |
                                     Loki
                                      |
                                   Grafana
                              Dashboard d'audit
```

### Composants

  -----------------------------------------------------------------------
  Composant               Rôle                    Configuration de
                                                  laboratoire
  ----------------------- ----------------------- -----------------------
  KIND / Kubernetes       Cluster d'hébergement   1 control-plane + 3
                                                  workers, Kubernetes
                                                  v1.37.0

  Argo CD                 Réconciliation GitOps   Argo CD v3.5.6, chart
                                                  Helm 10.11.6

  Argo CD Server          API et interface        2 réplicas configurés

  Repo Server             Récupération et rendu   2 réplicas configurés
                          des manifests           

  Redis HA                Cache Argo CD           redis-ha activé

  Ingress NGINX           Accès HTTP aux          Ingress pour Argo CD et
                          interfaces              Keycloak

  Keycloak                Fournisseur d'identité  2 réplicas, version
                          OIDC                    26.8.1

  PostgreSQL              Base de données         Instance standalone
                          Keycloak                avec PVC

  Grafana Alloy           Collecte des logs       DaemonSet, 3 Pods
                          Kubernetes              observés

  Loki                    Stockage et             SingleBinary, 1
                          interrogation des logs  réplica, PVC 10 Gi

  Grafana                 Exploration et          1 réplica, PVC 5 Gi
                          dashboards              
  -----------------------------------------------------------------------

## 3. Prérequis

Les outils suivants sont nécessaires pour reproduire le laboratoire :

-   Docker Desktop ou un moteur Docker compatible ;
-   KIND ;
-   `kubectl` ;
-   Helm ;
-   Git ;
-   un navigateur Web.

Vérifier les installations :

``` powershell
docker version
kind version
kubectl version --client
helm version
git --version
```

## 4. Environnement Kubernetes

Le cluster de laboratoire utilisé porte le nom :

``` text
argocd-ha-lab
```

Il comprend un nœud control-plane et trois workers.

Vérifier le contexte et les nœuds :

``` powershell
kubectl config current-context
kubectl get nodes -o wide
```

Les namespaces utilisés sont principalement :

-   `argocd` : Argo CD ;
-   `keycloak` : Keycloak et PostgreSQL ;
-   `observability` : Alloy, Loki et Grafana ;
-   `ingress-nginx` : contrôleur Ingress NGINX.

> Les commandes de création du cluster dépendent du fichier KIND utilisé
> dans le laboratoire. Conserver ce fichier de configuration avec le
> projet si une reproduction exacte est nécessaire.

## 5. Déploiement Argo CD

Le chart Helm utilisé est `argo/argo-cd` en version `10.11.6`, avec Argo
CD `v3.5.6`.

Les valeurs personnalisées activent notamment :

-   deux réplicas pour Argo CD Server ;
-   deux réplicas pour Repo Server ;
-   Redis HA ;
-   les PodDisruptionBudgets ;
-   des contraintes de répartition topologique.

Vérifier les ressources :

``` powershell
kubectl get pods -n argocd -o wide
kubectl get svc -n argocd
kubectl get pdb -n argocd
```

Les valeurs Helm effectives peuvent être consultées avec :

``` powershell
helm get values <release-argocd> -n argocd
```

Adapter le nom de release à celui utilisé lors de l'installation.

## 6. Accès aux interfaces

Les noms locaux utilisés dans le laboratoire sont :

-   `argocd.local`
-   `keycloak.local`
-   `grafana.local`

Les entrées correspondantes ont été ajoutées au fichier `hosts` de
Windows. L'accès local au contrôleur Ingress a été réalisé avec un
port-forward dans un terminal dédié :

``` powershell
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80 8443:443
```

Ne pas fermer ce terminal tant que l'accès par port-forward est
nécessaire.

Les URL de laboratoire documentées sont :

-   Argo CD : `http://argocd.local:8080`
-   Keycloak : `http://keycloak.local:8080/auth`
-   Grafana : `http://grafana.local:3000`

Grafana a également été exposé avec le port-forward suivant :

``` powershell
kubectl port-forward -n observability svc/grafana 3000:80
```

## 7. GitOps : application de démonstration

Une application Argo CD nommée `nginx-dev` a été configurée depuis le
dépôt :

`https://github.com/miliwajdi744-bit/argocd-nginx-lab`

Paramètres documentés :

  Paramètre         Valeur
  ----------------- ----------------------------------
  Application       `nginx-dev`
  Révision          `HEAD`
  Chemin            `environments/dev`
  Destination       `https://kubernetes.default.svc`
  Namespace cible   `nginx-dev`
  Outil de rendu    Kustomize
  Synchronisation   Automatique
  Prune             Activé
  Self-Heal         Activé

Le test Self-Heal a consisté à modifier manuellement le nombre de
réplicas du Deployment, puis à observer la réconciliation vers l'état
déclaré dans Git.

## 8. RBAC et SSO Keycloak

### 8.1 RBAC Argo CD

Trois groupes sont utilisés :

-   `argocd-admins`
-   `argocd-developers`
-   `argocd-viewers`

Ils sont associés aux profils Admin, Developer et Viewer dans la
configuration RBAC d'Argo CD. Le rôle par défaut est configuré en
lecture seule.

Un test a confirmé qu'un utilisateur Viewer ne peut pas exécuter une
opération de synchronisation. Le serveur Argo CD a enregistré des refus
avec `grpc.code=PermissionDenied`.

### 8.2 Keycloak / OIDC

Keycloak est utilisé comme fournisseur d'identité.

Éléments configurés :

-   Realm : `argocd` ;
-   Client OIDC : `argocd` ;
-   flux Standard Flow activé ;
-   URI de redirection vers le callback Argo CD ;
-   mapper Group Membership ;
-   claim de groupes : `groups` ;
-   groupes correspondant aux rôles Argo CD.

L'intégration OIDC a été validée avec un utilisateur de test associé au
groupe `argocd-admins`.

**Sécurité :** ne jamais versionner ou publier les mots de passe,
tokens, client secrets ou contenus de Secrets Kubernetes. Les valeurs
sensibles doivent être fournies via un gestionnaire de secrets ou des
Secrets Kubernetes protégés.

### 8.3 Limite

Le scénario OIDC a été testé. L'intégration LDAP n'est pas documentée
comme réalisée dans ce laboratoire et reste à étudier si elle est
requise par l'environnement cible.

## 9. Journalisation et observabilité

La chaîne de collecte est composée de :

1.  **Grafana Alloy** : découverte des Pods Kubernetes et collecte des
    journaux ;
2.  **Loki** : réception, stockage et interrogation des logs ;
3.  **Grafana** : exploration des logs et visualisation des indicateurs.

La datasource Loki est configurée dans Grafana avec l'URL interne du
service Loki :

``` text
http://loki.observability.svc.cluster.local:3100
```

Exemples de requêtes LogQL utilisées :

``` logql
{namespace="argocd"}
```

``` logql
{namespace="argocd", pod=~"argocd-server.*"}
```

``` logql
{namespace="argocd", pod=~"argocd-server.*"} |= "grpc.method=Sync"
```

``` logql
{namespace="argocd", pod=~"argocd-server.*"} |= "PermissionDenied"
```

### Dashboard

Le dashboard créé dans Grafana s'intitule :

**ArgoCD Audit & Security Monitoring**

Il présente notamment :

-   les synchronisations réussies et les refus RBAC ;
-   le nombre de synchronisations réussies ;
-   le nombre de refus RBAC ;
-   les refus récents ;
-   l'évolution des refus dans le temps ;
-   les refus par opération.

Les valeurs affichées dépendent de la période sélectionnée dans Grafana.

### Configuration actuelle et limites

-   Loki est déployé en mode SingleBinary avec un seul réplica.
-   Loki utilise un PVC de 10 Gi et le stockage filesystem.
-   `auth_enabled` est désactivé dans la configuration documentée.
-   Alloy est déployé en DaemonSet.
-   Grafana dispose d'un PVC de 5 Gi.
-   La base SQLite de Grafana a été restaurée sur le PVC ; le dashboard
    et la datasource ont été vérifiés après redémarrage.

Cette chaîne fournit une visibilité opérationnelle sur les journaux
collectés. Elle ne constitue pas, à elle seule, un système d'audit
immuable ou une solution de conservation réglementaire.

## 10. Vérifications et tests réalisés

  -----------------------------------------------------------------------
  Vérification                        Résultat observé
  ----------------------------------- -----------------------------------
  Nœuds Kubernetes                    4 nœuds Ready

  Pods Argo CD                        Réplicas déployés et opérationnels

  Recréation d'un Pod Server          Recréation observée après
                                      suppression contrôlée

  Recréation d'un Pod Repo Server     Recréation observée après
                                      suppression contrôlée

  Accès via Ingress                   Interface Argo CD accessible

  Synchronisation GitOps              Application `nginx-dev`
                                      synchronisée

  Self-Heal                           Réconciliation observée après
                                      modification manuelle

  RBAC                                Refus d'une opération Sync pour le
                                      profil Viewer

  SSO OIDC                            Connexion via Keycloak validée

  Collecte Alloy / Loki               Journaux Argo CD consultables dans
                                      Loki

  Dashboard Grafana                   Dashboard affiché et datasource
                                      Loki fonctionnelle

  Persistance Grafana                 PVC Bound ; dashboard conservé
                                      après restauration et redémarrage
  -----------------------------------------------------------------------

## 11. Dépannage --- commandes utiles

### État des Pods

``` powershell
kubectl get pods -n argocd -o wide
kubectl get pods -n keycloak -o wide
kubectl get pods -n observability -o wide
```

### Événements d'un namespace

``` powershell
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

### Logs Argo CD Server

``` powershell
kubectl logs -n argocd deployment/argocd-server --since=30m
```

### Logs Alloy

``` powershell
kubectl logs -n observability daemonset/alloy --all-pods=true --since=15m
```

### État des volumes persistants

``` powershell
kubectl get pvc -n observability
kubectl get pvc -n keycloak
```

### État Helm

``` powershell
helm list -A
helm status <release> -n <namespace>
```

## 12. Limites et prochaines étapes

Avant une mise en production, les points suivants doivent être traités
et testés :

-   déployer et valider la configuration sur le véritable cluster
    Kubernetes on-premises ;
-   rendre PostgreSQL hautement disponible et tester les
    sauvegardes/restaurations ;
-   définir la rétention Loki et valider le fonctionnement du compactor
    ;
-   étudier un stockage objet durable pour Loki ;
-   activer les mécanismes d'authentification et de chiffrement adaptés
    pour l'accès à Loki ;
-   prévoir l'export externe et la protection contre l'altération des
    journaux d'audit ;
-   étudier l'intégration LDAP si elle est requise ;
-   tester la perte d'un worker et l'indisponibilité des dépendances ;
-   documenter la rotation des secrets, les mises à jour et les
    procédures de reprise.

## 13. Conclusion

Le laboratoire a permis de valider les principaux mécanismes d'une
plateforme GitOps sécurisée autour d'Argo CD : réplication des
composants Argo CD, synchronisation depuis Git, Self-Heal, RBAC,
authentification OIDC avec Keycloak et collecte des journaux avec Alloy,
Loki et Grafana.

La persistance Grafana a été activée et la base restaurée, ce qui a
permis de conserver le dashboard et la datasource Loki. Les limites
identifiées concernent principalement la résilience des dépendances de
stockage, la rétention et la protection des journaux, ainsi que la
validation sur l'infrastructure on-premises cible.

------------------------------------------------------------------------

## Informations de maintenance

-   **Projet :** Argo CD HA / GitOps / RBAC / SSO / Audit logs
-   **Environnement documenté :** KIND --- Kubernetes v1.37.0
-   **Dernière mise à jour :** 02 novembre 2026
-   **Document complémentaire :**
    `Rapport_Professionnel_ArgoCD_HA_GitOps.docx`
