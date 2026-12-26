# 要件定義書 (Requirements Specification / Definição de Requisitos)

## 1. システム概要 / System Overview / Visão Geral do Sistema

- 🇯🇵 本システムは、東京に位置する単一の美容室（スタイリスト5名在籍）を対象とした、完全Webベースの予約および顧客管理システムである。顧客がスムーズに日時・スタイリスト・施術メニューを選択・予約できる機能に加え、店舗管理者がスタイリスト別のスケジュールマトリクスを閲覧・管理できる機能を提供する。
- 🇺🇸 A web-based booking and customer management system designed for a single hair salon in Tokyo with 5 stylists. It enables clients to select date, time, stylist, and services smoothly, while providing store managers with a multi-column schedule matrix to manage appointments and client profiles.
- 🇧🇷 Sistema web de agendamento e gestão de clientes para um salão de beleza em Tóquio com 5 estilistas. Permite ao cliente agendar data, hora, profissional e serviços, além de fornecer ao gestor uma matriz de agendamentos para administrar a agenda e o histórico dos clientes.

---

## 2. 機能要件 / Functional Requirements / Requisitos Funcionais

### REQ-01: スタイリスト＆施術メニュー選択 (Stylist & Service Selection)

- 🇯🇵 5名のスタイリスト（指名なし含む）および複数の施術メニュー（カット、カラー、トリートメント等）の選択機能。合計所要時間および合計金額をリアルタイムで自動計算する。
- 🇺🇸 Select from 5 stylists (including "No Preference") and multiple services (Cut, Color, Treatment, etc.), with real-time automatic calculation of total duration and price.
- 🇧🇷 Seleção entre 5 estilistas (incluindo "Sem preferência") e múltiplos serviços, com cálculo automático em tempo real do tempo total e do valor.

### REQ-02: リアルタイム空き時間算出アルゴリズム (Real-Time Availability Calculation)

- 🇯🇵 スタイリストの勤務時間（10:00〜19:00）、休憩時間（13:00〜14:00）、および既存予約との重複を検証し、施術合計所要時間を満たす連続した空きスロットのみを自動抽出・表示する。
- 🇺🇸 Validates stylist working hours (10:00-19:00), lunch break (13:00-14:00), and existing bookings to extract and display only available time slots matching the total service duration.
- 🇧🇷 Algoritmo que valida horário de expediente (10h-19h), pausa de almoço (13h-14h) e reservas ativas para calcular e exibir apenas janelas de tempo livres suficientes para a duração total dos serviços.

### REQ-03: 厳格な顧客情報入力＆バリデーション (Form Validation with Zod)

- 🇯🇵 Zod を使用したリアルタイム入力検証。氏名（2文字以上）、日本の携帯電話番号形式（`090-XXXX-XXXX` / `080-` / `070-`）、メールアドレス、アレルギー・要望メモの入力チェックを行う。
- 🇺🇸 Strict input validation using Zod for Customer Name (min 2 chars), Japanese mobile phone format (`090-XXXX-XXXX` / `080-` / `070-`), Email, and Allergies/Notes.
- 🇧🇷 Validação rigorosa em tempo real com Zod para Nome (mín. 2 letras), Telefone no formato japonês (`090-XXXX-XXXX` / `080-` / `070-`), E-mail e Observações/Alergias.

### REQ-04: 予約完了＆確認チケット発行 (Booking Confirmation & Ticket Generation)

- 🇯🇵 予約完了時に一意の予約IDを発行し、予約内容（日時、スタイリスト名、メニュー、金額）を含む確認チケット画面を表示する。データは LocalStorage に保存される。
- 🇺🇸 Generates a unique Booking ID upon completion and renders a ticket confirmation screen with details (date/time, stylist, services, price). Data is persisted in LocalStorage.
- 🇧🇷 Gera um ID único de agendamento e exibe o ticket de confirmação (data/hora, profissional, serviços e valor total). Dados são salvos no LocalStorage.

### REQ-05: 予約照会・キャンセル・過去の利用履歴閲覧 (Lookup, Cancellation & Visit History)

