# TP 2 – Encapsulation et Composition en Python

## Description

Ce TP a pour objectif de mettre en pratique les concepts fondamentaux de la programmation orientée objet (POO) en Python, notamment l'encapsulation et la composition entre classes.

## Exercice 1 : Encapsulation

### Objectifs
- Utiliser les attributs protégés et privés.
- Appliquer les propriétés avec `@property`.
- Valider les données avant les opérations.
- Empêcher la modification directe des attributs privés.
- Comprendre la séparation entre interface publique et données internes.

### Classe : `CompteBancaire`

**Attributs :**
- `_titulaire` : attribut protégé.
- `__solde` : attribut privé.

**Méthodes :**
- `deposer(montant)` : déposer de l'argent.
- `retirer(montant)` : retirer de l'argent.
- `solde` : propriété permettant de consulter le solde.
- `__str__()` : afficher les informations du compte.

### Extensions
- Ajouter un historique des opérations.
- Créer une classe `CompteEpargne`.
- Ajouter une méthode `calculer_interet()`.

## Exercice 2 : Composition

### Objectifs
- Comprendre l'association entre classes.
- Utiliser la composition en Python.
- Créer une relation « A un » entre deux classes.
- Manipuler des objets à l'intérieur d'une autre classe.

### Classes

**1. CompteBancaire**

- `__solde` : attribut privé.
- `deposer(montant)` : déposer de l'argent.
- `retirer(montant)` : retirer de l'argent.
- `get_solde()` : consulter le solde.

**2. Client**

- `nom` : nom du client.
- `compte` : instance de la classe `CompteBancaire`.
- `afficher()` : afficher le nom du client et le solde de son compte.

### Extensions
- Ajouter un identifiant unique pour chaque compte.
- Associer plusieurs comptes à un même client.
- Générer un relevé des opérations avec horodatage.

## Technologies utilisées

- Python 3
- Programmation orientée objet (POO)
- Encapsulation
- Composition
- Classes et objets
- Méthodes et propriétés

## Auteur

ELBAZZOUNI Youssef

## TP

TP 2 – Encapsulation et Composition
