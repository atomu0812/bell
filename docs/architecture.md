
# Bell 技術設計書

- プロジェクト名：Bell
- バージョン：1.0
- ステータス：設計段階
- 開発者：atomu0812
- 関連資料：requirements.md

---

## 1. 技術設計方針

### 1.1 基本方針

- iOSネイティブアプリとして開発する
- Apple標準フレームワークを優先する
- 外部ライブラリへの依存を最小限にする
- 専用サーバーを使用しない
- 外部データベースを使用しない
- オフラインでの動作を重視する
- 維持費0円を目指す
- 保守性・拡張性・安全性を重視する
- UIと処理ロジックを分離する
- データ消失を防止する
- バッテリー消費を抑える
- 機能単位でテスト可能な構造とする

### 1.2 技術選定基準

- iOSとの親和性
- 長期的な保守性
- 処理速度
- メモリ効率
- バッテリー効率
- セキュリティ
- ライセンス
- 利用コスト
- 無料署名環境での利用可否

---

## 2. 技術スタック

| 分類 | 採用予定技術 |
|---|---|
| 開発言語 | Swift |
| UI | SwiftUI |
| データベース | SwiftData |
| 状態管理 | Observation |
| 非同期処理 | Swift Concurrency |
| 音楽・動画再生 | AVFoundation |
| 音声処理 | AVAudioEngine |
| オーディオ制御 | AVAudioSession |
| iOS再生連携 | MediaPlayer |
| Webブラウザ | WebKit / WKWebView |
| ダウンロード | URLSession |
| ファイル管理 | FileManager |
| 音声解析 | Accelerate |
| 機械学習 | Core ML |
| ハッシュ計算 | CryptoKit |
| 画像処理 | Core Image |
| 高度な描画・処理 | Metal |
| 写真選択 | PhotosUI |
| 生体認証 | LocalAuthentication |
| 機密情報管理 | Keychain |
| 通知 | UserNotifications |
| バックグラウンド処理 | BackgroundTasks |
| ウィジェット | WidgetKit |
| Siri・ショートカット | App Intents |
| 端末内検索 | Core Spotlight |
| ネットワーク状態確認 | Network |
| ログ管理 | OSLog |
| 開発環境 | Xcode |
| バージョン管理 | Git |
| 開発管理 | GitHub |
| 単体テスト | Swift Testing |
| UI・統合テスト | XCTest |

すべての技術を初期段階で導入する必要はない。
各開発フェーズに応じて段階的に導入する。

---

## 3. 技術選定理由

### 3.1 Swift

- Appleプラットフォーム向けの開発言語
- 型安全性
- 高い実行性能
- Swift Concurrencyによる非同期処理
- Apple標準APIとの親和性
- 長期的な保守性

### 3.2 SwiftUI

- 宣言的UI
- 状態に応じた画面更新
- 共通コンポーネントの再利用
- ダークモード対応
- アクセシビリティ対応
- テーマ変更への対応
- iOS標準UIとの親和性

必要に応じてUIKitと連携する。

### 3.3 SwiftData

- 端末内データベース
- SwiftUIとの親和性
- モデル間のリレーション管理
- 検索・並べ替え
- データ永続化
- スキーマ移行

音楽・動画の実ファイルは保存せず、
ファイル情報や相対パスを管理する。

### 3.4 AVFoundation

- 音楽・動画再生
- メディア情報取得
- 音声抽出
- 動画編集
- メディア書き出し
- 再生位置管理
- ピクチャ・イン・ピクチャ連携

### 3.5 AVAudioEngine

- イコライザー
- リアルタイム音声処理
- 音響効果
- 音量調整
- ピッチ・テンポ変更
- 音声解析
- 複数音声のミキシング

### 3.6 WebKit

- iOSネイティブのWebブラウザ
- Webページ表示
- Cookie管理
- JavaScript連携
- メディア検知
- Web動画再生
- ナビゲーション管理

### 3.7 URLSession

- ファイルダウンロード
- 通信進捗管理
- バックグラウンド転送
- エラー処理
- 中断再開
- 通信キャンセル

### 3.8 Accelerate・Core ML

- 高速な数値計算
- 音声波形解析
- 周波数解析
- 音声特徴量抽出
- 音声フィンガープリント
- 関連楽曲検知
- ボーカル分離の技術検証

機械学習モデルは端末内処理を優先する。

---

## 4. アーキテクチャ

### 4.1 採用構成

MVVMを基本とし、
Service層とRepository層を分離する。

```mermaid
flowchart TD
    View[View]
    VM[ViewModel]
    Service[Service]
    Repository[Repository]
    DB[(SwiftData)]
    Files[FileManager]
    Framework[Apple Frameworks]

    View --> VM
    VM --> Service
    VM --> Repository
    Service --> Repository
    Service --> Framework
    Repository --> DB
    Repository --> Files
```

### 4.2 View

担当：

- 画面表示
- ユーザー操作の受付
- アニメーション
- ジェスチャー
- 状態に応じた表示変更

原則として複雑な処理を記述しない。

### 4.3 ViewModel

担当：

- 画面状態の管理
- 入力内容の検証
- Serviceの呼び出し
- Repositoryの呼び出し
- エラー状態の管理
- ローディング状態の管理
- 表示用データの生成

UIに関係する状態更新はMainActorで管理する。

### 4.4 Service

担当：

- 音楽・動画再生
- ダウンロード
- 音声解析
- 音楽・動画編集
- ファイル形式変換
- ブラウザ制御
- バックアップ
- データ修復

複数画面で共通利用する処理を管理する。

### 4.5 Repository

担当：

- データ取得
- データ登録
- データ更新
- データ削除
- 検索
- 並べ替え
- 永続化
- データアクセスの抽象化

Viewから直接複雑なデータ操作を行わない。

### 4.6 Model

担当：

- データ構造
- リレーション
- 永続化情報
- ドメイン上の制約

UI固有の状態と永続化データを分離する。

---

## 5. 依存関係管理

### 5.1 AppContainer

アプリ全体で使用するServiceとRepositoryを
AppContainerで生成・管理する。

主な管理対象：

- PlaybackCoordinator
- QueueService
- AudioSessionService
- NowPlayingService
- BrowserAudioCoordinator
- DownloadService
- LibraryRepository
- PlaylistRepository
- SettingsRepository
- BackupService

