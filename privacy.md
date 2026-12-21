# DutyLens プライバシーポリシー / Privacy Policy

**Language:** [日本語](#ja) | [English](#en) | [繁體中文](#zh-hant) | [한국어](#ko)

**制定日 / Effective Date:** 2026年12月21日（December 21, 2026）  
**運営者 / Developer:** Eiichiro Kawaguchi  
**お問い合わせ / Contact:** [k46539614@gmail.com](mailto:k46539614@gmail.com)

---

<a id="ja"></a>

## 日本語（ja）

### 1. データの非収集（Data Not Collected）
DutyLens は 100% 端末内で動作するオフライン優先アプリです。当アプリはアカウント登録を必要とせず、自社バックエンドサーバーを持たず、広告 SDK・アクセス解析 SDK・トラッキング SDK を一切含みません。位置情報、連絡先、行動履歴、個人識別子などのユーザーデータを開発者や第三者が収集することはありません。

### 2. パスポート番号・金融情報の不取得
DutyLens は、パスポート番号、身分証情報、クレジットカード番号、銀行口座情報、外部免税リファンド業者のログイン情報を一切入力・取得・保存・送信しません。

### 3. 端末内カメラおよび写真 OCR 処理
カメラによる値札スキャン（Apple `VisionKit`）および写真ライブラリからの文字認識（Apple `Vision`）はすべてお客様の端末内でのみ処理されます。撮影した画像、選択した写真、抽出テキストが外部サーバーへ送信されることはありません。なお、写真選択は `PhotosPicker` を使用するため、写真ライブラリ全体へのアクセス権限は要求しません。

### 4. 端末内保存・ウィジェット・Apple Watch 連携
保存した免税レシート、店舗バスケット、設定値は、お客様の端末内にある以下の領域にのみ保存されます。
- SwiftData（レシート・旅行履歴）
- `UserDefaults`（通貨・手数料等のアプリ設定。Apple Privacy Manifest 理由コード `CA92.1` 申告済み）
- App Group コンテナ（`group.com.eterny0102.dutylens.shared`）：ホーム画面ウィジェット、ロック画面ライブアクティビティ、コントロールセンターとの同期のみに使用

また、ペアリングされた Apple Watch アプリとのデータ同期には Apple の `WatchConnectivity`（端末間通信）のみを使用し、外部サーバーを経由しません。任意の JSON バックアップは、お客様が iOS のファイルピッカーで選択した保存先にのみ書き出されます。

### 5. 任意の為替レート更新（通信が発生する唯一の機能）
DutyLens は初期状態で同梱のオフライン基準為替レートで動作します。お客様が手動で「最新レートを取得」を実行した場合に限り、端末から公開 API（`https://api.frankfurter.dev/v1/latest?base=USD`）へ、ユーザー識別子や個人情報を一切含まないキーレス HTTPS 通信を行います。なお、API 側での一般的な通信ログ（IP アドレス等）の取り扱いは同サービスのポリシーに従います。

### 6. アプリ内課金（StoreKit 2）
年額サブスクリプションおよび買い切りプランの決済はすべて Apple（App Store / StoreKit 2）により処理されます。開発者がお客様のクレジットカード情報や住所等の決済情報を受け取ることはありません。

### 7. データの保持・削除
すべてのデータはお客様の端末内にのみ保存されます。アプリを削除するか、アプリ内でレシート項目を削除することで、いつでもデータを消去できます。

### 8. お子様のプライバシー
DutyLens は個人データを一切収集しないため、13歳未満のお子様から意図せず個人情報を取得することもありません。

### 9. 本ポリシーの変更
機能追加や法令改正に伴い本ポリシーを改定する場合は、本ページ上で更新日とともに公開します。

### 10. お問い合わせ
プライバシーに関するご質問は、下記までメールでお問い合わせください。  
**Email:** [k46539614@gmail.com](mailto:k46539614@gmail.com)

---

<a id="en"></a>

## English (en-US)

### 1. Data Not Collected
DutyLens operates 100% locally on your device. It requires no account, runs no developer backend servers, includes no advertising, analytics, or tracking SDKs, and does not collect location, usage telemetry, or personal identifiers.

### 2. No Passport or Financial Account Data
DutyLens never asks for, reads, stores, or transmits passport numbers, government IDs, credit card numbers, bank account details, or third-party tax-refund portal credentials.

### 3. On-Device Camera & Photo OCR
Live price scanning (Apple `VisionKit`) and receipt photo recognition (Apple `Vision`) run strictly on your device. Photos and extracted text are never uploaded anywhere. Photo import uses Apple's `PhotosPicker` and does not request full Photo Library access.

### 4. Local Storage, Widgets & Apple Watch Sync
Saved receipts, active store baskets, and preferences are stored only on your device using SwiftData, `UserDefaults` (declared under Apple Privacy Manifest reason `CA92.1`), and the App Group container (`group.com.eterny0102.dutylens.shared`) solely to synchronize Widgets, Live Activities, and Control Center controls. Companion Apple Watch sync uses Apple's `WatchConnectivity` directly between your paired devices with no external server. Optional JSON backups are exported only to locations you choose via the iOS Files picker.

### 5. Optional Exchange Rate Refresh
DutyLens ships with offline baseline FX rates. Only when you tap **Refresh Live FX Rates** does your device make a keyless HTTPS request to `https://api.frankfurter.dev/v1/latest?base=USD` containing zero user identifiers or personal data. Standard server-level request handling by that public endpoint is governed by its own policies.

### 6. In-App Purchases (StoreKit 2)
Annual subscriptions and one-time lifetime purchases are processed exclusively by Apple via StoreKit 2. The developer never receives your payment details.

### 7. Data Retention & Deletion
All app data resides on your device. You may delete items inside the app or uninstall DutyLens at any time to permanently erase local data.

### 8. Children's Privacy
Because DutyLens collects no personal data, it does not knowingly collect personal information from children under 13.

### 9. Changes to This Policy
Updates will be published on this page with an updated effective date.

### 10. Contact
For privacy questions, please contact: [k46539614@gmail.com](mailto:k46539614@gmail.com)

---

<a id="zh-hant"></a>

## 繁體中文（zh-Hant）

### 1. 不蒐集使用者資料（Data Not Collected）
DutyLens 採 100% 裝置端離線架構設計。免註冊帳號、無自建後端伺服器、不含任何廣告、分析或追蹤 SDK，亦不蒐集位置資訊或個人識別碼。

### 2. 絕不要求護照或金融帳號資訊
本 App 絕不要求輸入、讀取、儲存或傳輸護照號碼、身分證件、信用卡號、銀行帳戶或第三方退稅網站登入憑證。

### 3. 裝置端相機與相片 OCR
相機即時掃描（`VisionKit`）與相片文字辨識（`Vision`）皆於本機完成，影像與文字絕不會上傳至任何伺服器。相片匯入採用系統 `PhotosPicker`，無須要求完整相簿權限。

### 4. 本機儲存、小工具與 Apple Watch 同步
退稅收據、購物籃與偏好設定僅儲存於本機 SwiftData、`UserDefaults`（Apple Privacy Manifest 理由碼 `CA92.1`）及 App Group 容器（`group.com.eterny0102.dutylens.shared`），僅供小工具、鎖定畫面即時動態與控制中心使用。Apple Watch 同步透過 Apple `WatchConnectivity` 在配對裝置間直接傳輸。JSON 備份檔僅匯出至您自行選擇的位置。

### 5. 選用之即時匯率更新
App 內建離線基準匯率。唯有您主動點按「更新即時匯率」時，裝置才會向公開端點 `https://api.frankfurter.dev/v1/latest?base=USD` 發出不含任何個人識別資訊的 HTTPS 請求。

### 6. App 內購買（StoreKit 2）
訂閱與買斷付款完全由 Apple StoreKit 2 處理，開發者無法存取您的付款資訊。

### 7. 資料刪除
所有資料僅存於裝置本機，您可隨時於 App 內刪除紀錄或解除安裝 App 以完全清除資料。

### 8. 政策修訂與聯絡方式
本政策若有更新將公告於本頁。如有隱私相關疑問，請聯絡：[k46539614@gmail.com](mailto:k46539614@gmail.com)

---

<a id="ko"></a>

## 한국어（ko）

### 1. 데이터 비수집 원칙 (Data Not Collected)
DutyLens는 100% 기기 내 오프라인으로 동작합니다. 회원가입, 개발자 백엔드 서버, 광고·분석·추적 SDK를 사용하지 않으며 위치 정보나 개인 식별자를 수집하지 않습니다.

### 2. 여권·금융 정보 미수집
여권번호, 신분증 정보, 신용카드 번호, 계좌번호, 외부 환급 서비스 로그인 정보를 절대 요구·저장·전송하지 않습니다.

### 3. 기기 내 카메라 및 사진 OCR
실시간 가격표 스캔(`VisionKit`)과 사진 인식(`Vision`)은 기기 내에서만 처리되며 외부로 업로드되지 않습니다. 사진 선택은 시스템 `PhotosPicker`를 사용합니다.

### 4. 로컬 저장·위젯·Apple Watch 연동
영수증, 장바구니, 설정은 기기 내 SwiftData, `UserDefaults`(Apple Privacy Manifest 사유 코드 `CA92.1`), App Group(`group.com.eterny0102.dutylens.shared`)에만 저장됩니다. Apple Watch 동기화는 `WatchConnectivity`를 통해 페어링된 기기 간 직접 수행되며 외부 서버를 거치지 않습니다. JSON 백업은 사용자가 직접 선택한 위치로만 저장됩니다.

### 5. 선택적 환율 새로고침
기본 오프라인 환율표로 동작하며, 사용자가 직접 ‘최신 환율 새로고침’을 누른 경우에만 식별자가 포함되지 않은 HTTPS 요청을 `https://api.frankfurter.dev/v1/latest?base=USD`로 보냅니다.

### 6. 앱 내 결제 (StoreKit 2)
모든 결제는 Apple StoreKit 2를 통해 처리되며, 개발자는 결제 정보를 열람할 수 없습니다.

### 7. 데이터 삭제 및 문의
앱 내에서 항목을 삭제하거나 앱을 제거하면 모든 기기 내 데이터가 영구 삭제됩니다. 문의: [k46539614@gmail.com](mailto:k46539614@gmail.com)

---

[← DutyLens トップへ戻る](./index.md) · [サポート](./support.md) · [利用規約](./terms.md)
