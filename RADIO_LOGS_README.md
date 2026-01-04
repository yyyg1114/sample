# Radio Logs & Account 削除システム構築完了

## 概要

Tactical-Ops-Dashboard に無線通信ログ（Radio Logs）管理システムと、ユーザーアカウント削除機能を構築しました。

## 構築内容

### 1. **データベース（SQL）**

- **テーブル**: `radio_logs`

  - `id`: ログ ID（自動採番）
  - `log_datetime`: 通信日時
  - `source`: 送信元（例：Unit-A, Command Center）
  - `type`: 通信種別（INFO/MOVE/CHECK/WARN/CMD/COMMIT）
  - `type_seq`: 種別ごとの連番
  - `message`: 通信内容
  - `created_at`: 作成日時

- **サンプルデータ**: テスト用に 9 件のサンプルデータを自動挿入

### 2. **バックエンド（PHP）**

#### `backend/radio_logs.php`

RESTful API エンドポイント

- **GET `?action=get`**: ラジオログ一覧取得（最大 50 件）
  - パラメータ: `limit`, `offset`
  - 返値: JSON 形式のログリストと総数
- **POST `?action=add`**: 新規ラジオログ追加
  - パラメータ: `log_datetime`, `source`, `type`, `message`
  - 自動的に`type_seq`を採番
- **POST `?action=delete`**: ラジオログ削除
  - パラメータ: `id`
  - SQL インジェクション対策済み

### 3. **フロントエンド（PHP/HTML）**

#### `frontend/index.php`（既存ページ改良）

- ダッシュボード右セクションに「Radio Logs」を表示
- 最新 20 件のログをリアルタイムで表示（3 秒ごと更新）
- 「+ 通信内容を追加」ボタン
- ナビゲーションに「Radio Logs」メニュー追加
- ナビゲーションに「Account」メニュー追加（アカウント削除ページへのリンク）

#### `frontend/radio_logs_add.php`（新規ページ）

無線通信ログを追加するページ

- 通信日時の設定（デフォルト：現在時刻）
- 送信元の入力
- 通信種別の選択（プルダウン）
- 通信内容（メッセージ）の入力
- フォーム送信でデータベースに記録

#### `frontend/radio_logs.php`（新規ページ）

すべてのラジオログを管理・閲覧するページ

- テーブル形式での一覧表示
- 種別ごとの色分け表示
- 30 件ごとのページング機能
- ログ削除機能
- 「新規追加」ボタン

### 4. **フロントエンド（JavaScript）**

#### `frontend/js/radio.js`（新規作成）

ダッシュボードでラジオログを動的に表示

- `loadRadio()`: ログを API から取得
- `displayRadioLogs()`: ログを UI 上に表示
- 削除ボタン実装：各ログアイテムに削除ボタンを追加
- `deleteRadioLog()`: 非同期でログを削除（確認付き）
- タイプ別の色分け（INFO/MOVE/CHECK/WARN/CMD/COMMIT）
- XSS 対策（HTML エスケープ）

### 5. **スタイル（CSS）**

#### `frontend/css/style-index.css`（拡張）

ラジオログ表示用のスタイルを追加

- ログアイテムのスタイル
- 削除ボタンのスタイル（赤、ホバーで濃くなる）
- 種別ごとの色分け
- ホバーエフェクト
- レスポンシブデザイン

### 6. **アカウント削除機能**

#### `frontend/delete_account.php`（新規ページ）

ユーザーアカウント削除ページ

- 削除前に複数の確認チェックボックスを表示
- 削除されるデータ内容を明示的に表示
- 3 つのチェックボックスすべてチェック後、削除ボタン有効化
- トランザクション処理で以下を削除：
  1. ユーザーアカウント（users テーブル）
  2. 関連するラジオログ（radio_logs テーブル）
  3. GPS ログ（gps_logs テーブル）
- 削除後はセッション削除・ログインページへリダイレクト

## 使い方

### 1. データベース初期化

```sql
-- init.sqlを実行してテーブルとサンプルデータを作成
mysql -u root -p < backend/sql/init.sql
```

### 2. ダッシュボード（index.php）

