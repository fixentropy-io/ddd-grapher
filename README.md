# 🎨 DDD Grapher

> Générateur de diagrammes pour l'analyse Domain-Driven Design (DDD) - Partie du projet fixentropy-cli

`@fixentropy-io/ddd-grapher` est un module qui génère automatiquement des diagrammes de classes et de modèles C4 à partir de métadonnées DDD. Il transforme les représentations de votre architecture en diagrammes [Mermaid](https://mermaid.js.org/) élégants et interactifs.

## ✨ Fonctionnalités

- 📊 **Diagrammes de Classes DDD** : Génération automatique de diagrammes de classes avec les stéréotypes DDD (Aggregate, Entity, Value Object, etc.)
- 🏗️ **Modèle C4** : Support pour les diagrammes C4 (en développement)
- 🔄 **Visualisation des Dépendances** : Affichage clair des relations entre les composants DDD
- 📦 **Namespaces Automatiques** : Regroupement intelligent par packages
- 🎯 **Format Mermaid** : Sortie en Markdown avec syntaxe Mermaid pour une intégration facile

## 📦 Installation

```bash
bun install @fixentropy-io/ddd-grapher
```

## 🚀 Utilisation

### Import et Configuration

```typescript
import dddGrapher from '@fixentropy-io/ddd-grapher';

// Le module expose un namespace 'ddd' avec tous les graphes disponibles
console.log(dddGrapher.namespace); // 'ddd'
console.log(dddGrapher.graphs); // Array des générateurs de graphes
```

### Génération d'un Diagramme de Classes

```typescript
import type { Dragee } from '@fixentropy-io/type/common';

const dragees: Dragee[] = [
    {
        name: "io.fixentropy.rules.relation.DrageeOne",
        profile: "ddd/aggregate",
        depends_on: {
            "io.fixentropy.rules.relation.DrageeTwo": ["field", "constructor", "method_param"],
            "io.fixentropy.rules.relation.DrageeThree": ["constructor", "method_param"]
        }
    },
    {
        name: "io.fixentropy.rules.relation.DrageeTwo",
        profile: "ddd/entity",
        depends_on: {}
    },
    {
        name: "io.fixentropy.rules.anotherPackage.DrageeThree",
        profile: "ddd/value_object",
        depends_on: {}
    }
];

const classDiagramGraph = dddGrapher.graphs.find(g => g.id === 'ddd/class-diagram');
const diagram = classDiagramGraph.handler(dragees);

console.log(diagram);
```

### Résultat

Le code ci-dessus génère un diagramme Mermaid :

```mermaid
classDiagram
    namespace io-fixentropy-rules-relation {
        class DrageeOne {
            <<ddd/aggregate>>
        }
        class DrageeTwo {
            <<ddd/entity>>
        }
    }
    DrageeOne --> DrageeTwo : field, constructor, method_param
    DrageeOne --> DrageeThree : constructor, method_param

    namespace io-fixentropy-rules-anotherPackage {
        class DrageeThree {
            <<ddd/value_object>>
        }
    }
```

## 📋 Structure des Dragees

Un "dragee" représente un composant de votre architecture DDD :

```typescript
interface Dragee {
    name: string;          // Nom complet qualifié (ex: "io.fixentropy.MyAggregate")
    profile: string;       // Profil DDD (ex: "ddd/aggregate", "ddd/entity", "ddd/value_object")
    depends_on: {          // Dépendances vers d'autres composants
        [className: string]: string[];  // Types de dépendances: field, constructor, method_param, etc.
    };
}
```

## 🛠️ Développement

### Prérequis

- [Bun](https://bun.sh/) v1.3.4
- TypeScript 5.5.0+

### Installation des dépendances

```bash
bun install
```

### Scripts disponibles

| Script | Description |
|--------|-------------|
| `bun test` | Lance les tests unitaires |
| `bun test --watch` | Lance les tests en mode watch |
| `bun run format` | Formate le code avec Biome |
| `bun run lint` | Vérifie le code avec Biome |
| `bun run lint:fix` | Corrige automatiquement les problèmes de lint |
| `bun run check` | Vérifie le formatage et le lint |
| `bun run check:fix` | Corrige le formatage et le lint |
| `bun typedoc` | Génère la documentation TypeDoc |

La documentation sera générée dans le répertoire [docs/](docs/).

## 📚 Graphes Disponibles

| ID | Label | Statut | Description |
|----|-------|--------|-------------|
| `ddd/class-diagram` | Class Diagram | ✅ Disponible | Génère des diagrammes de classes UML avec stéréotypes DDD |
| `ddd/c4-model` | C4 Model | 🚧 En développement | Génération de diagrammes C4 (à venir) |

## 🏗️ Structure du Projet

```
ddd-grapher/
├── src/
│   └── graphs/
│       ├── ddd-c4-model.graph.ts        # Générateur C4 (TODO)
│       └── ddd-class-diagram.graph.ts   # Générateur de diagrammes de classes
├── test/
│   ├── sample/                          # Exemples de dragees
│   ├── expected/                        # Résultats attendus
│   └── ddd-class-diagram.graph.spec.ts  # Tests
├── index.ts                             # Point d'entrée du module
└── package.json
```

## 🔗 Dépendances

- `@fixentropy-io/type` : Types communs pour l'écosystème fixentropy

## 🤝 Contribution

Les contributions sont les bienvenues ! Ce projet fait partie de l'écosystème [fixentropy-cli](https://github.com/fixentropy).

## 📄 Licence

MIT

---

Fait avec ❤️ pour l'analyse DDD