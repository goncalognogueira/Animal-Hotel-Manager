# Animal Hotel Manager

A university project developed for an Object-Oriented Programming course at Instituto Superior Técnico (2024). This Java-based management system simulates a veterinary hotel housing animals across multiple habitats, managed by veterinarians and keepers, featuring dynamic satisfaction calculations, seasonal tree behaviour, and persistent state management.

---

## Overview

| | |
|---|---|
| **Context** | Academic project — Object-Oriented Programming, IST 2024 |
| **Team** | 2 developers |
| **Language** | Java 11 |
| **Architecture** | Object-oriented design with design patterns |

---

## Key Features

- **Multi-entity domain model** — Animals, employees (veterinarians & keepers), habitats, vaccines, and trees, all with rich relationships and constraints
- **Dynamic satisfaction system** — Real-time satisfaction scores for animals and employees based on population density, workload, habitat conditions, and species compatibility
- **Seasonal tree behaviour** — Deciduous and evergreen trees with 4-season life cycles affecting maintenance effort and keeper satisfaction
- **Vaccination & health tracking** — Species-appropriate vaccine administration with damage mechanics and health history per animal
- **Persistent state** — Save/load application state via Java serialization; import initial data from text files
- **Text-based UI** — Menu-driven interface using the custom `po-uilib` framework

---

## Design Patterns

**Strategy** — Satisfaction calculations for animals, veterinarians, and keepers are injected via interfaces, making algorithms swappable without modifying entity classes.

**State** — Seasons and tree types are modelled as state machines. Each tree type (deciduous/evergreen) has four season-specific states, cleanly separating seasonal behaviour from tree logic.

**Open/Closed Principle** — New employee types, tree behaviours, or impact types can be added by extending base classes without touching existing code.

---

## Satisfaction Formulas

```
Animal        = 20 + 3×same_species - 2×other_species + area/population + habitat_adequacy
Veterinarian  = 20 - Σ(population(species) / vets_per_species)
Keeper        = 300 - Σ(habitat_work / keepers_per_habitat)
```

---

## Project Structure

```
animal-hotel-manager/
├── hva-core/         # Core domain logic (animals, employees, habitats, trees, seasons)
├── hva-app/          # UI layer — menus and commands
└── Makefile          # Build configuration
```

---

## Setup & Usage

### Prerequisites
- Java 11+
- Make (optional)

### Build & Run

```bash
# Build
make

# Run interactively
java -cp .:po-uilib.jar:bin hva.app.App

# Run with initial data
java -Dimport=test.import -cp .:po-uilib.jar:bin hva.app.App
```

---

## Contact

**Gonçalo Nogueira** — [github.com/goncalognogueira](https://github.com/goncalognogueira)

*Developed as part of the Object-Oriented Programming course at Instituto Superior Técnico, 2024.*
