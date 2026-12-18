# Ordanis — Modular Collection Framework for Arma 3

This project is a collection framework for Arma 3, designed around the idea of providing users with a convenient and accessible modular system that allows them to build their own mod collections or jump into Quick Play without having to go through the hassle of searching for individual modifications.

Initially, the concept itself was met with some skepticism due to how straightforward the idea seemed. However, after realizing that, aside from A3R (which has not received an update since September 2026), there were virtually no fully developed collection systems built around a shared core with optional modules layered on top, the initiative to bring this concept to life emerged under the name **Ordanis**.

As mentioned above, the fundamental concept behind this framework is a system of pre-assembled collections (modules) that can be installed on top of a shared foundation — **Ordanis Core**.

Visually, the framework is intended to work as follows (illustrative example):

```mermaid
flowchart TB

    subgraph RESULT["FINAL CONFIGURATION"]
        direction TB
        R["CUSTOM MODPACK<br/>A Complete User-Defined Configuration"]
    end

    subgraph OPTIONAL["OPTIONAL EXTENSION LAYER"]
        direction LR
        X1["Custom Mods"]
        X2["Community Add-ons"]
        X3["Specialized Extensions"]
    end

    subgraph MODULAR["MODULAR COLLECTION LAYER"]
        direction LR
        A["Gameplay"]
        B["Weapons"]
        C["AI & Combat"]
        D["Vehicles"]
        E["Immersion"]
        F["Visuals"]
    end

    subgraph FOUNDATION["FOUNDATION LAYER"]
        CORE["CORE COLLECTION<br/>Shared Foundation · Common Dependencies<br/>Baseline Configuration · Essential Components"]
    end

    FOUNDATION --> MODULAR
    MODULAR --> OPTIONAL
    OPTIONAL --> RESULT

    FOUNDATION -.->|"Provides common requirements"| OPTIONAL
    MODULAR -.->|"Defines compatibility constraints"| RESULT

    classDef foundation fill:#174A72,stroke:#56A9E8,color:#fff,stroke-width:3px
    classDef modules fill:#185B48,stroke:#46B994,color:#fff
    classDef extensions fill:#624B25,stroke:#D7A94E,color:#fff
    classDef result fill:#42366D,stroke:#9C83E5,color:#fff,stroke-width:3px

    class CORE foundation
    class A,B,C,D,E,F modules
    class X1,X2,X3 extensions
    class R result
```

One of the framework's key requirements is cross-compatibility: modifications included in individual modular collections should remain compatible with other modular collections within the framework, as well as with the core itself. Naturally, perfect compatibility cannot always be guaranteed, as certain combinations of modules and their respective configurations may introduce conflicts.

---

## Ordanis Core

**Ordanis Core** serves as the foundation of the entire framework. Its primary purpose is to overhaul and expand Arma 3's vanilla systems across several key areas:

- **Gameplay** — refining and expanding the core gameplay experience.
- **Scenario Development** — extending scenario creation capabilities and introducing additional editors and tools through modifications.
- **Zeus** — expanding the capabilities and functionality of the Zeus Game Master interface.

## Supported Modding Directions

Ordanis is designed to accommodate the creation of custom modpacks across a wide range of gameplay styles and experiences, including:

- Vanilla+ improvements and overhauls.
- Semi-realistic modpacks.
- Milsim.
- Hardcore Milsim.
- Fun-oriented and casual gameplay.

At its core, Ordanis represents an extensive ecosystem of possible configurations and combinations. The number of ways users can build their own experiences by combining different modules is virtually limitless.

For example, a user might initially want nothing more than to enhance the vanilla Arma 3 experience. Later, they may decide to explore a World War II setting and simply add the corresponding modules, including the module featuring **IFA3** and its associated add-ons.

Users are never forced into rigid predefined configurations. They are free to assemble whatever experience they personally want. After all, having a broad range of possibilities without unnecessary restrictions is far better than being locked into one massive collection that requires hours upon hours of sorting through and removing modifications they don't actually need.

---

## Mod Library Organization & Discovery

Another important objective of Ordanis is to provide a convenient way of organizing mod libraries through modular collections.

This allows users to browse and discover modifications within specific categories, whether they are looking for something new, revisiting older releases, or searching for quality mods that may not be particularly popular and therefore rarely appear among the top results in the Steam Workshop.

This is especially relevant when it comes to **terrains**.

While there are already collections that attempt to gather all available terrain modifications into a single package without any geographical categorization, others do offer some degree of geographical organization but still fail to cover the full range of available maps.

Ordanis aims to address this by organizing terrain collections according to convenient geographical categories, complemented by intuitive visual navigation. Its goal is to bring together — or, at the very least, make a serious effort to consolidate — **ALL terrains available on the Arma 3 Workshop**.

---

## The Bigger Picture

**Arma 3 is the sandbox. Ordanis is the set of building blocks that lets players build their own castle — and spend countless hours exploring it.**
