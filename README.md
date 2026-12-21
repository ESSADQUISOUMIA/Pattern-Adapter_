# Adapter Design Pattern — Java

## Présentation du projet

Ce projet met en œuvre le **Adapter Design Pattern (Patron Adaptateur)** en Java, un patron de conception structurel (*Structural Design Pattern*).

Le patron Adapter permet de faire collaborer deux interfaces incompatibles en introduisant une classe intermédiaire appelée **Adapter**.

Son rôle est de convertir l'interface d'une classe existante en une interface attendue par un autre composant, sans modifier directement le code source de la classe adaptée.

Cette approche facilite l'intégration de composants existants et favorise la réutilisation du code.

## Objectifs pédagogiques

Ce projet vise à comprendre et à mettre en pratique les concepts suivants :

- Comprendre le fonctionnement du patron Adapter.
- Résoudre les problèmes d'incompatibilité entre interfaces.
- Faciliter l'intégration de composants développés indépendamment.
- Réutiliser des classes existantes sans modifier leur implémentation.
- Maîtriser les concepts de composition et de délégation.
- Appliquer les principes de conception orientée objet.
- Améliorer la flexibilité et la maintenabilité du code.

## Principe de fonctionnement

Le patron Adapter repose sur trois composants principaux :

| Composant | Responsabilité |
|---|---|
| Target | Définit l'interface attendue par le client. |
| Adaptee | Représente la classe existante dont l'interface est incompatible avec celle attendue. |
| Adapter | Assure la conversion entre l'interface Target et l'interface Adaptee. |

### Architecture du patron

```text
             Client
                |
                v
             Target
                ^
                |
             Adapter
                |
                v
             Adaptee
```

### Fonctionnement

1. Le client effectue un appel en utilisant l'interface Target.
2. L'Adapter reçoit cet appel.
3. Il traduit la requête vers l'interface de l'Adaptee.
4. L'Adaptee exécute l'opération demandée.
5. Le résultat est retourné au client à travers l'Adapter.

Le client peut ainsi utiliser une classe existante sans connaître les particularités de son interface d'origine.

## Types d'implémentation

Le patron Adapter peut être implémenté selon deux approches principales :

**1. Object Adapter (Adaptateur par composition)**

L'adaptateur contient une référence vers l'objet à adapter et délègue les opérations à celui-ci.

Cette approche utilise la composition et offre davantage de flexibilité.

**2. Class Adapter (Adaptateur par héritage)**

L'adaptateur hérite de la classe à adapter et implémente l'interface cible.

Cette approche dépend des possibilités d'héritage du langage utilisé.

## Avantages du Adapter Pattern

- **Compatibilité :** permet de faire collaborer des interfaces incompatibles.
- **Réutilisabilité :** facilite l'intégration de classes existantes.
- **Flexibilité :** évite de modifier directement le code des composants adaptés.
- **Maintenabilité :** sépare la logique de conversion de la logique métier.
- **Extensibilité :** facilite l'intégration de nouvelles implémentations.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Java 21 | Langage de programmation |
| Apache Maven | Gestion des dépendances et compilation |
| IntelliJ IDEA | Environnement de développement |

## Structure du projet

```text
Pattern-Adapter_/
│
├── src/
│   └── main/
│       └── java/
│           └── ...
│
├── pom.xml
├── .gitignore
└── README.md
```

## Installation et exécution

### Prérequis

- JDK 21 ou version compatible.
- Apache Maven.
- IntelliJ IDEA ou un IDE compatible avec Java.

### 1. Cloner le dépôt

```bash
git clone https://github.com/ESSADQUISOUMIA/Pattern-Adapter_.git
```

### 2. Accéder au projet

```bash
cd Pattern-Adapter_
```

### 3. Compiler le projet

```bash
mvn clean compile
```

### 4. Générer le package

```bash
mvn clean package
```

### 5. Exécuter le projet

Ouvrir le projet dans IntelliJ IDEA, puis exécuter la classe principale contenant la méthode `main()`.

## Concepts clés à retenir

Le Adapter Pattern est particulièrement utile lorsqu'on souhaite intégrer un composant existant dans une nouvelle architecture sans modifier son interface d'origine.

Il agit comme un intermédiaire qui traduit les appels entre deux interfaces incompatibles.

Ce patron favorise ainsi la réutilisation des composants, réduit le couplage et facilite l'intégration de systèmes hétérogènes.

## Auteur

**Soumia ESSADQUI**

GitHub : [ESSADQUISOUMIA](https://github.com/ESSADQUISOUMIA)

---

*Projet Java réalisé dans le cadre de l'apprentissage des patrons de conception (Design Patterns).* 
