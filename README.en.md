<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,55:2563eb,100:5fa9cf&height=150&section=header&text=done-flow&fontSize=44&fontColor=ffffff&fontAlignY=40&desc=Offline-First%20Mobile%20Task%20Manager&descSize=16&descAlignY=64" width="100%" alt="done-flow Banner" />
</div>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/🇧🇷_Português-Ler_em_Português-1f2937?style=for-the-badge" alt="Ler em Português" /></a>
  <a href="./README.en.md"><img src="https://img.shields.io/badge/🇺🇸_English-Active-2563eb?style=for-the-badge" alt="English (Active)" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
  <img src="https://img.shields.io/badge/Expo_SDK_53-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo SDK 53" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="Expo SQLite" />
  <img src="https://img.shields.io/badge/React_Navigation-6B52AE?style=flat-square&logo=react&logoColor=white" alt="React Navigation" />
</p>

<p align="center">
  <img src="./assets/images/DoneFlow.png" width="120" alt="Done Flow Logo" />
</p>

---

## 📌 About the Project

**done-flow** is an **offline-first** mobile **task manager with custom categories and a visual calendar**, built with **React Native**, **Expo (SDK 53)**, **TypeScript**, and **SQLite** (`expo-sqlite`).

All data is stored locally on-device with support for **soft deletes**, **trash/history restoration**, and a **multi-period calendar** color-coded by task category.

---

## ✨ Features

### 📝 Task Management (`RegisterTaskScreen`)
- **Full CRUD:** create, edit (via modal), and mark tasks as completed with checkboxes.
- **Categorization:** assign custom categories using a searchable dropdown.
- **Date Ranges:** pick **start** and **end dates** with an interactive calendar modal.
- **Local Audit Timestamps:** automatically tracks creation, edit, and restore timestamps.
- **Trash / History:** safe soft deletion, one-tap restore, and permanent deletion.

### 📅 Calendar & Agenda (`ListScreen`)
- **Expandable calendar** (`ExpandableCalendar`) localized in `pt-br`.
- **Multi-period marking (`multi-period`):** highlights task date spans using each task's **category color**.
- **Agenda list (`AgendaList`):** groups scheduled tasks by day.

### 🎨 Custom Categories (`ConfigScreen`)
- Create, edit, and delete categories with an **8-color preset picker**.
- Dedicated **Deleted Categories History** tab supporting restore and permanent delete.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Mobile Framework** | React Native `0.79` + Expo `~53.0` + TypeScript `~5.8` |
| **Navigation** | `@react-navigation/native`, `@react-navigation/bottom-tabs`, `@react-navigation/native-stack` |
| **Local Persistence** | `expo-sqlite` (WAL mode, `tasks.db` & `categories.db` with automatic schema migrations) |
| **Calendar & UI** | `react-native-calendars`, `react-native-element-dropdown`, `expo-checkbox`, `@expo/vector-icons` |
| **Testing** | `jest` + `jest-expo` |

---

## 📂 Project Structure

```text
done-flow/
├── App.tsx                             # App entry point, SafeAreaProvider & theme
├── app.json                            # Expo configuration (icon, splash, plugins)
├── assets/
│   └── images/DoneFlow.png             # App icon & splash artwork
├── database/
│   └── database.tsx                    # SQLite layer (CRUD, soft delete, restore & migrations)
├── navigation/
│   ├── index.tsx                       # BottomTabNavigator (Tasks, Calendar, Settings)
│   └── LinkingConfiguration.ts         # Deep linking setup
├── screens/
│   ├── RegisterTaskScreen/             # Tasks screen + edit modal + history
│   ├── ListScreen/                     # Expandable calendar + AgendaList
│   ├── ConfigScreen/                   # Category CRUD with color picker + history
│   └── TemplateScreen/                 # Reusable internal tab template
├── components/                         # Themed components (light/dark) & tests
├── hooks/                              # Resource caching & color scheme hooks
└── constants/                          # Theme color palette
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v18+) and **npm** or **Yarn**
- **Expo Go** on a physical device (Android/iOS) or a configured emulator

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Lucas-Baumann/done-flow.git
cd done-flow

# 2. Install dependencies
npm install
# or: yarn

# 3. Start Expo
npm start
# or: yarn start
```

Scan the QR Code with **Expo Go** or press `a` to launch on an Android emulator.

---

## 👨‍💻 Author

Built by **[Lucas Baumann](https://github.com/Lucas-Baumann)** · [LinkedIn](https://www.linkedin.com/in/lucas-baumann1/)
