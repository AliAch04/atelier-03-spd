# Atelier 3 : Communiquer et se coordonner (Systèmes parallèles et distribués)

Ce dépôt contient l'implémentation et les réponses de l'**Atelier 3 : Communiquer et se coordonner** du cours de Systèmes parallèles et distribués (Pr. Abdelali Saidi).

## Équipe et répartition des tâches

| Membre | Pôle | Parties & Fichiers | Questions |
| :--- | :--- | :--- | :--- |
| **Ali ACHENAN** | API REST & Gestion du dépôt | Partie 1 (`billetexpress_local.py`), Partie 2 (`serveur.py`, `client_test.py`), Partie 6.A (`client_annulation.py`) | Q1–Q7, QF1–QF2 |
| **Ishak LAMRINI** | Coordination (Temps & Élection) | Partie 3 (`lamport.py`), Partie 4 (`bully.py`), Partie 6.B (`anneau.py`) | Q8–Q14, QF3–QF4 |
| **Abdelaziz LAHDER** | Réplication, Quorums & Synthèse | Partie 5 (`quorums.py`), Partie 6.C (`final_quorums.py`), compilation de `REPONSES.md` | Q15–Q19, QF5–QF6 |

---

## Structure du projet

```text
atelier-03-spd/
├── README.md
├── requirements.txt
├── .gitignore
├── REPONSES.md
├── partie1_local/
│   └── billetexpress_local.py
├── partie2_rest/
│   ├── serveur.py
│   ├── client_test.py
│   └── client_annulation.py
├── partie3_4_coordination/
│   ├── lamport.py
│   ├── bully.py
│   └── anneau.py
└── partie5_replication/
    ├── quorums.py
    └── final_quorums.py
