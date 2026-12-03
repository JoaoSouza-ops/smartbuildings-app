# 🏢 SmartBuildings App — Gestão & Monitoramento de Acesso Facial

![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-SDK_54-000020?style=for-the-badge&logo=expo&logoColor=white)
![React](https://img.shields.io/badge/React-19.1-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![License: MIT](https://img.shields.io/badge/License-MIT-00E5C0?style=for-the-badge)

Aplicativo **Web e Mobile** (Android, iOS e Web) do ecossistema **SmartBuildings** (ExpoTech), desenvolvido em **React Native + Expo + TypeScript** para operar o sistema universitário de controle de acesso por reconhecimento facial em conjunto com o backend [**acesso-facial**](https://github.com/JoaoSouza-ops/acesso-facial).

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Arquitetura e Integração](#-arquitetura-e-integração)
- [Funcionalidades e Telas](#-funcionalidades-e-telas)
- [Demonstração](#-demonstração)
- [Stack Tecnológica](#-stack-tecnológica)
- [Contrato de Integração com a API](#-contrato-de-integração-com-a-api)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Executar](#-como-executar)
- [Licença](#-licença)

---

## 🎯 Visão Geral

O **SmartBuildings App** centraliza a operação administrativa e de segurança das catracas inteligentes equipadas com **ESP32-CAM**:

- **Cadastro biométrico de alunos** com captura via câmera ou galeria e tratamento de erros padronizado (**RFC 7807 / `ProblemDetails`**).
- **Monitoramento de saúde dos terminais de borda** com detecção automática de status `ONLINE` / `OFFLINE` (baseado no último ping).
- **Gestão de exceções de acesso (Overrides RBAC)** para liberar ou bloquear matrículas pontualmente por bloco institucional.
- **Painel de segurança em tempo real via WebSocket** com contadores instantâneos, distância biométrica (`L2`) e motivos de decisão do motor RBAC.

> 🔗 **Repositório do Backend & IA:** [JoaoSouza-ops/acesso-facial](https://github.com/JoaoSouza-ops/acesso-facial)

---

## 🏗️ Arquitetura e Integração

```mermaid
flowchart LR
    subgraph App["SmartBuildings App (Expo SDK 54 • Web & Mobile)"]
        T1["👤 Cadastro\nEnrollScreen.tsx"]
        T2["📡 Dispositivos\nDevicesScreen.tsx"]
        T3["🔑 Overrides\nOverridesScreen.tsx"]
        T4["🛡️ Segurança\nSecurityFeedScreen.tsx"]
    end

    subgraph Backend["Backend acesso-facial (FastAPI + pgvector)"]
        REST_ENROLL["POST /api/v1/access/enroll\nmultipart/form-data + Idempotency-Key"]
        REST_DEV["GET / POST /api/v1/admin/devices\nX-API-Key-Admin"]
        REST_OVR["GET / POST / DELETE /api/v1/admin/overrides\nX-API-Key-Admin + Idempotency-Key"]
        WS["WebSocket /ws/feed\nBroadcast de eventos em tempo real"]
    end

    EDGE["ESP32-CAM / Catracas\nPOST /api/v1/access/verify"]

    T1 --> REST_ENROLL
    T2 <--> REST_DEV
    T3 <--> REST_OVR
    EDGE --> Backend
    WS --> T4
```

---

## ✨ Funcionalidades e Telas

O aplicativo utiliza navegação por abas inferiores (`@react-navigation/bottom-tabs`) com interface _Dark UI_:

| Aba                 | Tela                     | Principais Recursos                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| :------------------ | :----------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **👤 Cadastro**     | `EnrollScreen.tsx`       | Captura de foto via câmera ou galeria (`expo-image-picker`, recorte `1:1`), envio `multipart/form-data` compatível com Mobile (`file://`) e Web (`Blob`), seleção de vínculo (`GRADUACAO`, `POS_GRADUACAO`, `PROFESSOR`, `FUNCIONARIO`) e turno (`MANHA`, `TARDE`, `NOITE`, `INTEGRAL`), `Idempotency-Key` (UUID v4) e **sistema próprio de Toast animado** mapeando códigos HTTP (`201`, `400`, `401`, `403`, `409`, `422`, `429` com `Retry-After`, `500` e `503`). |
| **📡 Dispositivos** | `DevicesScreen.tsx`      | Listagem paginada dos terminais de borda com _pull-to-refresh_, indicador automático `ONLINE` / `OFFLINE` (limite de 2 minutos desde `ultimo_ping`) e modal para registro de novos terminais por bloco (`SEDE`, `BLOCO_AULAS`, `LABORATORIO`, `BIBLIOTECA`).                                                                                                                                                                                                          |
| **🔑 Overrides**    | `OverridesScreen.tsx`    | Criação e revogação de regras individuais de exceção (`PERMITIR` / `BLOQUEAR`) com matrícula, bloco e justificativa, proteção via `Idempotency-Key` e alternância entre **Válidos Hoje** e **Histórico Antigo**.                                                                                                                                                                                                                                                      |
| **🛡️ Segurança**    | `SecurityFeedScreen.tsx` | Feed ao vivo via **WebSocket** com reconexão automática (5s), indicador de conexão (`AO VIVO`, `CONECTANDO`, `DESCONECTADO`, `ERRO`), contadores em tempo real (**Liberados**, **Bloqueados**, **Desconhecidos**), distância biométrica (`d=0.xxx`) e tradução amigável dos códigos RBAC (`ACESSO_OK`, `ROSTO_NAO_RECONHECIDO`, `FORA_DO_TURNO`, `FORA_DO_BLOCO`, `ACESSO_SUSPENSO`, `OVERRIDE_BLOQUEADO`, `SEM_VINCULO_ATIVO`).                                      |

---

## 📸 Demonstração

<!-- Substitua os arquivos abaixo por screenshots reais em docs/assets/ -->

|                Cadastro Biométrico                 |                  Terminais de Borda                   |
| :------------------------------------------------: | :---------------------------------------------------: |
| ![Cadastro Biométrico](./docs/assets/cadastro.png) | ![Terminais de Borda](./docs/assets/dispositivos.png) |

|      Exceções de Acesso (Overrides)       |              Fluxo de Acesso em Tempo Real              |
| :---------------------------------------: | :-----------------------------------------------------: |
| ![Overrides](./docs/assets/overrides.png) | ![Segurança em Tempo Real](./docs/assets/seguranca.png) |

---

## 🧰 Stack Tecnológica

- **Core:** React `19.1`, React Native `0.81`, TypeScript `5.9` (`strict: true`)
- **Plataforma:** Expo `~54.0` (_New Architecture_ habilitada) + `react-native-web`
- **Navegação:** `@react-navigation/native` & `@react-navigation/bottom-tabs` `v7`
- **Mídia:** `expo-image-picker` (Câmera e Galeria com suporte Web/Android/iOS)
- **Comunicação:** `fetch` REST (`multipart/form-data` & JSON), `WebSocket` nativo, contrato **RFC 7807 (`ProblemDetails`)** e cabeçalhos `Idempotency-Key`

---

## 🔌 Contrato de Integração com a API

| Método / Protocolo | Endpoint                         | Autenticação       | Uso                                                          |
| :----------------- | :------------------------------- | :----------------- | :----------------------------------------------------------- |
| `POST`             | `/api/v1/access/enroll`          | `X-API-Key-Enroll` | Cadastro de aluno + embedding facial (`multipart/form-data`) |
| `GET`              | `/api/v1/admin/devices`          | `X-API-Key-Admin`  | Listagem paginada de terminais de borda                      |
| `POST`             | `/api/v1/admin/devices`          | `X-API-Key-Admin`  | Registro de novo terminal por localização e bloco            |
| `GET`              | `/api/v1/admin/overrides`        | `X-API-Key-Admin`  | Consulta de exceções de acesso                               |
| `POST`             | `/api/v1/admin/overrides`        | `X-API-Key-Admin`  | Publicação de regra de exceção (`PERMITIR` / `BLOQUEAR`)     |
| `DELETE`           | `/api/v1/admin/overrides/{id}`   | `X-API-Key-Admin`  | Revogação de exceção de acesso                               |
| `WS`               | `/ws/feed?token={API_KEY_ADMIN}` | Query `token`      | Stream em tempo real das decisões de acesso nas catracas     |

---

## 📁 Estrutura do Projeto

```text
smartbuildings-app/
├── assets/                     # Ícones, favicon e splash screen do Expo
├── docs/
│   └── assets/                 # Screenshots da aplicação para documentação
├── screens/
│   ├── EnrollScreen.tsx        # Cadastro biométrico + Toast RFC 7807
│   ├── DevicesScreen.tsx       # Gestão e status ONLINE/OFFLINE dos terminais
│   ├── OverridesScreen.tsx     # Regras de exceção RBAC (hoje / histórico)
│   └── SecurityFeedScreen.tsx  # Feed de segurança em tempo real via WebSocket
├── App.tsx                     # Configuração do Bottom Tab Navigator
├── app.json                    # Manifesto Expo (Android, iOS, Web)
├── index.ts                    # Entry point Expo (registerRootComponent)
├── package.json
└── tsconfig.json
```

---

## 🚀 Como Executar

### Pré-requisitos

- **Node.js 18+** e **npm**
- Backend [**acesso-facial**](https://github.com/JoaoSouza-ops/acesso-facial) em execução na mesma rede (ou localmente)
- **Expo Go** no celular (opcional, para testar em Android/iOS) ou navegador moderno (para modo Web)

### 1. Clonar e instalar dependências

```bash
git clone https://github.com/JoaoSouza-ops/smartbuildings-app.git
cd smartbuildings-app
npm install
```

### 2. Configurar endereço do backend e chaves de API

Atualize as constantes `API_BASE`, `WS_URL`, `API_KEY_ENROLL` e `API_KEY_ADMIN` no topo dos arquivos em `screens/` para apontar para o IP/porta onde o backend `acesso-facial` está rodando:

- `screens/EnrollScreen.tsx` → `API_BASE`, `API_KEY_ENROLL`
- `screens/DevicesScreen.tsx` → `API_BASE`, `API_KEY_ADMIN`
- `screens/OverridesScreen.tsx` → `API_BASE`, `API_KEY_ADMIN`
- `screens/SecurityFeedScreen.tsx` → `WS_URL`, `API_KEY_ADMIN`

> 💡 **Dica de evolução:** centralizar essas constantes em um arquivo de configuração lendo variáveis `EXPO_PUBLIC_API_URL` e `EXPO_PUBLIC_API_KEY_*` via `.env`.

### 3. Iniciar o aplicativo

```bash
# Menu interativo do Expo (QR Code para Expo Go)
npm start

# Executar diretamente na Web
npm run web

# Executar no emulador/dispositivo Android ou iOS
npm run android
npm run ios
```

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

Desenvolvido por **[João V. Souza](https://github.com/JoaoSouza-ops)** · [LinkedIn](https://www.linkedin.com/in/joao-v-souza/)
