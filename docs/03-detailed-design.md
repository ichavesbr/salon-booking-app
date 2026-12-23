# 詳細設計書 (Detailed Design Specification / Design Detalhado)

## 1. ディレクトリ構造 / Directory Structure / Estrutura de Pastas (Next.js 15/16 App Router)

```text
src/
├── app/
│   ├── (auth)/
│   │   └── login/
│   │       └── page.tsx              # SCR-01: 模擬ログイン (Mock Login)
│   ├── (customer)/
│   │   ├── page.tsx                  # SCR-02: ホーム・メニュー＆スタイリスト選択
│   │   └── booking/
│   │       ├── calendar/
│   │       │   └── page.tsx          # SCR-03: 空き時間カレンダー選択
│   │       ├── checkout/
│   │       │   └── page.tsx          # SCR-04: 顧客情報入力＆決済選択
│   │       ├── confirmation/
│   │       │   └── page.tsx          # SCR-05: 予約完了チケット
│   │       └── lookup/
│   │           └── page.tsx          # SCR-06: 予約照会・キャンセル・履歴 (Tabs)
│   ├── admin/
│   │   └── dashboard/
│   │       └── page.tsx              # SCR-07: 管理者マトリクスダッシュボード
│   ├── layout.tsx
│   └── globals.css
├── components/
│   ├── ui/                           # Shadcn UI (Button, Calendar, Dialog, Tabs, Card)
│   ├── booking/                      # 予約ドメインコンポーネント (StylistCard, ServiceList, TimeSlotGrid)
│   └── admin/                        # 管理者コンポーネント (ScheduleMatrix, ClientProfileModal)
├── lib/
│   ├── schemas/                      # Zod バリデーションスキーマ (bookingSchema, customerSchema)
│   ├── store/                        # Zustand ストア (useBookingStore, useAuthStore)
│   ├── utils/                        # 空きスロット計算ロジック＆日付ヘルパー (date-fns)
│   └── mock-data.ts                  # 初期モックデータ (5名スタイリスト, メニュー, 予約履歴)
└── types/                            # Zod から推論された TypeScript 型定義

```

---

## 2\. データ構造・Zod スキーマ &amp; 型定義 / Data Structure, Zod Schemas &amp; Types / Schemas e Tipos

### 2.1 スタイリスト・メニュー・顧客型定義 / Base Interfaces / Interfaces Base

* 🇯🇵
  * `Stylist`: スタイリスト情報（ID、氏名、役職、写真、勤務時間、休憩時間）。
  * `Service`: 施術メニュー（ID、施術名、所要時間(分)、価格(円)、カテゴリー）。
  * `CustomerInputSchema`: 氏名（必須2文字以上）、電話番号（正規表現 `^090-\d{4}-\d{4}$`）、メールアドレス、アレルギー・備考。
* 🇺🇸
  * `Stylist`: ID, name, role, avatar, working hours (start/end), break hours (start/end).
  * `Service`: ID, name, duration (minutes), price (JPY), category.
  * `CustomerInputSchema`: Name (min 2 chars), Phone (regex `^090-\d{4}-\d{4}$`), Email, Notes/Allergies.
* 🇧🇷
  * `Stylist`: ID, nome, cargo, foto, expediente (início/fim), horário de almoço (início/fim).
  * `Service`: ID, nome do serviço, duração em minutos, preço em ienes, categoria.
  * `CustomerInputSchema`: Nome (mín. 2 letras), Telefone (regex `^090-\d{4}-\d{4}$`), E-mail, Observações/Alergias.

---

### 2.2 予約オブジェクト構造 / Booking Schema / Schema da Reserva

* 🇯🇵
  * `Booking`: 予約ID（UUID/NanoID）、スタイリストID、施術メニューID配列、日付（`YYYY-MM-DD`）、開始時間（`HH:mm`）、終了時間（`HH:mm`）、合計時間、合計金額、顧客情報、ステータス（`CONFIRMED` | `COMPLETED` | `CANCELLED`）、決済方式（`ON_SITE` | `CREDIT_CARD`）。
