# REPONSES.md

## TP Jour 1 — Pipeline Énergie & Météo avec Docker
**Nom :** Louis  
**Projet :** `energie_meteo_dag`

---

## Q1 — Docker Executor

Le fichier `docker-compose.yaml` du TP utilise `LocalExecutor` pour exécuter les tâches Airflow en local :contentReference[oaicite:1]{index=1}

### LocalExecutor
`LocalExecutor` exécute les tâches en parallèle sur la même machine que le scheduler Airflow.  
Il convient très bien à un environnement de développement, de test ou de formation, car il est simple à mettre en place et ne nécessite pas d’infrastructure distribuée.

**Avantages :**
- simple à configurer
- adapté aux petits pipelines
- pratique en local avec Docker

**Limites :**
- dépend des ressources d’une seule machine
- peu scalable
- pas adapté à une forte volumétrie ou à beaucoup de DAGs simultanés

### CeleryExecutor
`CeleryExecutor` distribue les tâches Airflow sur plusieurs workers, en passant par un broker de messages comme Redis ou RabbitMQ.

**Avantages :**
- exécution distribuée sur plusieurs machines
- meilleure scalabilité
- bon choix pour une plateforme de production classique

**Limites :**
- mise en place plus complexe
- il faut gérer plusieurs services supplémentaires
- surveillance et maintenance plus importantes

### KubernetesExecutor
`KubernetesExecutor` exécute chaque tâche dans un pod Kubernetes distinct.

**Avantages :**
- très bonne scalabilité
- isolation forte entre les tâches
- très adapté au cloud et aux traitements variables

**Limites :**
- plus complexe à déployer et administrer
- nécessite un cluster Kubernetes
- coût d’exploitation plus élevé

### Quel choix pour RTE ?
Chez RTE, le choix dépend du contexte :

- **LocalExecutor** : adapté pour le développement, les tests internes, les démonstrations ou la formation
- **CeleryExecutor** : adapté à une production stable avec plusieurs workers et beaucoup de pipelines
- **KubernetesExecutor** : adapté à une production à grande échelle, en particulier si l’infrastructure est cloud-native ou si les besoins de calcul varient fortement

### Implications en scalabilité et ressources
- `LocalExecutor` consomme uniquement les ressources de la machine locale
- `CeleryExecutor` répartit la charge sur plusieurs serveurs
- `KubernetesExecutor` permet une montée en charge très flexible, avec un environnement isolé pour chaque tâche

En résumé, `LocalExecutor` est le plus simple mais le moins scalable, `CeleryExecutor` est un bon compromis pour la production, et `KubernetesExecutor` est le plus puissant mais aussi le plus complexe.

---

## Q2 — Volumes Docker et persistance des DAGs

Le TP utilise le mapping suivant dans `docker-compose.yaml` :

```yaml
- ./dags:/opt/airflow/dags