### 5.2 Dependency Injection

- Protocolによる抽象化
- 初期化時の依存関係注入
- テスト用Mockへの差し替え
- 不要なグローバル状態を避ける
- Serviceの重複生成を防止する

再生状態はアプリ全体で一元管理する。

### 5.3 非同期処理

- async / await
- Task
- TaskGroup
- Actor
- MainActor

を用途に応じて使用する。

重い音声解析やファイル操作を
メインスレッドで実行しない。

SwiftDataのModelContextは
適切なActor境界で管理する。

異なるActor間では必要に応じて
UUIDやSendableなデータを受け渡す。

---

## 6. ディレクトリ構成

```text
bell/
├── Bell.xcodeproj/
├── Bell/
│   ├── App/
│   │   ├── BellApp.swift
│   │   ├── RootView.swift
│   │   ├── AppRouter.swift
│   │   ├── AppContainer.swift
│   │   └── AppLifecycle.swift
│   │
│   ├── Core/
│   │   ├── Constants/
│   │   ├── Extensions/
│   │   ├── Utilities/
│   │   ├── Errors/
│   │   └── Protocols/
│   │
│   ├── Models/
│   │   ├── Media/
│   │   ├── Library/
│   │   ├── Playback/
│   │   ├── Download/
│   │   ├── Editor/
│   │   ├── Browser/
│   │   ├── Settings/
│   │   ├── Maintenance/
│   │   └── Schema/
│   │
│   ├── Features/
│   │   ├── Home/
│   │   ├── Player/
│   │   ├── Browser/
│   │   ├── Downloads/
│   │   ├── Library/
│   │   ├── Editor/
│   │   ├── AudioSettings/
│   │   ├── Settings/
│   │   └── Maintenance/
│   │
│   ├── Services/
│   │   ├── Playback/
│   │   ├── Browser/
│   │   ├── Download/
│   │   ├── Analysis/
│   │   ├── Editor/
│   │   ├── Audio/
│   │   ├── Library/
│   │   ├── Storage/
│   │   └── System/
│   │
│   ├── Repositories/
│   │
│   ├── DesignSystem/
│   │   ├── Theme/
│   │   ├── Components/
│   │   ├── Animations/
│   │   └── Modifiers/
│   │
│   ├── Resources/
│   │   ├── Assets.xcassets/
│   │   ├── Localizable.xcstrings
│   │   ├── DefaultPresets.json
│   │   ├── PrivacyInfo.xcprivacy
│   │   └── Scripts/
│   │       ├── MediaDetection.js
│   │       └── MediaPlaybackObserver.js
│   │
│   ├── Integrations/
│   │   ├── AppIntents/
│   │   ├── Spotlight/
│   │   └── Codecs/
│   │
│   └── Configuration/
│       ├── Bell.entitlements
│       ├── Debug.xcconfig
│       └── Release.xcconfig
│
├── BellWidgets/
├── BellTests/
├── BellUITests/
├── docs/
├── .github/
├── .gitignore
└── README.md
```

BellWidgetsは対応可否の検証後に追加する。

各ディレクトリは必要になった段階で作成する。
初期段階で空のファイルを大量に作成しない。

### 6.1 Feature内の構成例

```text
Features/
└── Library/
    ├── Views/
    ├── ViewModels/
    └── Components/
```

機能固有のUIはFeatures内に配置する。

複数機能で使用するUIは
DesignSystemへ移動する。

---

## 7. アプリ起動・画面管理

### 7.1 起動処理

1. アプリ設定の読み込み
2. SwiftDataの初期化
3. 必要なマイグレーション
4. AppContainerの初期化
5. 前回の再生状態の読み込み
6. 未完了ファイル操作の確認
7. 初期画面表示
8. 必要に応じてバックグラウンド処理を開始

重い処理によって初期画面表示を妨げない。

### 7.2 AppRouter

担当：

- タブ切り替え
- NavigationStack管理
- シート表示
- フルスクリーン表示
- フルプレイヤー表示
- ディープリンク
- 共有メニューからの遷移

### 7.3 タブ構成

- Home
- Browser
- Downloads
- Library
- Settings

各タブの画面状態を可能な範囲で維持する。

### 7.4 AppLifecycle

担当：

- アプリ起動
- フォアグラウンド移行
- バックグラウンド移行
- 再生状態保存
- 編集状態保存
- 未完了処理の復旧
- バックアップ実行判断

---

## 8. 音楽・動画再生設計

### 8.1 PlaybackCoordinator

再生機能の中心となるService。

担当：

- 現在の再生対象管理
- 再生・一時停止
- 再生位置管理
- 再生キュー連携
- シャッフル
- リピート
- 再生速度
- 再生エンジン切り替え
- 再生中断への対応
- ブラウザとの連携
- 再生状態の通知

アプリ全体で共有する。

### 8.2 AudioPlaybackService

- AVAudioEngine
- AVAudioPlayerNode
- AVAudioFile

などを利用する。

担当：

- ローカル音楽再生
- 一時停止
- シーク
- 音量調整
- EQ処理
- 音響効果
- 音声解析
- ギャップレス再生
- クロスフェード

対応形式や処理内容によっては
AVPlayerを利用する。

### 8.3 VideoPlaybackService

AVPlayerを中心に構成する。

担当：

- 動画再生
- 再生速度
- シーク
- 字幕
- 全画面表示
- バックグラウンド音声
- ピクチャ・イン・ピクチャ

### 8.4 再生エンジンの抽象化

PlaybackEngineProtocolを設ける。

共通操作：

- load
- play
- pause
- stop
- seek
- setRate
- setVolume

共通状態：

- 再生対象
- 再生時間
- 現在位置
- 再生状態
- エラー状態

音楽用と動画用の処理を分離しながら、
UIからは共通の操作を利用できる構造とする。

### 8.5 再生状態

管理する状態：

- idle
- loading
- ready
- playing
- paused
- buffering
- interrupted
- ended
- failed

状態遷移を明確に管理する。

### 8.6 再生位置保存

保存するタイミング：

- 一定間隔
- 一時停止時
- 楽曲切り替え時
- バックグラウンド移行時
- 再生終了時