* 🇺🇸
  * `Booking`: ID, stylistId, serviceIds[], date (`YYYY-MM-DD`), startTime (`HH:mm`), endTime (`HH:mm`), totalDuration, totalPrice, customerInfo, status (`CONFIRMED` | `COMPLETED` | `CANCELLED`), paymentMethod (`ON_SITE` | `CREDIT_CARD`).
* 🇧🇷
  * `Booking`: ID da reserva, ID do estilista, lista de IDs dos serviços, data (`YYYY-MM-DD`), hora início (`HH:mm`), hora fim (`HH:mm`), duração total, valor total, dados do cliente, status (`CONFIRMED` | `COMPLETED` | `CANCELLED`), forma de pagamento (`ON_SITE` | `CREDIT_CARD`).

---

## 3\. Zustand 状態管理設計 / Zustand State Management / Stores do Zustand

### 3.1 `useAuthStore` (認証・ロール管理ストア / Auth &amp; Role Store / Store de Autenticação)

* 🇯🇵
  * **State**: `currentRole` (`'CLIENT'` | `'MANAGER'`), `currentUser` (`User` | `null`).
  * **Actions**: `setRole(role)` (ロール切り替え), `logout()` (セッションリセット).
* 🇺🇸
  * **State**: `currentRole` (`'CLIENT'` | `'MANAGER'`), `currentUser` (`User` | `null`).
  * **Actions**: `setRole(role)` (switches active role), `logout()` (resets user session).
* 🇧🇷
  * **State**: `currentRole` (`'CLIENT'` | `'MANAGER'`), `currentUser` (`User` | `null`).
  * **Actions**: `setRole(role)` (alterna o perfil ativo), `logout()` (reseta a sessão).

---

### 3.2 `useBookingStore` (予約進行＆管理者管理ストア / Booking &amp; Admin Store / Store de Reservas e Gestão)

* 🇯🇵
  * **State**: `selectedStylistId` (`string` | `null`), `selectedServiceIds` (`string[]`), `selectedDate` (`string` | `null`), `selectedTimeSlot` (`string` | `null`), `bookings` (`Booking[]` \- LocalStorage保存).
  * **Getters / 計算ロジック**: `getTotalPrice()` (合計金額算出), `getTotalDuration()` (合計所要時間算出), `getAvailableSlots(stylistId, date, duration)` (勤務時間・休憩・既存予約を検証し空き枠のみ返却).
  * **Actions**: `selectStylist(id)`, `toggleService(id)`, `setDate(date)`, `setTimeSlot(time)`, `createBooking(customerData, paymentMethod)` (新規予約保存), `cancelBooking(bookingId)` (キャンセル処理), `updateBookingStatus(id, status)` (ステータス変更), `blockSlot(stylistId, date, time)` (管理者手動ブロック).
* 🇺🇸
  * **State**: `selectedStylistId` (`string` | `null`), `selectedServiceIds` (`string[]`), `selectedDate` (`string` | `null`), `selectedTimeSlot` (`string` | `null`), `bookings` (`Booking[]` \- persisted in LocalStorage).
  * **Getters / Logic**: `getTotalPrice()` (calculates total price), `getTotalDuration()` (calculates total duration), `getAvailableSlots(stylistId, date, duration)` (pure function filtering available time slots against breaks &amp; existing bookings).
  * **Actions**: `selectStylist(id)`, `toggleService(id)`, `setDate(date)`, `setTimeSlot(time)`, `createBooking(customerData, paymentMethod)` (creates new booking), `cancelBooking(bookingId)` (cancels booking), `updateBookingStatus(id, status)` (admin status update), `blockSlot(stylistId, date, time)` (admin time block).
