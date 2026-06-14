# Calculator App Fullstack 🧮

Application web fullstack de calcul mathématique — API REST Spring Boot + interface React.

---

## 🛠 Stack technique

| Côté | Technologies |
|------|-------------|
| **Backend** | Java · Spring Boot · REST API |
| **Frontend** | React · JavaScript · HTML/CSS |
| **Outils** | Maven · npm · Git |

---

## ✨ Fonctionnalités

- ➕ Addition
- ➖ Soustraction
- ✖️ Multiplication
- ➗ Division
- √ Racine carrée
- ^ Puissance
- % Pourcentage

---

## 📁 Structure du projet

```
calculator_app_fullstack/
├── backend/          # API REST Spring Boot
│   ├── src/
│   └── pom.xml
├── frontend/         # Interface React
│   ├── src/
│   └── package.json
└── README.md
```

---

## 🚀 Lancer le projet

### Prérequis

- Java 17+
- Node.js 18+ & npm
- Maven

### 1. Backend (Spring Boot)

```bash
cd backend
./mvnw spring-boot:run
```

L'API démarre sur **http://localhost:8080**

### 2. Frontend (React)

```bash
cd frontend
npm install
npm start
```

L'interface démarre sur **http://localhost:3000**

---

## 🔌 Endpoints API

| Méthode | Endpoint | Paramètres | Description |
|---------|----------|------------|-------------|
| `GET` | `/add` | `a`, `b` | Addition |
| `GET` | `/subtract` | `a`, `b` | Soustraction |
| `GET` | `/multiply` | `a`, `b` | Multiplication |
| `GET` | `/divide` | `a`, `b` | Division |
| `GET` | `/squareRoot` | `a` | Racine carrée |
| `GET` | `/power` | `a`, `b` | Puissance (a^b) |
| `GET` | `/percentage` | `a` | Pourcentage |

### Exemple d'appel

```
GET http://localhost:8080/add?a=10&b=5
→ 15.0

GET http://localhost:8080/squareRoot?a=16
→ 4.0

GET http://localhost:8080/power?a=2&b=8
→ 256.0
```

---

## 👤 Auteur

**Amal** — [GitHub](https://github.com/amalbld) · [LinkedIn](https://www.linkedin.com/in/amal-boulaaid-a976ba1b9/)
