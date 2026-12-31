---
description: Types de demandes de livraison de transport et champs libres associés.
---

# Livraison - Types & champs libres

**Chemin :** Paramétrage › Track › Demandes › Livraisons - Types & champs libres

Les types (ou « services ») distinguent vos flux de livraison. Ils apparaissent dans la partie **Service** du formulaire de demande de transport.

### 1. Créer les champs libres

Dans l'encadré **Champs libres**, cliquez sur **Modifier**, puis sur la ligne **+** :

| Colonne                       | Description                                                            |
| ----------------------------- | ---------------------------------------------------------------------- |
| **Libellé\***                 | Nom du champ (unique dans l'application).                              |
| **Typage\***                  | Texte, Nombre, Oui/Non, Date, Date et heure, Liste ou Liste multiple.  |
| **Éléments**                  | Valeurs de la liste, séparées par des « ; » (Liste et Liste multiple). |
| **Nb caractères (Min / Max)** | Longueur minimale et maximale autorisée.                               |
| **Valeur par défaut**         | Valeur pré-remplie à la création.                                      |

### 2. Paramétrer les types

Cliquez sur un type ou sur **Ajouter un type**, puis sur **Modifier** :

* **Libellé\*** : nom du type, visible partout dans l'application ;
* **Description** ;
* **Logo\*** : icône qui permet de reconnaître le type d'un coup d'œil ;
* **Destinataire(s) email de retard** : une ou plusieurs adresses email (saisie libre, validée avec Entrée), destinataires des alertes de retard des demandes de ce type. Les adresses sont vérifiées à l'enregistrement et le champ peut rester vide ;
* **Email au demandeur** : case à cocher qui indique que le demandeur doit aussi recevoir l'email d'alerte de retard.

Dans **Champs pour ce type**, ajoutez les champs libres avec **+** et cochez _Affiché / Obligatoire_ à la création et à la modification. Cliquez sur **Enregistrer**.

{% hint style="warning" %}
Un type utilisé sur des demandes ne peut pas être supprimé. Le typage d'un champ libre ne peut plus être modifié après création.
{% endhint %}