過剰なデータベース書き込みを避ける。

---

## 9. 再生キュー設計

### 9.1 QueueService

担当：

- キュー生成
- 楽曲追加
- 楽曲削除
- 並べ替え
- 次の楽曲取得
- 前の楽曲取得
- シャッフル
- リピート
- 一時スキップ
- キュー保存
- キュー復元

### 9.2 シャッフルアルゴリズム

Fisher-Yates方式などの
偏りの少ないシャッフルを利用する。

処理：

1. 選択した楽曲を確定する
2. 残りの対象楽曲を取得する
3. 残りの楽曲をシャッフルする
4. 選択楽曲を先頭に配置する
5. 再生キューを生成する
6. キューを永続化する

全曲再生するまで同じ楽曲を再生しない。

リピート時は再シャッフルし、
複数曲が存在する場合は
前回の最終曲と次回の先頭曲の重複を防ぐ。

### 9.3 プレイリストとの分離

再生キューはプレイリストと分離する。

キューの並べ替えによって
元のプレイリストの順序を変更しない。

---

## 10. iOSオーディオ連携

### 10.1 AudioSessionService

AVAudioSessionを一元管理する。

担当：

- オーディオカテゴリ設定
- バックグラウンド再生
- オーディオセッションの有効化
- 再生中断通知
- 出力先変更通知
- イヤホン切断検知
- Bluetooth連携
- AirPlay連携
- メディアサービスリセットへの対応

通常再生ではplaybackカテゴリを基本とする。

録音時は必要に応じてカテゴリを変更する。

### 10.2 NowPlayingService

利用技術：

- MPNowPlayingInfoCenter
- MPRemoteCommandCenter

担当：

- ロック画面への楽曲情報表示
- コントロールセンター連携
- ジャケット画像表示
- 再生時間表示
- 再生・一時停止
- 前の曲・次の曲
- シーク
- スキップ操作

### 10.3 出力機器管理

- 現在の出力先取得
- 出力先変更検知
- 出力機器別プロファイル適用
- EQ設定切り替え
- 出力品質情報表示

出力機器の識別はiOSから取得できる
情報の範囲で実施する。

---

## 11. Webブラウザ設計

### 11.1 BrowserService

WKWebViewを利用する。

担当：

- URL読み込み
- ページ遷移
- 戻る・進む
- 再読み込み
- ページ読み込み状態
- タイトル取得
- ファビコン取得
- Webページエラー管理
- サイト別設定

### 11.2 BrowserTabService

担当：

- タブ作成
- タブ削除
- タブ切り替え
- タブ並べ替え
- タブグループ
- タブ復元
- プライベートタブ管理

タブ数に応じたメモリ管理を行う。

使用頻度の低いWebViewは
必要に応じて解放・再生成する。

### 11.3 Cookie管理

- WKWebsiteDataStore
- WKHTTPCookieStore

を利用する。

通常ブラウザとプライベートブラウザの
データを分離する。

プライベートブラウザでは
非永続化データストアを使用する。

Cookieや認証情報をログへ出力しない。

### 11.4 MediaDetectionService

担当：

- 保存可能なメディア候補の検知
- メディアURL取得
- メディア形式確認
- メディア情報取得
- 重複候補の除外
- ダウンロードボタンの表示制御

MediaDetection.jsを利用し、
WebKitから取得可能な範囲で検知する。

検知対象候補：

- audio要素
- video要素
- source要素
- 保存可能な直接メディアリンク
- 保存が許可された配信形式

ページ遷移や動的なDOM変更に応じて
検知結果を更新する。

DRM保護の解除やアクセス制限の回避は行わない。

### 11.5 JavaScript連携

- WKUserScript
- WKScriptMessageHandler
- WKContentWorld

を用途に応じて利用する。

JavaScriptから受信した情報は検証する。

任意のWebページから
端末内ファイルや機密情報へアクセスできないようにする。

---

## 12. ブラウザ・音楽再生連携

### 12.1 BrowserAudioCoordinator

担当：

- Web動画の再生状態監視
- 音声付き動画の検知
- ミュート状態の確認
- 音楽の一時停止
- 音楽の再開
- 複数タブの状態管理
- 再生優先設定の適用

MediaPlaybackObserver.jsを利用して
取得可能なWebメディア状態を監視する。

### 12.2 再生状態管理

管理する情報：

- 音楽再生中か
- Web動画再生中か
- Web動画のミュート状態
- 自動停止による一時停止か
- ユーザーによる手動停止か
- 再開対象の楽曲ID
- 停止時の再生位置
- Web動画を再生しているタブID

### 12.3 基本処理

```mermaid
flowchart TD
    A[音楽再生中] --> B[音声付きWeb動画を検知]
    B --> C[音楽を自動停止]
    C --> D[Web動画再生]
    D --> E[動画停止・終了・タブ閉鎖]
    E --> F{自動停止された音楽か}
    F -->|Yes| G[元の位置から再開]
    F -->|No| H[再開しない]
```

ユーザーによる手動停止を優先する。

複数タブで音声付き動画が再生されている場合は、
すべての対象動画の状態を確認してから再開する。

WebKitの制限により検知できない場合は
代替操作を提供する。

---

## 13. ダウンロード設計

### 13.1 DownloadService

URLSessionを中心に構成する。

担当：

- ダウンロード開始
- 進捗取得
- 一時停止
- 再開
- キャンセル
- 通信エラー処理
- 自動再試行
- ダウンロード完了処理

### 13.2 DownloadQueueService

担当：

- ダウンロード待機キュー
- 同時実行数管理
- 優先順位管理
- 一括操作
- ネットワーク条件確認
- 空き容量確認
- ダウンロード予約

初期同時実行数は3とする。

### 13.3 DownloadJobの状態

- queued
- downloading
- paused
- waitingForNetwork
- verifying
- converting
- importing
- completed
- failed
- cancelled

各状態をSwiftDataへ保存する。

### 13.4 ダウンロード処理フロー

