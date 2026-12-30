# Projets sélectionnés

Cette page complète le README principal avec une lecture plus détaillée de mes projets publics et de certaines réalisations professionnelles anonymisées.

L’objectif est de montrer un profil capable de faire le pont entre :

- le **développement full-stack métier** ;
- la **conception produit de bout en bout** ;
- le **C++ moderne orienté Linux, réseau, performance et systèmes industriels** ;
- les environnements sensibles où la confidentialité, la traçabilité et la maintenabilité comptent vraiment.

---

## Lecture rapide — Guillaume Lemonnier, développeur logiciel à Caen

| Projet | Catégorie | Pourquoi le regarder |
|---|---|---|
| [Cap RH+](./CAP_RH_PLUS.md) | Projet professionnel | Projet d’entreprise réalisé end-to-end : besoin métier, UI, backend, imports, exports, mails, tests, documentation et production. |
| [cpp-space-telemetry-ground-station](https://github.com/P-Pix/cpp-space-telemetry-ground-station) | C++ / télémétrie | Station sol simulée : TCP/UDP, trames binaires, CRC, multithreading, replay et monitoring. |
| [cpp-linux-hardware-bus-driver-simulator](https://github.com/P-Pix/cpp-linux-hardware-bus-driver-simulator) | C++ / simulation matérielle | Driver utilisateur C++20, transport abstrait, protocole binaire et périphérique Python simulé. |
| [cpp-embedded-device-driver-simulator](https://github.com/P-Pix/cpp-embedded-device-driver-simulator) | C++ / driver simulé | Abstraction driver communiquant avec un périphérique simulé : timeouts, retries, mocks, protocole binaire. |
| [cpp-high-performance-binary-log-recorder](https://github.com/P-Pix/cpp-high-performance-binary-log-recorder) | C++ / performance | Boîte noire logicielle : queue producteur/consommateur, writer binaire, export, benchmark, tests de corruption. |
| [cpp-mission-control-protocol-server](https://github.com/P-Pix/cpp-mission-control-protocol-server) | C++ / réseau | Serveur TCP multi-clients avec protocole commande/contrôle, auth, client CLI et monitoring HTTP. |
| [ScanGUI](https://github.com/P-Pix/ScanGUI) | C++ desktop | Reprise et modernisation d’un projet C++ desktop avec CMake, API locale et PostgreSQL. |
| [Core-CHU](https://github.com/P-Pix/Core-CHU) | Architecture santé | Prototype de plateforme hospitalière modulaire avec sécurité, RBAC, API et modules métier. |
| [ChatLegalGPT](https://github.com/P-Pix/ChatLegalGPT) | IA générative | Assistant expérimental spécialisé dans le droit français. |
| [Copilote IA médical](https://github.com/P-Pix/Copilote-IA-de-compr-hension-et-r-daction-de-comptes-rendus-m-dicaux) | IA santé | Application full-stack d’aide à la compréhension et à la rédaction de comptes rendus médicaux. |
| [Modern Paint Local](https://github.com/P-Pix/Modern_paint_local) | Outil local | Application frontend-only de manipulation d’images sans serveur. |

---

## Axe 1 — C++ / Linux / systèmes industriels

Ces dépôts sont récents et construits pour montrer une progression claire sur le C++ moderne, Linux, les sockets, les protocoles, la performance, les tests et les outils CLI.

### cpp-space-telemetry-ground-station

**Stack :** C++20, CMake, sockets TCP/UDP, multithreading, CRC, CLI, tests CTest.

Mini station sol qui reçoit, décode, vérifie et rejoue des trames de télémétrie simulées venant d’un satellite ou d’un équipement spatial.

**Ce que le projet démontre :**

- protocole de trame binaire ;
- validation CRC ;
- sockets TCP/UDP ;
- pipeline de traitement multithreadé ;
- mode replay ;
- logs et exports ;
- tests du parser et des erreurs de trame.

[Voir le dépôt](https://github.com/P-Pix/cpp-space-telemetry-ground-station) · [Étude de cas et vidéo](https://p-pix.github.io/src/html/projet-telemetrie.html) · [Démonstration interactive C++ / WebAssembly](https://p-pix.github.io/demos/index.html?demo=telemetry)

### cpp-linux-hardware-bus-driver-simulator

**Stack :** C++20, Linux, sockets Unix, Python, CMake et CTest.

Driver en espace utilisateur et périphérique simulé. La couche de transport abstraite permet de tester le codec binaire, les réponses, les délais et les reprises sans matériel physique. Le dépôt ne contient pas de pilote noyau ni d'implémentation réelle d'un bus UART, SPI ou I2C.

[Voir le dépôt](https://github.com/P-Pix/cpp-linux-hardware-bus-driver-simulator)

### cpp-embedded-device-driver-simulator

**Stack :** C++20, CMake, Unix sockets, Python simulator, mocks, CTest.

Projet de simulation hardware : un périphérique embarqué simulé répond à des commandes binaires et une couche C++ expose une API propre de type driver.

**Ce que le projet démontre :**

- abstraction de périphérique ;
- protocole commande/réponse ;
- réponses binaires ;
- timeouts et retries ;
- erreurs de communication contrôlées ;
- mock transport pour tester la couche driver ;
- lien avec une culture embarquée / hardware.

[Voir le dépôt](https://github.com/P-Pix/cpp-embedded-device-driver-simulator)

### cpp-high-performance-binary-log-recorder

**Stack :** C++20, CMake, std::jthread, std::mutex, std::condition_variable, std::atomic, format binaire, benchmark.

Boîte noire logicielle qui reçoit des événements techniques depuis plusieurs producteurs, les centralise dans une queue thread-safe et les écrit dans un format binaire performant.

**Ce que le projet démontre :**

- architecture producteur/consommateur ;
- writer asynchrone ;
- format binaire versionné ;
- export CSV/JSON ;
- benchmark de débit ;
- tests de cohérence et de corruption ;
- réflexion performance et robustesse.

[Voir le dépôt](https://github.com/P-Pix/cpp-high-performance-binary-log-recorder)

### cpp-mission-control-protocol-server

**Stack :** C++20, CMake, TCP sockets, parser texte, auth token, CLI client, monitoring HTTP.

Serveur C++ multi-clients exposant un protocole simple de commande/contrôle : connexion, authentification, statut, streaming, changement de mode et ping.

**Ce que le projet démontre :**

- serveur TCP multi-clients ;
- parsing de commandes ;
- état serveur thread-safe ;
- authentification simple ;
- client CLI ;
- streaming d’événements ;
- endpoint HTTP de monitoring ;
- tests du parser et des scénarios métier.

[Voir le dépôt](https://github.com/P-Pix/cpp-mission-control-protocol-server)

### ScanGUI

**Stack :** C++, GTKmm, CMake, serveur HTTP local C++, PostgreSQL, Doxygen.

ScanGUI est un projet C++ desktop repris et modernisé : architecture en couches, API locale, indexation PostgreSQL et documentation technique.

**Ce que le projet démontre :**

- développement desktop natif ;
- C++ orienté application ;
- architecture en couches ;
- serveur HTTP minimal en C++ ;
- manipulation du système de fichiers ;
- PostgreSQL ;
- reprise et refactorisation d’un ancien code.

[Voir le dépôt](https://github.com/P-Pix/ScanGUI)

---

## Axe 2 — Projet professionnel end-to-end

### Cap RH+

**Stack :** JavaScript, HTML/CSS, Node.js, Express, Excel/CSV, JSON runtime, XLSX, nodemailer, tests Node.js.

Cap RH+ est le projet le plus important pour comprendre ma capacité à livrer un logiciel complet. Le logiciel a été développé pour répondre à un besoin RH interne en environnement public / santé.

Le projet est présenté publiquement sous forme d’étude de cas anonymisée. Le code complet et les données ne sont pas publiés afin de respecter la confidentialité des informations RH et des paramètres internes.

**Ce que le projet démontre :**

- recueil et compréhension du besoin ;
- conception fonctionnelle ;
- UI/UX adaptée à des utilisateurs non techniques ;
- backend Express ;
- pipeline de transformation Excel/CSV/JSON ;
- droits, sessions et validations ;
- exports XLSX ;
- automatisation de mails ;
- tests, documentation et accompagnement utilisateur ;
- autonomie de la conception à la production.

[Lire l’étude de cas Cap RH+](./CAP_RH_PLUS.md)

---

## Axe 3 — Santé, data, IA et architecture applicative

### Core-CHU

**Stack :** Python, FastAPI, TypeScript, PostgreSQL, Docker.

Prototype de plateforme hospitalière modulaire. Le projet explore une architecture logicielle pensée pour des environnements sensibles : modules métier, sécurité, RBAC, séparation des responsabilités, documentation, qualité de code et évolutivité.

[Voir le dépôt Core-CHU](https://github.com/P-Pix/Core-CHU)

### Copilote IA médical

**Stack :** Python, React, NLP.

Application d’aide à la compréhension et à la rédaction de comptes rendus médicaux. Le projet combine interface utilisateur, traitement automatique du langage et structuration d’informations spécialisées.

[Voir le dépôt](https://github.com/P-Pix/Copilote-IA-de-compr-hension-et-r-daction-de-comptes-rendus-m-dicaux)

### ChatLegalGPT

**Stack :** Python, IA générative, interface web.

Assistant expérimental spécialisé dans le question/réponse sur le droit français.

[Voir le dépôt ChatLegalGPT](https://github.com/P-Pix/ChatLegalGPT)

### meta-descripteur-dataset-graphs

**Stack :** Python, graphes, data science.

Projet autour de la caractérisation de datasets de graphes à l’aide de méta-descripteurs. Il s’inscrit dans mon parcours IA/data et mes travaux autour de l’explicabilité.

[Voir le dépôt](https://github.com/P-Pix/meta-descripteur-dataset-graphs)

---

## Axe 4 — Outils frontend et prototypes utiles

### Modern Paint Local

**Stack :** HTML, CSS, JavaScript.

Outil frontend-only de manipulation d’images locales, conçu pour fonctionner sans backend.

[Voir le dépôt Modern Paint Local](https://github.com/P-Pix/Modern_paint_local)

---

## Comment lire mon GitHub

Tous mes dépôts n’ont pas le même niveau de maturité. Certains sont des prototypes, d’autres des projets d’apprentissage ou des expérimentations. Les projets à regarder en priorité sont :

1. **Cap RH+** pour la capacité end-to-end professionnelle ;
2. **cpp-space-telemetry-ground-station** pour le C++ réseau/télémétrie ;
3. **cpp-embedded-device-driver-simulator** pour l’approche driver / hardware simulé ;
4. **cpp-high-performance-binary-log-recorder** pour la performance et la concurrence ;
5. **cpp-mission-control-protocol-server** pour le protocole serveur / client ;
6. **ScanGUI** pour le C++ desktop et la modernisation d’un code existant ;
7. **Core-CHU** pour l’architecture santé et les environnements sensibles.

---

## Reading guide for recruiters

This profile is intentionally positioned on two complementary tracks:

1. **End-to-end full-stack delivery** — requirements, mockups, architecture, data model, implementation, tests, documentation and user support.
2. **C++ / Linux / systems progression** — sockets, binary protocols, CRC, multithreading, replay tools, CLI applications, simulated drivers and performance-oriented tooling.

The objective is not to present isolated demos, but to show the ability to understand a domain, design the right technical abstraction and deliver a maintainable piece of software.