- ログイン後、ダッシュボードでリアルタイムに最新ログを確認
- 「+ 通信内容を追加」ボタンから新規ログを追加
- **各ラジオログの右端の「✕」ボタンで削除可能**
- ナビゲーションの「Account」からアカウント削除ページへアクセス

### 3. ダッシュボードのログ削除

- ダッシュボード右側の「Radio Logs」セクションで各ログを確認
- 各ログの右端にある「✕」削除ボタンをクリック
- 確認ダイアログで削除を確認
- 削除完了後、ログがリアルタイムで消える

### 4. ログ追加（radio_logs_add.php）

- 通信日時、送信元、種別、メッセージを入力
- 「追加」ボタンをクリック
- 成功メッセージが表示されればログ追加完了

### 5. ログ管理（radio_logs.php）

- ナビゲーション「Radio Logs」からアクセス
- 全ログをテーブル形式で表示
- 各ログの「削除」ボタンで削除可能
- ページングで大量データに対応

### 6. アカウント削除（delete_account.php）

- ナビゲーションの「Account」をクリック
- 削除されるデータを確認
- 3 つのチェックボックスをすべてチェック
- 「アカウントを削除」ボタンが有効化される
- ボタンをクリックして最終確認
- **削除後は自動的にセッションが削除され、ログインページへリダイレクト**

## 通信種別の説明

| 種別   | 説明     | 色     |
| ------ | -------- | ------ |
| INFO   | 通常情報 | 青     |
| MOVE   | 移動報告 | シアン |
| CHECK  | 確認事項 | 黄     |
| WARN   | 警告     | 赤     |
| CMD    | 指示命令 | 紫     |
| COMMIT | 完了報告 | 緑     |

## ファイル一覧

### 新規作成

- `backend/radio_logs.php` - ラジオログ API
- `frontend/radio_logs_add.php` - ログ追加ページ
- `frontend/radio_logs.php` - ログ管理ページ
- `frontend/delete_account.php` - **アカウント削除ページ**
- `frontend/js/radio.js` - ログ表示スクリプト（削除機能追加）

### 修正

- `frontend/index.php` - ナビゲーション・ボタン追加、Account メニュー追加
- `frontend/radio_logs_add.php` - Account メニュー追加
- `frontend/radio_logs.php` - Account メニュー追加
- `frontend/css/style-index.css` - スタイル追加（削除ボタン含む）
- `backend/sql/init.sql` - サンプルデータ追加

## 技術仕様

### API 仕様

#### ログ取得

```
GET /backend/radio_logs.php?action=get&limit=50&offset=0
```

**レスポンス:**

```json
{
  "success": true,
  "logs": [
    {
      "id": 1,
      "log_datetime": "2025-01-04 08:00:00",
      "source": "Unit-A",
      "type": "MOVE",
      "type_seq": 1,
      "message": "位置: 北西地区 移動開始"
    }
  ],
  "total": 100
}
```

#### ログ追加

```
POST /backend/radio_logs.php
?action=add
Content-Type: application/x-www-form-urlencoded

log_datetime=2025-01-04T12:00:00&source=Unit-A&type=INFO&message=テスト
```

#### ログ削除

```
POST /backend/radio_logs.php
?action=delete
Content-Type: application/x-www-form-urlencoded

id=1
```

## セキュリティ機能

- SQL インジェクション対策: プリペアドステートメント使用
- XSS 対策: HTML エスケープ処理
- 認証: セッションベースの認証
- トランザクション処理: アカウント削除時に関連データ一括削除
- CSRF 対策: フォーム送信時のバリデーション
- 確認メカニズム: アカウント削除時に複数の確認チェックボックス

## データベース処理フロー

### アカウント削除時

```
1. ユーザー認証確認
2. トランザクション開始
3. ユーザーが作成したラジオログを削除
4. ユーザーに関連するGPSログを削除
5. ユーザーアカウント本体を削除
6. トランザクションコミット
7. セッション削除
8. ログインページへリダイレクト
```

削除失敗時は自動的にロールバック（データ保護）

## 今後の拡張予定

- ロール別アクセス制御（管理者のみ削除可能など）
- ログのエクスポート機能（CSV/PDF）
- 検索・フィルター機能
- ログの統計分析
- リアルタイム通知機能
- アカウント復旧機能（一定期間の保留など）
