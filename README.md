# 💚 HealthFlow · Front-end

> **Suivi de santé et de bien-être, avec un calcul nutritionnel assisté par IA.**
> Interface web de HealthFlow, développée avec Angular.

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/badge/API-Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

[Objectif](#-objectif) · [Fonctionnalités](#-fonctionnalités) · [Architecture](#-architecture) · [Technologies](#-technologies-utilisées) · [Installation](#-installation) · [Équipe](#-équipe)

---

## 🎯 Objectif

Aider chacun à **suivre sa santé et son bien-être** : saisir ses repas, connaître instantanément leur valeur nutritionnelle, et échanger avec des professionnels (nutritionnistes et coachs sportifs).

---

## ✨ Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| 🥗 **Calcul nutritionnel par IA** | On saisit un plat et sa quantité ; l'IA retourne les calories, les protéines et les autres valeurs nutritionnelles |
| 📊 **Suivi santé et bien-être** | Suivi de son état de santé au quotidien |
| 🧑‍⚕️ **Nutritionnistes** | Communication directe avec des nutritionnistes |
| 🏋️ **Coachs sportifs** | Communication directe avec des coachs sportifs |

---

## 🧩 Architecture

```mermaid
flowchart LR
    A[Angular<br/>Interface web] -->|API REST| B[Spring Boot<br/>Back-end]
    B --> C[(PostgreSQL)]
```

Le back-end est dans un autre dépôt : **[HealthFlow_Final_back](https://github.com/samarouni-dev/HealthFlow_Final_back)**.

---

## 🛠️ Technologies utilisées

| Couche | Technologies |
|---|---|
| **Front-end** | Angular · TypeScript |
| **Back-end** | Spring Boot (dépôt séparé) |
| **Base de données** | PostgreSQL |
| **Intelligence artificielle** | Calcul nutritionnel intégré |

---

## 🚀 Installation

### Prérequis

- [Node.js](https://nodejs.org/) et [Angular CLI](https://angular.dev/tools/cli)
- Le back-end [HealthFlow_Final_back](https://github.com/samarouni-dev/HealthFlow_Final_back) lancé (voir son README)

### Lancer le front-end

```bash
git clone https://github.com/samarouni-dev/HealthFlow_Final_front.git
cd HealthFlow_Final_front
npm install
ng serve
```

L'application est disponible sur **http://localhost:4200**

---

## 👥 Équipe

- **Samar Ouni** · [@samarouni-dev](https://github.com/samarouni-dev)
- [@ghadabouassida](https://github.com/ghadabouassida)
- [@ghadaaloui11-blip](https://github.com/ghadaaloui11-blip)
- [@ccj5vpxsnx-create](https://github.com/ccj5vpxsnx-create)

---

*Projet réalisé dans le cadre de nos études en Technologie de l'informatique · ISET Charguia*