```mermaid
flowchart TD
    A[メディア選択] --> B[保存設定]
    B --> C[重複事前確認]
    C --> D[空き容量確認]
    D --> E[待機キュー登録]
    E --> F[ダウンロード]
    F --> G[ファイル整合性確認]
    G --> H[重複・関連楽曲検知]
    H --> I{形式変換が必要か}
    I -->|Yes| J[形式変換]
    I -->|No| K[メタデータ取得]
    J --> K
    K --> L[ライブラリ登録]
    L --> M[完了通知]
```

重複候補が存在する場合は
ユーザーの判断を待つ。

### 13.5 バックグラウンド転送

URLSessionのbackground configurationを利用する。

- 転送タスクの識別子を保存する
- アプリ再起動時に既存タスクを確認する
- 完了イベントを処理する
- 一時ファイルを速やかに安全な領域へ移動する
- 中断再開用データを管理する

アプリの強制終了やサーバーの仕様によって
転送継続・再開できない場合がある。

### 13.6 エラー処理

- ネットワーク切断
- タイムアウト
- HTTPエラー
- 認証期限切れ
- 容量不足
- ファイル破損
- 非対応形式
- 保存失敗

一時的なエラーのみ自動再試行する。

恒久的なエラーはユーザーへ通知する。

---

## 14. ファイル形式変換

### 14.1 ConversionService

担当：

- 音声抽出
- 音声形式変換
- 動画形式変換
- ビットレート変更
- サンプリングレート変更
- チャンネル変更
- 解像度変更
- 圧縮
- メタデータ引き継ぎ

利用技術：

- AVAsset
- AVAssetReader
- AVAssetWriter
- AVAssetExportSession
- AVAudioConverter

### 14.2 品質管理

- オリジナル品質を優先する
- 不要な再エンコードを避ける
- 対応可能な場合はパススルーを利用する
- 元の品質を超える改善を保証しない
- 実際に利用可能な形式のみ表示する

### 14.3 追加コーデック

Apple標準APIで対応できない場合は
外部コーデックの利用を検討する。

検証対象：

- MP3エンコード
- OGG
- Opus
- MKV
- WebM
- AVI
- FLAC書き出し

検討基準：

- ライセンス
- iOS対応
- 無料利用可否
- アプリ容量
- 処理速度
- バッテリー消費
- セキュリティ
- 長期保守性

外部ライブラリの採用は
技術検証後に決定する。

---

## 15. 重複・関連楽曲検知

### 15.1 DuplicateDetectionService

複数段階で重複を検知する。

第1段階：

- 保存元URL
- ファイルサイズ
- SHA-256ハッシュ

第2段階：

- 正規化した楽曲名
- アーティスト名
- アルバム名
- 再生時間

第3段階：

- 音声フィンガープリント
- 音声特徴量比較
- 音声部分一致

完全一致と類似候補を区別する。

### 15.2 AudioFingerprintService

利用候補：

- AVFoundation
- Accelerate
- Core ML

処理候補：

1. 音声デコード
2. 解析用サンプリングレートへの変換
3. チャンネル正規化
4. 周波数解析
5. 特徴量抽出
6. フィンガープリント生成
7. 既存データとの比較
8. 類似度算出

フィンガープリント方式は
精度・処理速度の検証後に決定する。

### 15.3 RelatedTrackService

分類候補：

- exactDuplicate
- sameRecording
- differentQuality
- remix
- cover
- live
- acoustic
- instrumental
- speedUp
- slowed
- partialMatch
- medley
- unknown

関連性の種類と信頼度を保存する。

自動判定結果は確定情報として扱わず、
ユーザーによる修正を可能にする。

### 15.4 解析結果の管理

- 解析済みデータを再利用する
- ファイル変更時に再解析する
- 解析アルゴリズムのバージョンを保存する
- 誤検知情報を保存する
- 大量解析時は処理を分割する
- 自動削除は行わない

---

## 16. ライブラリ設計

### 16.1 LibraryService

担当：

- 楽曲登録
- 動画登録
- メタデータ管理
- ファイル関連付け
- 楽曲検索
- 一括編集
- お気に入り
- タグ
- 星評価
- 関連楽曲管理

### 16.2 MetadataService

取得対象：

- 楽曲名
- アーティスト名
- アルバム名
- ジャンル
- 再生時間
- ファイル形式
- ファイルサイズ
- ビットレート
- サンプリングレート
- チャンネル数
- 埋め込みジャケット
- 作成日時

AVAssetなどから取得する。

取得できない情報は
ユーザーが手動編集できるようにする。

### 16.3 SearchService

検索対象を正規化する。

- 大文字・小文字
- 全角・半角
- ひらがな・カタカナ
- 空白
- 一部の記号

元の表示名は変更しない。

検索用の正規化データを別途管理する。

大量データでの検索性能を実機検証する。

---

## 17. プレイリスト設計

### 17.1 PlaylistService

担当：

- プレイリスト作成
- プレイリスト更新
- プレイリスト削除
- 楽曲追加
- 楽曲削除
- 移動
- コピー
- 結合
- 複製
- 並べ替え
- Undo

### 17.2 データ構造

TrackとPlaylistは
PlaylistEntryを介した多対多構造とする。

```mermaid
erDiagram
    TRACK ||--o{ PLAYLIST_ENTRY : belongs
    PLAYLIST ||--o{ PLAYLIST_ENTRY : contains
```

PlaylistEntryに並び順を保持する。

同じTrackを複数Playlistへ登録しても
音楽ファイルを複製しない。

### 17.3 移動・コピー

移動処理：

1. 移動対象を取得する
2. 移動先を確認する
3. 重複登録を確認する
4. 移動先へ登録する
5. 登録成功を確認する
6. 移動元から登録を解除する
7. Undo用情報を保存する

データベース操作は可能な範囲で
一つの整合性のある処理として実行する。

### 17.4 SmartPlaylistService

保存された条件から
対象楽曲を動的に取得する。

- AND条件
- OR条件
- 並べ替え
- 件数制限
- 日付条件
- 再生回数条件
- ファイル形式条件

条件変更時に結果を更新する。

### 17.5 FolderService

- フォルダ作成
- 親子関係管理
- フォルダ移動
- 並べ替え
- 階層管理

循環参照が発生しないようにする。

---

## 18. ジャケット画像設計

### 18.1 ArtworkService

取得優先順位：

1. 手動設定
2. 埋め込み画像
3. 保存元サムネイル
4. Web検索による取得
5. デフォルトジャケット

