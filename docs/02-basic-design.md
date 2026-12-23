# 基本設計書 (Basic Design Specification / Design Básico do Sistema)

## 1. 画面一覧 / Screen List / Lista de Telas

### SCR-01: 模擬ログイン画面 / Mock Login Screen / Tela de Login Simulado

* **Path**: `/login`
* 🇯🇵 顧客ロール（Client）と管理者ロール（Manager）をワンタップで切り替えるための模擬認証・セッション確認画面。
* 🇺🇸 Mock authentication screen to toggle between Client and Manager/Stylist roles with a single tap.
* 🇧🇷 Tela de autenticação simulada para alternar entre os perfis de Cliente e Gestor/Estilista com um clique.

---

### SCR-02: ホーム＆メニュー・スタイリスト選択画面 / Home &amp; Service/Stylist Selection / Home &amp; Seleção de Serviços e Estilistas

* **Path**: `/`
* 🇯🇵 5名のスタイリスト一覧（指名なし含む）および施術メニュー（カット、カラー、トリートメント等）を選択し、所要時間と合計金額をリアルタイム計算する画面。
* 🇺🇸 Displays 5 stylists (including "No Preference") and services (Cut, Color, Treatment, etc.), calculating total price and duration in real time.
* 🇧🇷 Exibição dos 5 estilistas (incluindo a opção "Sem preferência") e cardápio de serviços, com cálculo em tempo real do valor total e tempo estimado.

---

### SCR-03: 空き時間カレンダー選択画面 / Time Slot Selection Calendar / Calendário de Grade de Horários Livres

* **Path**: `/booking/calendar`
* 🇯🇵 選択されたスタイリストの勤務時間・休憩・既存予約を検証し、施術合計所要時間を満たす空き時間スロットのみを算出・表示・選択する画面。
* 🇺🇸 Validates stylist schedule, breaks, and existing bookings to calculate, render, and select available time slots based on total service duration.
* 🇧🇷 Algoritmo que valida a agenda, pausa de almoço e reservas existentes do estilista escolhido para calcular, exibir e permitir a seleção apenas de janelas de tempo disponíveis.

---

### SCR-04: 顧客情報入力＆決済選択画面 / Checkout &amp; Validation / Checkout e Formulário de Dados

* **Path**: `/booking/checkout`
* 🇯🇵 顧客情報（氏名、電話番号 090-XXXX-XXXX、メール、アレルギー・備考）の Zod バリデーション入力と決済方法（現地払い/模擬カード）の選択画面。
* 🇺🇸 Customer info form with Zod validation (Name, Phone 090-XXXX-XXXX, Email, Notes/Allergies) and payment method selection (on-site / mock credit card).
* 🇧🇷 Formulário de dados do cliente com validação rigorosa via Zod (Nome, Telefone 090-XXXX-XXXX, E-mail, Observações/Alergias) e seleção da forma de pagamento.

---

### SCR-05: 予約完了画面 / Booking Confirmation / Confirmação de Reserva

* **Path**: `/booking/confirmation`
* 🇯🇵 発行された予約ID、日時、担当スタイリスト、合計金額、予約内容の確認チケットを表示する画面（データは LocalStorage に保存）。
* 🇺🇸 Displays booking confirmation ticket with Booking ID, date/time, stylist, total price, and summary (persisted in LocalStorage).
* 🇧🇷 Exibição do ticket de confirmação contendo ID da reserva, data/hora, profissional escolhido, resumo dos serviços e valor total (dados salvos no LocalStorage).

---

### SCR-06: 予約照会・キャンセル・利用履歴画面 / Booking Lookup, Cancellation &amp; Visit History / Consulta, Cancelamento e Histórico de Visitas

* **Path**: `/booking/lookup`
* 🇯🇵 タブ切り替え（Tabs）により、予約IDまたは電話番号での「今後の予約確認・キャンセル処理」と「過去のご利用履歴閲覧（日時・担当者・メニュー・金額）」を同一画面で提供。
* 🇺🇸 Uses UI Tabs to provide both upcoming booking confirmation/cancellation and past service history (dates, stylists, services, total amounts) via Booking ID or Phone Number lookup on a single screen.
* 🇧🇷 Utiliza abas (Tabs) para permitir tanto a consulta/cancelamento de reservas futuras quanto a visualização do histórico de visitas anteriores através do ID ou telefone.

---

### SCR-07: 管理者ダッシュボード画面 / Manager Dashboard / Dashboard do Gestor

* **Path**: `/admin/dashboard`
* 🇯🇵 5名のスタイリスト別予約状況を時間軸マトリクス（5列）で一覧表示。予約ステータス変更、特定時間帯のブロック（休憩・公休設定）、顧客カルテ（来店回数・アレルギーメモ）の管理画面。
* 🇺🇸 Displays a matrix schedule grid for all 5 stylists side-by-side. Manages booking status, manual time-slot blocking (breaks/holidays), and client profile notes (visit count, allergies).
* 🇧🇷 Painel com grade de horários dos 5 estilistas em colunas lado a lado. Permite alterar status de reservas, bloquear horários manuais (folgas/pausas) e visualizar/editar fichas de clientes.

---

## 2. 画面遷移図 / Screen Transition Diagram / Diagrama de Fluxo de Navegação

```
[SCR-01: Login / 模擬ログイン]
   │
   ├──► (顧客 / Client Role)
   │       │
   │       ├──► [SCR-02: Home / メニュー選択] ──► [SCR-03: カレンダー] ──► [SCR-04: Checkout] ──► [SCR-05: 予約完了]
   │       │
   │       └──► [SCR-06: 予約照会・キャンセル・利用履歴 / Lookup &amp; History (Tabs)]
   │
   └──► (管理者 / Manager Role)
           │
           └──► [SCR-07: 管理者ダッシュボード / Admin Dashboard]
```
