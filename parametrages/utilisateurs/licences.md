---
description: Suivre les connexions web et nomade.
---

# Licences

**Chemin :** Paramétrage › Utilisateurs › Licences

La page indique le nombre de **licences actives** (connexions simultanées) et liste l'historique des sessions :

| Colonne                                         | Description                                             |
| ----------------------------------------------- | ------------------------------------------------------- |
| **Nom utilisateur**                             | Utilisateur connecté.                                   |
| **Type de connexion**                           | Session web ou nomade.                                  |
| **Date de connexion** / **Date de déconnexion** | Début et fin de la session (vide si elle est en cours). |
| **Identifiant de la session**                   | Référence technique.                                    |

**Exporter au format CSV** exporte l'historique.

## Durée de conservation

Conformément au RGPD, les logs de connexion (historique des sessions) sont conservés **moins d'un an** : une tâche planifiée s'exécute chaque jour à 3h du matin et supprime définitivement ceux datant de plus de 1 an − 1 jour. Les connexions plus anciennes ne sont donc plus prises en compte sur cette page.

{% hint style="info" %}
Le rôle doit avoir le droit **Afficher les licences** (voir [Rôles](roles/)).
{% endhint %}
