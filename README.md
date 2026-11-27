<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,55:2563eb,100:5fa9cf&height=150&section=header&text=done-flow&fontSize=44&fontColor=ffffff&fontAlignY=40&desc=Gerenciador%20de%20Tarefas%20Mobile%20Offline-First&descSize=16&descAlignY=64" width="100%" alt="done-flow Banner" />
</div>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/🇧🇷_Português-Ativo-2563eb?style=for-the-badge" alt="Português (Ativo)" /></a>
  <a href="./README.en.md"><img src="https://img.shields.io/badge/🇺🇸_English-Read_in_English-1f2937?style=for-the-badge" alt="Read in English" /></a>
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

## 📌 Sobre o Projeto

**done-flow** é um aplicativo mobile **offline-first** de **gerenciamento de tarefas com categorias personalizadas e agenda visual**, desenvolvido com **React Native**, **Expo (SDK 53)**, **TypeScript** e **SQLite** (`expo-sqlite`).

Todos os dados são armazenados localmente no dispositivo com suporte a **soft delete**, **restauração de itens** (lixeira/histórico) e **calendário multi-período** colorido de acordo com a categoria de cada tarefa.

---

## ✨ Funcionalidades

### 📝 Gestão de Tarefas (`RegisterTaskScreen`)
- **CRUD completo:** criar, editar (via modal) e marcar tarefas como concluídas com checkbox.
- **Categorização:** associação de tarefas a categorias personalizadas através de dropdown com busca.
- **Período / Prazo:** seleção de **data de início** e **data de fim** com calendário interativo.
- **Auditoria local:** registro automático de datas de criação, edição e restauração.
- **Lixeira / Histórico:** exclusão segura (*soft delete*), restauração em 1 toque e exclusão permanente.

### 📅 Calendário & Agenda (`ListScreen`)
- **Calendário expansível** (`ExpandableCalendar`) localizado em **Português (`pt-br`)**.
- **Marcação multi-período (`multi-period`):** destaca os intervalos das tarefas usando a **cor da categoria** associada.
- **Lista de agenda (`AgendaList`):** exibe as tarefas agrupadas por dia.

### 🎨 Categorias Personalizadas (`ConfigScreen`)
- Criação, edição e remoção de categorias com **seletor de 8 cores**.
- Aba dedicada de **Histórico de categorias deletadas**, permitindo restaurar ou apagar definitivamente.

---

## 🛠️ Tecnologias & Bibliotecas

| Camada | Tecnologia |
| :--- | :--- |
| **Framework Mobile** | React Native `0.79` + Expo `~53.0` + TypeScript `~5.8` |
| **Navegação** | `@react-navigation/native`, `@react-navigation/bottom-tabs`, `@react-navigation/native-stack` |
| **Banco de Dados Local** | `expo-sqlite` (modo WAL, bancos `tasks.db` e `categories.db` com migrações automáticas) |
| **Calendário & UI** | `react-native-calendars`, `react-native-element-dropdown`, `expo-checkbox`, `@expo/vector-icons` |
| **Testes** | `jest` + `jest-expo` |

---

## 📂 Estrutura do Projeto

```text
done-flow/
├── App.tsx                             # Entrada do app, SafeAreaProvider e tema
├── app.json                            # Configuração Expo (ícone, splash, plugins)
├── assets/
│   └── images/DoneFlow.png             # Ícone e splash do aplicativo
├── database/
│   └── database.tsx                    # Camada SQLite (CRUD, soft delete, restauração e migrações)
├── navigation/
│   ├── index.tsx                       # BottomTabNavigator (Tarefas, Calendário, Configurações)
│   └── LinkingConfiguration.ts         # Deep linking
├── screens/
│   ├── RegisterTaskScreen/             # Tela de tarefas + modal de edição + histórico
│   ├── ListScreen/                     # Calendário expansível + AgendaList em pt-br
│   ├── ConfigScreen/                   # CRUD de categorias com paleta de cores + histórico
│   └── TemplateScreen/                 # Template reutilizável com abas internas
├── components/                         # Componentes temáticos (light/dark) e testes
├── hooks/                              # Hooks de fontes/recursos e esquema de cores
└── constants/                          # Paleta de cores do tema
```

---

## 🚀 Como Rodar Localmente

### Pré-requisitos
- **Node.js** (v18+) e **npm** ou **Yarn**
- App **Expo Go** no celular (Android/iOS) ou emulador configurado

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/Lucas-Baumann/done-flow.git
cd done-flow

# 2. Instale as dependências
npm install
# ou: yarn

# 3. Inicie o servidor Expo
npm start
# ou: yarn start
```

Escaneie o QR Code no **Expo Go** ou pressione `a` para abrir no emulador Android.

---

## 👨‍💻 Autor

Desenvolvido por **[Lucas Baumann](https://github.com/Lucas-Baumann)** · [LinkedIn](https://www.linkedin.com/in/lucas-baumann1/)