手動設定画像を自動取得で上書きしない。

### 18.2 ArtworkEditorService

担当：

- 画像切り抜き
- 拡大・縮小
- 表示位置調整
- コラージュ
- 画像形式変換
- サムネイル生成

利用技術：

- PhotosUI
- Core Image
- ImageIO
- Core Graphics

### 18.3 画像保存

元画像と加工済み画像を分離する。

サムネイルはキャッシュとして管理する。

同一画像は必要に応じて共有する。

使用されなくなった画像は
参照状況を確認してから削除する。

### 18.4 デフォルトジャケット

画像が存在しない場合のみ表示する。

- 開始色：#291438
- 終了色：#7538A3
- 白色の音符
- 角丸の正方形

SwiftUIによる描画を基本とする。

アプリアイコンとは別管理とする。

---

## 19. 音楽編集設計

### 19.1 非破壊編集

元の音楽ファイルを直接変更しない。

編集内容をプロジェクトとして保存する。

主なモデル：

- EditProject
- EditClip
- EditEffect
- EditRevision

### 19.2 AudioEditorService

担当：

- トリミング
- 分割
- 結合
- 区間削除
- クリップ移動
- 音量変更
- フェード
- 音声ミキシング
- エフェクト適用
- プレビュー

### 19.3 WaveformService

担当：

- 音声デコード
- 波形データ生成
- 表示用データの間引き
- ズームレベル別波形生成
- 波形キャッシュ

利用技術：

- AVFoundation
- Accelerate

大容量音源を一度にメモリへ読み込まない。

### 19.4 編集履歴

Undo・Redoを実装する。

- 編集操作の記録
- 編集前後の状態管理
- 自動保存
- 編集履歴の復元
- プロジェクトの再開

必要に応じて差分管理を行う。

### 19.5 AudioExportService

担当：

- 編集内容のレンダリング
- エフェクト処理
- 音声形式変換
- メタデータ付与
- 書き出し進捗
- キャンセル
- エラー処理

書き出し成功後にライブラリへ登録する。

既存ファイルへの上書きは
安全な一時ファイルを経由する。

### 19.6 高度な音声処理

検証対象：

- ノイズ低減
- ボーカル分離
- ピッチ変更
- テンポ変更
- 逆再生
- 高度な音響効果

Core MLやAccelerateの利用を検討する。

外部モデルを利用する場合は
ライセンスと端末内動作を確認する。

---

## 20. 動画編集設計

### 20.1 VideoEditorService

利用技術：

- AVMutableComposition
- AVVideoComposition
- AVAudioMix
- AVAssetExportSession
- Core Image
- Metal

担当：

- トリミング
- 分割
- 結合
- 区間削除
- クロップ
- 回転
- 反転
- 色調整
- 音量変更
- 再生速度変更
- 字幕・テキスト追加
- BGM追加
- 音声差し替え
- 解像度変更

### 20.2 VideoExportService

担当：

- 動画レンダリング
- エンコード
- 音声ミキシング
- メタデータ付与
- 書き出し進捗
- キャンセル
- エラー処理

バックグラウンド書き出しの
実現範囲は実機検証する。

---

## 21. 音質調整設計

### 21.1 AudioEngineService

AVAudioEngineを利用する。

基本構成案：

```mermaid
flowchart TD
    A[Audio File] --> B[Player Node]
    B --> C[Time Pitch]
    C --> D[Equalizer]
    D --> E[Audio Effects]
    E --> F[Volume / Balance]
    F --> G[Limiter]
    G --> H[Main Mixer]
    H --> I[Audio Output]
```

実際の処理順序は
音質・性能検証後に調整する。

### 21.2 EqualizerService

利用技術：

- AVAudioUnitEQ

10バンドの周波数候補：

- 31Hz
- 62Hz
- 125Hz
- 250Hz
- 500Hz
- 1kHz
- 2kHz
- 4kHz
- 8kHz
- 16kHz

調整範囲：

- -12dBから+12dB
- 0.5dB単位

31バンドとパラメトリックEQは
処理負荷と実現方法を検証する。

### 21.3 AudioEffectsService

利用候補：

- AVAudioUnitTimePitch
- AVAudioUnitReverb
- AVAudioUnitDelay
- AVAudioUnitDynamicsProcessor

その他の音響効果は
標準APIまたは独自DSP処理を検討する。

### 21.4 AudioAnalysisService

担当：

- FFT
- スペクトラム解析
- VUメーター
- RMS測定
- LUFS測定
- True Peak測定
- 無音区間検知
- クリッピング検知

Accelerateを優先する。

リアルタイム音声処理では
過剰なメモリ確保やロック処理を避ける。

### 21.5 音量均一化

音源解析結果を保存する。

ReplayGainやLUFSに基づく
再生ゲイン調整を検討する。

元ファイルは変更しない。

### 21.6 OutputProfileService

担当：

- 出力機器の識別
- 出力機器別設定の保存
- 出力変更時の設定適用
- EQプリセット切り替え
- 音量設定の適用

iOSの音量制御や出力経路の制限に従う。

---

## 22. データベース設計

### 22.1 基本方針

SwiftDataを利用する。

- UUIDによる識別
- リレーション管理
- 作成日時管理
- 更新日時管理
- 検索
- 並べ替え
- データ整合性管理

詳細なモデル定義はdatabase.mdに記載する。

### 22.2 データ分類

- Media
- Library
- Playback
- Download
- Editor
- Browser
- Settings
- Maintenance

### 22.3 マイグレーション

利用技術：

- VersionedSchema
- SchemaMigrationPlan

スキーマ変更時は
既存データを維持する。

移行前のバックアップと
旧バージョンからの移行テストを行う。

移行失敗時に自動で
既存データベースを削除しない。

---

## 23. ファイル管理設計

### 23.1 保存場所

Application Supportを中心に
永続データを保存する。

```text
Application Support/
└── Bell/
    ├── Database/
    ├── Media/
    │   ├── Audio/
    │   ├── Video/
    │   └── Originals/
    ├── Artwork/
    │   ├── Originals/
    │   └── Processed/
    ├── Lyrics/
    ├── Projects/
    ├── Analysis/
    ├── Themes/
    ├── Transfers/
    ├── Trash/
    ├── Backups/
    └── Recovery/

Caches/
└── Bell/
    ├── Thumbnails/
    ├── Waveforms/
    ├── TemporaryDownloads/
    └── TemporaryExports/
```