* 🇧🇷
  * **State**: `selectedStylistId` (`string` | `null`), `selectedServiceIds` (`string[]`), `selectedDate` (`string` | `null`), `selectedTimeSlot` (`string` | `null`), `bookings` (`Booking[]` \- salvo no LocalStorage).
  * **Getters / Lógica**: `getTotalPrice()` (calcula valor total), `getTotalDuration()` (calcula tempo total), `getAvailableSlots(stylistId, date, duration)` (função pura que filtra horários vagos considerando almoço e reservas ativas).
  * **Actions**: `selectStylist(id)`, `toggleService(id)`, `setDate(date)`, `setTimeSlot(time)`, `createBooking(customerData, paymentMethod)` (cria reserva), `cancelBooking(bookingId)` (cancela reserva), `updateBookingStatus(id, status)` (gestor altera status), `blockSlot(stylistId, date, time)` (gestor bloqueia horário).

---

## 4\. テスト仕様書 / Test Specification / Plano de Testes (Vitest + RTL)

### 4.1 単体テスト / Unit Tests / Testes Unitários

* **1\. 空き時間算出アルゴリズム (** **utils/availability.test.ts** **)**:
  * 🇯🇵 勤務時間 10:00〜19:00、休憩 13:00〜14:00、既存予約（15:00〜16:00）が存在する場合、該当時間枠を除外した正しい空き時間スロットのみが生成されること。
  * 🇺🇸 Given 10:00-19:00 work hours, 13:00-14:00 lunch break, and an existing booking (15:00-16:00), verifies that only valid, non-overlapping time slots are returned.
  * 🇧🇷 Dado expediente 10h-19h, almoço 13h-14h e uma reserva existente (15h-16h), valida que apenas janelas de tempo livres e sem sobreposição são retornadas.
* **2\. Zod バリデーション (** **lib/schemas/booking.test.ts** **)**:
  * 🇯🇵 日本の携帯電話番号 `090-1234-5678` を正常にパスし、ハイフンなしや桁数不足の不正な電話番号を拒否すること。
  * 🇺🇸 Validates correct Japanese phone numbers (`090-1234-5678`) and rejects invalid inputs (missing hyphens or invalid lengths).
  * 🇧🇷 Valida números de telefone japoneses corretos (`090-1234-5678`) e rejeita entradas inválidas (sem hífen ou tamanho incorreto).
* **3\. Zustand ストア (** **lib/store/bookingStore.test.ts** **)**:
  * 🇯🇵 メニュー選択に応じて合計金額・所要時間が即座に計算され、予約実行時に `CONFIRMED` ステータスでストアに追加されること。
  * 🇺🇸 Verifies that selecting multiple services instantly updates price and duration, and creating a booking adds a record with `CONFIRMED` status.
  * 🇧🇷 Verifica se a seleção de múltiplos serviços atualiza preço e tempo instantaneamente, e se a criação de agendamento gera um registro com status `CONFIRMED`.

---

### 4.2 結合・UIテスト / Integration &amp; Component Tests / Testes de Integração e UI

* **1\. チェックアウトフォーム (** **components/booking/CheckoutForm.test.tsx** **)**:
  * 🇯🇵 必須項目が未入力の場合に送信ボタンを無効化し、正しい入力で送信した際に `createBooking` が実行され完了画面（SCR-05）へ遷移すること。
  * 🇺🇸 Ensures submit button is disabled/blocked on empty input, and submitting valid data triggers `createBooking` and navigates to completion screen (SCR-05).
  * 🇧🇷 Garante que o botão de envio fica bloqueado com campos vazios e que a submissão com dados válidos dispara `createBooking` e navega para a tela de confirmação (SCR-05).
* **2\. 管理者マトリクス画面 (** **components/admin/ScheduleMatrix.test.tsx** **)**:
  * 🇯🇵 5名のスタイリストが横軸列として正常にレンダリングされ、ステータス変更操作時に UI バッジが即座に更新されること。
  * 🇺🇸 Confirms that all 5 stylists render as timeline columns, and updating booking status instantly refreshes UI status badges.
  * 🇧🇷 Confirma que os 5 estilistas são renderizados em colunas na grade e que a alteração de status atualiza os badges de UI imediatamente.
