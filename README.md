# 美容室予約・顧客管理システム (Hair Salon Booking &amp; Management System)

> **Single-Store Booking &amp; Customer Management Web Application**
> _Built with Next.js 15/16 (App Router), TypeScript, Tailwind CSS, Shadcn UI, Zustand, Zod, and Vitest._

![Build Passing](https://img.shields.io/badge/build-passing-brightgreen)
![Test Coverage](https://img.shields.io/badge/coverage-80%25-brightgreen)
![TypeScript Strict](https://img.shields.io/badge/typescript-strict-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 概要 / Overview / Visão Geral

- 🇯🇵 本システムは、東京に位置する単一の美容室（スタイリスト5名在籍）を対象とした、完全Webベースの予約および顧客管理システムである。リアルタイムな空き時間算出アルゴリズム、直感的なチェックアウトフロー、およびスタイリスト別のスケジュールマトリクスダッシュボードを提供する。
- 🇺🇸 A modern hair salon booking and customer management system designed for a single store in Tokyo with 5 stylists. Features real-time availability calculation, intuitive checkout flow, and a manager schedule matrix dashboard.
- 🇧🇷 Sistema moderno de agendamento e gestão de clientes para um salão de beleza em Tóquio com 5 estilistas. Inclui cálculo de disponibilidade em tempo real, fluxo intuitivo de checkout e dashboard administrativo em matriz por profissional.

---

## ドキュメント / Documentation / Documentação Técnica

- 📑 [要件定義書 / Requirements Specification](docs/01-requirements.md)
- 📑 [基本設計書 / Basic Design Specification](docs/02-basic-design.md)
- 📑 [詳細設計書 / Detailed Design Specification](docs/03-detailed-design.md)

---

## 担当工程 / Phases Covered

| 工程 / Phase / Etapa             |   担当 / Status    | 詳細 / Details                                                                                               |
| :------------------------------- | :----------------: | :----------------------------------------------------------------------------------------------------------- |
| **要件定義 (Requirements)**      | ✅ 完全対応 (100%) | 機能・非機能要件の策定、ユースケース定義 / Functional &amp; Non-functional specs                             |
| **基本設計 (Basic Design)**      | ✅ 完全対応 (100%) | 画面一覧(7画面)および画面遷移図の設計 / 7-screen mapping &amp; flow diagram                                  |
| **詳細設計 (Detailed Design)**   | ✅ 完全対応 (100%) | App Router構成、Zod Schema、Zustand Store、テスト仕様書 / Folder structure, Schemas, Stores &amp; Test Specs |
| **実装 (Implementation)**        | ✅ 完全対応 (100%) | フロントエンド構築、状態管理、バリデーション / Frontend UI, State management &amp; Form validation           |
| **単体・結合テスト (Testing)**   | ✅ 完全対応 (100%) | Vitest + React Testing Library による自動テスト (Coverage >= 80%)                                            |
| **CI/CD・デプロイ (Deployment)** | ✅ 完全対応 (100%) | GitHub Actions (Automated QA), Vercel &amp; Cloudflare                                                       |

---

## アーキテクチャ &amp; コーディング規約 / Architecture &amp; Conventions

### 1. Server vs. Client Components 方針

- 🇯🇵 **Server Components (デフォルト)**: 静的なコンポーネントおよび初期モックデータの取得処理に優先使用（SEO・パフォーマンス最適化）。
- 🇺🇸 **Server Components (Default)**: Preferred for static components and initial data fetching (SEO &amp; performance optimization).
- 🇧🇷 **Server Components (Padrão)**: Preferencial para componentes estáticos e busca inicial de dados (otimização de SEO e performance).

- 🇯🇵 **Client Components (`'use client'`)**: インタラクティブな状態操作が必要な箇所（カレンダー選択、Zustand 状態参照、Zod フォームバリデーション）に限定して使用。
- 🇺🇸 **Client Components (`'use client'`)**: Restricted to interactive logic (calendar selection, Zustand state, Zod validation).
- 🇧🇷 **Client Components (`'use client'`)**: Restrito a interações com estado (seleção de calendário, Zustand e validação Zod).

### 2. 状態管理 (State Management)

- 🇯🇵 **Zustand**: グローバルな予約状態および模擬認証（Client / Manager ロール切り替え）を軽量かつ宣言的に管理。LocalStorage への自動永続化を適用。
- 🇺🇸 **Zustand**: Lightweight global state management for booking flows and role switching (Client / Manager), persisted in LocalStorage.
- 🇧🇷 **Zustand**: Gerenciamento leve de estado global para agendamento e troca de perfis (Cliente / Gestor), com persistência no LocalStorage.

### 3. バリデーション (Validation)

- 🇯🇵 **Zod + React Hook Form**: 顧客入力情報（日本の携帯電話番号フォーマット `090-XXXX-XXXX` 等）の厳格なリアルタイム型検証。
- 🇺🇸 **Zod + React Hook Form**: Strict real-time validation for customer input (Japanese mobile format `090-XXXX-XXXX`, etc.).
- 🇧🇷 **Zod + React Hook Form**: Validação rigorosa em tempo real dos dados do cliente (formato de celular japonês `090-XXXX-XXXX`, etc.).

### 4. コミット規約 (Commit Conventions - Conventional Commits)

- `feat:` 新機能の追加 / Add new feature
- `fix:` バグ修正 / Fix bug
- `docs:` ドキュメントの変更 / Documentation changes
- `test:` テストコードの追加・修正 / Add or update tests
- `refactor:` リファクタリング / Refactoring
- **Husky &amp; lint-staged**: Git commit / push 時に ESLint、Prettier、および Vitest テストを自動実行し、品質基準を満たさないコードのコミットを防止。

---

## 開発環境のセットアップ / Getting Started

### 1. リポジトリのクローン (Clone Repository)

```bash
git clone https://github.com/ichavesbr/salon-booking-app.git
cd salon-booking-app
```

### 2. パッケージのインストール (Install Dependencies)

```bash
npm install
```

### 3. 開発サーバーの起動 (Run Development Server)

```bash
npm run dev
```

ブラウザで [http://localhost:3000](https://www.google.com/url?sa=E&q=http%3A%2F%2Flocalhost%3A3000) を開いて確認してください。

### 4. テストの実行 (Run Automated Tests)

```bash
# 単体・結合テストの実行
npm run test

# カバレッジレポートの生成
npm run test:coverage
```

### 5. ビルドチェック (Build Check)

```bash
npm run build
```

---

## 📄 ライセンス / License

MIT License.