再開に必要なダウンロードデータは
削除可能なキャッシュと分離する。

### 23.2 ファイル名管理

- UUIDを利用した内部ファイル名
- 元のファイル名を別途保存
- 拡張子管理
- 同名ファイルの衝突防止
- 不正なファイル名の検証

### 23.3 パス管理

データベースには相対パスを保存する。

アプリコンテナの絶対パスに依存しない。

ファイルアクセス時に
許可された保存領域内か確認する。

### 23.4 ファイル操作の安全性

- 一時ファイルを利用する
- ファイル整合性を確認する
- 安全なファイル置換を行う
- 操作途中の状態を記録する
- 失敗時に元ファイルを維持する

データベースとファイル操作は
単一のトランザクションではないため、
FileOperationによる操作記録を利用する。

### 23.5 ファイル登録フロー

1. 一時ファイルへ保存する
2. ファイルの形式を確認する
3. ファイル整合性を確認する
4. ハッシュを計算する
5. 操作記録を作成する
6. 正式な保存場所へ移動する
7. データベースへ登録する
8. 操作完了を記録する

途中で失敗した場合は
操作記録を基に復旧する。

---

## 24. 設定管理設計

### 24.1 AppSettings

単純な設定値は
UserDefaultsまたはAppStorageを利用する。

複雑な設定や履歴はSwiftDataを利用する。

機密情報はKeychainを利用する。

### 24.2 SettingsService

担当：

- 設定取得
- 設定更新
- 初期値管理
- 設定リセット
- 設定履歴
- 設定プリセット
- インポート・エクスポート

### 24.3 PlaybackSettingsResolver

設定の優先順位：

1. 安全性に関する制限
2. 一時的な再生設定
3. 楽曲別設定
4. プレイリスト別設定
5. 出力機器別設定
6. 全体設定

有効な設定値を一元的に解決する。

---

## 25. UI・デザインシステム

### 25.1 ThemeManager

担当：

- ダークモード
- ライトモード
- システム設定連動
- アクセントカラー
- 背景色
- 壁紙
- テーマ保存
- テーマ切り替え

### 25.2 デザイントークン

共通管理対象：

- Color
- Typography
- Spacing
- CornerRadius
- Shadow
- Animation
- IconSize

初期カラー：

- Background：#09090B
- Surface：#18181B
- Accent：#A855F7
- AccentSecondary：#C084FC
- TextPrimary：#F4F4F5
- TextSecondary：#A1A1AA

### 25.3 共通コンポーネント

- MiniPlayer
- TrackRow
- ArtworkView
- PlaylistCard
- SectionHeader
- SearchBar
- ProgressView
- EmptyStateView
- ErrorStateView
- DownloadProgressRow
- PlaybackControls
- SettingsRow
- ConfirmationDialog

機能間で共通利用する。

### 25.4 アニメーション

- SwiftUI Animation
- Transition
- matchedGeometryEffect

などを用途に応じて利用する。

アクセシビリティの
視差効果を減らす設定に対応する。

詳細はui-design.mdおよび
design-system.mdに記載する。

---

## 26. ホーム画面・統計設計

### 26.1 HomeService

担当：

- 最近再生した楽曲
- 最近追加した楽曲
- ピン留め
- 再生の続き
- クイックアクセス
- ホームセクション管理

### 26.2 RecommendationService

端末内データを利用する。

利用候補：

- 再生回数
- 最終再生日時
- お気に入り
- 星評価
- スキップ回数
- アーティスト
- ジャンル
- 関連楽曲

初期段階ではルールベース方式を採用する。

必要に応じて高度な推薦方式を検討する。

### 26.3 StatisticsService

担当：

- 再生回数集計
- 再生時間集計
- スキップ回数集計
- 週間統計
- 月間統計
- 年間統計
- ランキング生成

再生回数として扱う条件は
実装時に明確化する。

---

## 27. バックアップ設計

### 27.1 BackupService

担当：

- フルバックアップ
- 差分バックアップ
- メタデータバックアップ
- バックアップ作成
- 圧縮
- 整合性確認
- 世代管理
- 暗号化
- 保存先管理

### 27.2 バックアップ構造案

```text
BellBackup/
├── manifest.json
├── database/
├── media/
├── artwork/
├── lyrics/
├── projects/
├── settings/
└── checksums.json
```

### 27.3 manifest.json

管理項目：

- バックアップID
- 作成日時
- アプリバージョン
- スキーマバージョン
- バックアップ形式バージョン
- バックアップ方式
- ファイル件数
- 合計容量
- 暗号化状態
- 差分元バックアップID

### 27.4 整合性管理

- SHA-256によるファイル検証
- バックアップ完了状態の管理
- 不完全なバックアップの識別
- 復元前の形式確認
- 復元前の空き容量確認

データベースのバックアップは
整合性のあるスナップショットを取得する。

稼働中のデータベースファイルを
無条件にコピーしない。

### 27.5 RestoreService

担当：

- バックアップ読み込み
- バージョン確認
- 整合性確認
- 復元前バックアップ
- データ統合
- データ置き換え
- 選択復元
- 重複確認
- エラー時の復旧

復元完了まで既存データを保護する。

### 27.6 自動バックアップ

BackgroundTasksを利用する候補とする。

- 充電状態
- ネットワーク状態
- 空き容量
- 前回実行日時

などから実行可否を判断する。

指定時刻でのバックグラウンド実行は
iOSの仕様上保証しない。

---

## 28. ゴミ箱・ストレージ設計

### 28.1 TrashService

担当：

- 論理削除
- ゴミ箱への移動
- 復元
- 完全削除
- 保存期限管理
- プレイリスト所属情報の復元

編集プロジェクトが参照するファイルは
参照状況を確認してから削除する。

### 28.2 StorageService

担当：

- 空き容量取得
- ファイル容量集計
- 種類別容量集計
- 大容量ファイル検索
- キャッシュ管理
- 一時ファイル管理
- 容量不足警告