- 🇯🇵 予約IDまたは電話番号の入力により、今後の予約の確認・キャンセル処理、および過去のご利用履歴（過去の施術日・担当スタイリスト・金額）をタブ切り替え（Tabs）で閲覧可能とする。
- 🇺🇸 Lookup by Booking ID or Phone Number to view/cancel upcoming bookings and browse past visit history (past dates, stylists, services, amounts) using UI Tabs on a single screen.
- 🇧🇷 Consulta por ID ou Telefone em tela única com Abas (Tabs) para visualizar/cancelar reservas futuras e consultar o histórico de visitas anteriores.

### REQ-06: 管理者スケジュールマトリクスダッシュボード (Manager Matrix Dashboard)

- 🇯🇵 5名のスタイリストの予約状況を時間軸マトリクス（5列）で一覧表示。予約ステータス変更（確定/完了/キャンセル）、手動時間ブロック（公休/休憩）、および顧客カルテ参照機能を提供する。
- 🇺🇸 5-column side-by-side schedule matrix for all stylists. Features booking status updates (Confirmed/Completed/Cancelled), manual slot blocking (breaks/off-days), and client profile history.
- 🇧🇷 Painel em matriz com 5 colunas (uma para cada estilista). Permite alterar status da reserva, bloquear horários manuais (pausas/folgas) e consultar a ficha de histórico do cliente.

---

## 3. 非機能要件 / Non-Functional Requirements / Requisitos Não-Funcionais

### NFR-01: 技術スタック & アーキテクチャ (Tech Stack & Architecture)

- 🇯🇵 Next.js 15/16 (App Router / React 19)、TypeScript (Strict Mode)、Tailwind CSS、Shadcn UI、Zustand (状態管理)、Zod (スキーマ検証)、Vitest (単体・結合テスト)。
- 🇺🇸 Next.js 15/16 (App Router / React 19), TypeScript (Strict Mode), Tailwind CSS, Shadcn UI, Zustand (State Management), Zod (Schema Validation), Vitest (Testing).
- 🇧🇷 Next.js 15/16 (App Router / React 19), TypeScript (Modo Estrito), Tailwind CSS, Shadcn UI, Zustand, Zod e Vitest.

### NFR-02: パフォーマンス & UX (Performance & User Experience)

- 🇯🇵 Lighthouse Performance スコア 90 以上。モバイルファーストなレスポンシブデザインおよび Shadcn UI によるアクセシブルなコンポーネント構成。
- 🇺🇸 Lighthouse Performance score >= 90. Mobile-first responsive layout and accessible UI components powered by Shadcn UI.
- 🇧🇷 Pontuação Lighthouse Performance >= 90. Layout responsivo Mobile-First e componentes acessíveis com Shadcn UI.

### NFR-03: 品質保証 & テスト自動化 (Quality Assurance & Automated Testing)

- 🇯🇵 Vitest および React Testing Library による空きスロット計算ロジック、Zod スキーマ、および主要UIコンポーネントの自動テスト。テストカバレッジ 80% 以上を維持。
- 🇺🇸 Automated testing of availability algorithms, Zod schemas, and key UI components via Vitest & React Testing Library with >= 80% test coverage.
- 🇧🇷 Testes automatizados do algoritmo de horários vagos, schemas Zod e componentes de UI com Vitest e React Testing Library (cobertura >= 80%).

### NFR-04: CI/CD & コード品質 (CI/CD & Code Quality)

- 🇯🇵 GitHub Actions による Pull Request 時の自動ビルド・テスト検証。Husky + lint-staged による Commit 前の ESLint / Prettier 検証。
- 🇺🇸 GitHub Actions automated build/test pipeline on Pull Requests. Pre-commit hooks via Husky & lint-staged enforcing ESLint and Prettier rules.
- 🇧🇷 Pipeline automatizado no GitHub Actions para build/testes em PRs. Git hooks pré-commit com Husky & lint-staged aplicando regras de ESLint e Prettier.