### 28.3 IntegrityCheckService

担当：

- 孤立ファイル検知
- 不足ファイル検知
- 不正な参照検知
- ハッシュ不一致検知
- 未完了ファイル操作検知

検知結果を記録する。

ユーザーの確認なしに
重要なデータを完全削除しない。

---

## 29. セキュリティ設計

### 29.1 基本方針

- iOS App Sandboxを利用する
- 必要最小限の権限を取得する
- 不要な外部通信を行わない
- 機密情報をログへ出力しない
- ユーザーデータを公開しない
- 安全なファイル操作を行う

### 29.2 Face ID

LocalAuthenticationを利用する。

担当：

- アプリロック
- フォルダロック
- 再認証
- 認証失敗処理

Face IDによる画面ロックと
ファイル自体の暗号化は区別する。

### 29.3 Keychain

保存対象候補：

- 暗号化鍵
- アプリ保護用情報
- 必要な認証情報

パスワードを平文で保存しない。

### 29.4 バックアップ暗号化

CryptoKitなどを利用する。

認証付き暗号化を採用する。

パスワードからの鍵生成には
適切な鍵導出方式を利用する。

独自の暗号アルゴリズムは作成しない。

### 29.5 Web通信

- HTTPSを優先する
- TLS証明書の検証を無効化しない
- Webページからの入力を検証する
- JavaScript連携の権限を制限する
- Cookieを外部へ漏えいさせない

### 29.6 GitHub公開対策

.gitignoreに加え、
コミット前の差分確認を行う。

以下を登録しない。

- Apple Account認証情報
- SideStoreペアリングファイル
- 秘密鍵
- 署名用証明書
- APIキー
- 個人データ
- 個人メディア
- Cookie
- バックアップ

---

## 30. バックグラウンド処理

### 30.1 処理分類

| 処理 | 利用候補 |
|---|---|
| 音楽再生 | Background Audio |
| ファイル転送 | URLSession Background |
| 短時間の状態保存 | App Lifecycle |
| 定期メンテナンス | BGAppRefreshTask |
| 重い保守処理 | BGProcessingTask |
| 自動バックアップ | BackgroundTasks |
| 署名更新 | SideStore・Shortcuts |

### 30.2 制約

iOSのバックグラウンド処理には
実行時間や実行条件の制限がある。

- 任意時刻での実行を保証しない
- 強制終了後の動作を保証しない
- 長時間処理の継続を保証しない
- OSによる処理中断を考慮する

中断可能な処理は進捗を保存する。

再起動時に再開または復旧できる構造とする。

---

## 31. 通知設計

### 31.1 NotificationService

UserNotificationsを利用する。

通知対象：

- ダウンロード完了
- ダウンロード失敗
- 形式変換完了
- 編集書き出し完了
- バックアップ失敗
- ストレージ容量不足
- 署名期限・更新失敗の通知候補

通知権限は必要になった段階で要求する。

### 31.2 署名更新通知

Bellの署名が期限切れになった場合、
Bell自体が起動できない可能性がある。

署名更新失敗通知は
SideStoreやショートカットなど
Bellの外部から通知する方式を検討する。

---

## 32. エラー処理設計

### 32.1 AppError

エラーを分類する。

- PlaybackError
- DownloadError
- NetworkError
- StorageError
- DatabaseError
- ConversionError
- EditorError
- BrowserError
- BackupError
- SecurityError
- ValidationError

### 32.2 エラー表示

- ユーザー向けメッセージ
- 技術的なエラー情報
- 再試行の可否
- 復旧方法
- 必要に応じた設定画面への誘導

ユーザー向け表示と
開発者向けログを分離する。

### 32.3 ログ管理

OSLogを利用する。

ログレベル：

- debug
- info
- notice
- error
- fault

機密情報をログへ含めない。

---

## 33. パフォーマンス設計

### 33.1 起動性能

目標：

- 通常起動2秒以内
- ローカル音楽の再生開始1秒以内

重い処理は画面表示後に実行する。

### 33.2 データ取得

- ページ単位の取得
- 必要なデータのみ取得
- 遅延読み込み
- 適切なインデックス
- 不要な繰り返し取得の防止
- 一括処理

SwiftDataの対応範囲に応じて
検索・インデックス方式を決定する。

### 33.3 画像管理

- サムネイル生成
- NSCacheの利用
- 遅延読み込み
- 表示サイズに応じた画像生成
- 不要キャッシュの削除

### 33.4 メモリ管理

- 大容量ファイルの分割処理
- ストリーミング処理
- 不要なWebViewの解放
- 音声バッファの適切な管理
- メモリ警告への対応
- 不要なTaskのキャンセル

### 33.5 バッテリー管理

- 不要なポーリングを避ける
- イベント駆動を優先する
- 重い解析を必要時のみ実行する
- 解析結果を再利用する
- スペクトラム描画の更新頻度を調整する
- バックグラウンド時の不要処理を停止する

### 33.6 性能測定

利用技術：

- Xcode Instruments
- Time Profiler
- Allocations
- Energy Log
- Memory Graph
- XCTest Performance Tests

---

## 34. テスト設計

### 34.1 単体テスト

Swift Testingを利用する。

対象：

- シャッフルアルゴリズム
- 再生キュー
- 設定優先順位
- プレイリスト操作
- 重複検知
- ファイル名検証
- 検索正規化
- スマートプレイリスト条件
- バックアップ情報検証

### 34.2 統合テスト

対象：

- SwiftDataとRepository
- ファイル保存とデータベース登録
- ダウンロードからライブラリ登録
- 編集から書き出し
- バックアップから復元
- スキーマ移行
- ファイル操作失敗からの復旧

### 34.3 UIテスト

XCTestを利用する。

対象：

- タブ切り替え
- 音楽再生操作
- プレイリスト作成
- 楽曲移動
- 楽曲検索
- 設定変更
- テーマ変更
- ゴミ箱復元

### 34.4 実機テスト

対象：

- バックグラウンド再生
- ロック画面操作
- Bluetooth
- AirPlay
- イヤホン切断
- Web動画との連携
- バックグラウンドダウンロード
- 長時間再生
- バッテリー消費
- 大量データ
- 容量不足
- 強制終了
- アプリ更新
- 署名更新

### 34.5 テストデータ

- 自作音源
- 利用許可のある音源
- 自作動画
- テスト用メタデータ
- テスト用データベース

個人的な音楽・動画は
公開リポジトリへ登録しない。

必要なテスト用ファイルは
.gitignoreの例外設定を個別に検討する。

---

## 35. インストール・署名設計

### 35.1 基本方針

- 無料のApple Accountを第一候補とする
- SideStoreを第一候補とする
- 初回セットアップはMacを利用する
- 通常利用はiPhoneのみで完結させる
- 維持費0円を目指す

### 35.2 自動署名更新案

1. 深夜にショートカットを実行する
2. 必要なVPNへ接続する
3. SideStoreの署名更新を実行する
4. 更新結果を確認する
5. 必要に応じて再試行する
6. VPNを切断する
7. 失敗時に通知する

実際に利用可能なアクションや
VPN方式は導入時点の仕様を確認する。

### 35.3 検証項目

- 初回インストール
- 無料署名の有効期限
- 手動更新
- 自動更新
- ロック中の自動実行
- VPN接続・切断
- 更新失敗時の通知
- 署名期限切れからの復旧
- アプリ更新時のデータ保持
- Mac停止状態での14日間検証

### 35.4 アプリ更新

署名更新とアプリ本体の更新を区別する。

アプリ本体の更新には
新しいビルドの作成が必要となる。

Bundle Identifierや署名条件の変更による
データ消失リスクを検証する。

詳細はsigning-guide.mdに記載する。

---

## 36. iOS拡張機能

### 36.1 WidgetKit

候補：

- 現在の再生情報
- 最近再生した楽曲
- お気に入り
- プレイリストへのアクセス

### 36.2 App Intents

候補：

- 楽曲検索
- プレイリストを開く
- 再生開始
- 再生停止
- シャッフル再生

### 36.3 Core Spotlight

候補：

- 楽曲検索
- アーティスト検索
- アルバム検索
- プレイリスト検索

ユーザー設定で無効化できるようにする。

### 36.4 CarPlay

必要な権限と
無料署名環境での利用可否を検証する。

実現できない場合は
Bluetoothや標準再生操作を代替とする。

---

## 37. コーディング規約

### 37.1 命名規則

- 型名：UpperCamelCase
- 変数名：lowerCamelCase
- 関数名：lowerCamelCase
- Protocol名：役割が分かる名称
- ファイル名：主要な型名と一致させる

### 37.2 ファイル分割

- 一つのファイルに責務を集中させすぎない
- 大規模なViewは分割する
- 共通処理は再利用する
- 不要な抽象化を避ける
- 循環依存を避ける

### 37.3 安全性

- 不要な強制アンラップを避ける
- エラーを握りつぶさない
- 適切なアクセス制御を利用する
- 非同期処理のキャンセルを考慮する
- メモリリークを防止する

### 37.4 コメント

処理内容だけでなく、
必要に応じて設計理由を記載する。

複雑な仕様や技術的制約は
設計書または決定記録へ残す。

---

## 38. GitHub開発管理

### 38.1 ブランチ

- main
- feature/Issue番号-機能名
- fix/Issue番号-修正内容
- refactor/Issue番号-変更内容
- docs/Issue番号-文書名

### 38.2 コミット規約

- feat：機能追加
- fix：不具合修正
- docs：ドキュメント変更
- refactor：リファクタリング
- test：テスト追加・変更
- chore：開発環境・設定変更
- perf：性能改善
- style：コード書式変更

### 38.3 開発フロー

1. Issue作成
2. 要件確認
3. ブランチ作成
4. 実装
5. テスト
6. コミット
7. Pull Request作成
8. レビュー
9. mainへマージ
10. マージ後の動作確認
11. Issue完了

### 38.4 CI

GitHub Actionsの利用を検討する。

対象候補：

- ビルド
- 単体テスト
- コード品質確認
- 機密情報混入の確認

macOSランナーの利用条件や
無料利用枠を確認してから導入する。

有料CIを必須としない。

---

## 39. 技術的リスク

| リスク | 対応方針 |
|---|---|
| 無料署名の期限切れ | 自動更新検証・復旧手順 |
| SideStoreの仕様変更 | 代替インストール方法の検討 |
| iOSの仕様変更 | OS更新時の実機検証 |
| Webメディア検知の制限 | 対応可能な範囲で実装 |
| Web動画制御の制限 | 手動操作などの代替手段 |
| バックグラウンド制限 | 処理状態保存・再開 |
| 非対応コーデック | 追加ライブラリの検証 |
| 関連楽曲の誤検知 | ユーザー確認・自動削除禁止 |
| 音声解析の処理負荷 | 分割処理・キャッシュ |
| 大容量ファイル | ストリーミング処理 |
| データベース破損 | バックアップ・修復 |
| ファイルとDBの不整合 | 操作記録・復旧処理 |
| アプリ削除によるデータ消失 | 外部バックアップ |
| 無料署名の権限制限 | 標準機能による代替 |
| 外部ライブラリの保守停止 | 依存最小化・抽象化 |
| 無料サービスの有料化 | ローカル処理・代替案 |

---

## 40. 技術検証の管理

技術検証の結果はIssueまたは
docs/decisions/へ記録する。

記録項目：

- 検証目的
- 検証環境
- 使用技術
- 実装方法
- 検証手順
- 検証結果
- 問題点
- 採用可否
- 代替案
- 今後の対応

技術選定の変更理由を残す。

実現できない機能についても
理由を記録せずに削除しない。

---

## 41. 関連ドキュメント

- README.md
- docs/requirements.md
- docs/architecture.md
- docs/database.md
- docs/ui-design.md
- docs/design-system.md
- docs/roadmap.md
- docs/signing-guide.md
- docs/backup-guide.md
- docs/testing.md
- docs/decisions/

---

## 42. 設計変更管理

本書は現時点での技術設計案とする。

実装・実機検証の結果に応じて更新する。

変更時は以下を確認する。

- 要件定義との整合性
- 既存機能への影響
- データ互換性
- パフォーマンス
- セキュリティ
- 維持費
- テストへの影響
- 長期的な保守性

---

Bell — Simple to use. Powerful when needed.
