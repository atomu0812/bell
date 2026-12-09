# Bell データベース設計書

- プロジェクト名：Bell
- バージョン：1\.0
- ステータス：設計段階
- 開発者：atomu0812
- 関連資料：requirements\.md / architecture\.md

---

## 1\. データベース設計方針

### 1\.1 基本方針

- SwiftDataを利用する
- データは原則として端末内で管理する
- 外部データベースを使用しない
- 専用サーバーを使用しない
- オフラインで利用できる構造とする
- データの重複を最小限にする
- データの整合性を維持する
- データ消失を防止する
- 将来的な機能追加に対応する
- スキーマ変更時も既存データを維持する
- 音楽・動画の実ファイルはFileManagerで管理する
- データベースにはファイル情報と相対パスを保存する

### 1\.2 使用技術

|分類      |使用技術                     |
|--------|-------------------------|
|データベース  |SwiftData                |
|ファイル管理  |FileManager              |
|基本設定    |UserDefaults / AppStorage|
|機密情報    |Keychain                 |
|ハッシュ計算  |CryptoKit                |
|非同期処理   |Swift Concurrency        |
|スキーマ管理  |VersionedSchema          |
|マイグレーション|SchemaMigrationPlan      |

### 1\.3 データ保存の分類

SwiftData：

- 楽曲情報
- プレイリスト
- 再生履歴
- 再生キュー
- ダウンロード情報
- 編集プロジェクト
- ブラウザ情報
- 複雑な設定情報
- バックアップ情報

FileManager：

- 音楽ファイル
- 動画ファイル
- ジャケット画像
- 歌詞ファイル
- 音声解析データ
- 波形データ
- 編集用素材
- バックアップファイル

UserDefaults / AppStorage：

- 初期画面
- 基本テーマ
- 表示設定
- スキップ秒数
- 各種機能の有効・無効設定
- その他の単純な設定値

Keychain：

- 暗号化鍵
- 必要な認証情報
- セキュリティ関連情報

---

## 2\. 共通データ設計

### 2\.1 主キー

原則としてUUIDを使用する。

- id：UUID
- 一意性を保証する
- 作成後は変更しない
- ファイル名や外部サービスのIDに依存しない

### 2\.2 日時

必要なモデルに以下を設ける。

- createdAt：Date
- updatedAt：Date

日時はDate型で保存し、
表示時に端末のタイムゾーンを適用する。

### 2\.3 データ型

|データ型    |用途         |
|--------|-----------|
|UUID    |識別子        |
|String  |文字列        |
|Int     |件数・順序      |
|Int64   |ファイルサイズ・転送量|
|Double  |再生時間・音量・類似度|
|Bool    |有効・無効      |
|Date    |日時         |
|Data    |小規模なバイナリ情報 |
|Enum    |状態・分類      |
|Optional|未設定・不明な情報  |

### 2\.4 単位

- 再生時間：秒
- 編集位置：秒またはCMTime相当の有理数
- ファイルサイズ：Byte
- ビットレート：bps
- サンプリングレート：Hz
- 音量ゲイン：dB
- 類似度：0\.0から1\.0
- 進捗：0\.0から1\.0

画面表示時に必要な単位へ変換する。

### 2\.5 リレーション

SwiftDataのRelationshipを利用する。

- 一対一
- 一対多
- 多対多
- 自己参照

多対多の関係では必要に応じて
中間モデルを使用する。

以下のID項目は論理的な関連を示す。
実装時はSwiftDataのリレーションとして
表現することを優先する。

IDとリレーションを無条件に二重保存しない。

### 2\.6 Enum管理

永続化するEnumには
安定した識別値を使用する。

表示名の変更によって
保存データが破損しないようにする。

未知の値を読み込んだ場合の
代替処理を設ける。

---

## 3\. モデル一覧

### 3\.1 Media：7モデル

1. Track
2. MediaFile
3. Artist
4. Album
5. Artwork
6. Lyrics
7. SourceReference

### 3\.2 Library：6モデル

8. Playlist
9. PlaylistEntry
10. Folder
11. SmartRule
12. Tag
13. TrackTag

### 3\.3 Playback：6モデル

14. PlaybackHistory
15. PlaybackQueue
16. QueueEntry
17. PlaybackState
18. PlaybackBookmark
19. PlaybackProfile

### 3\.4 Download：4モデル

20. DownloadJob
21. AudioFingerprint
22. TrackRelation
23. ConversionJob

### 3\.5 Editor：4モデル

24. EditProject
25. EditClip
26. EditEffect
27. EditRevision

### 3\.6 Browser：6モデル

28. BrowserTab
29. BrowserTabGroup
30. Bookmark
31. BookmarkFolder
32. BrowserHistory
33. BrowserSiteSetting

### 3\.7 Settings：6モデル

34. EQPreset
35. OutputProfile
36. ThemePreset
37. HomeSection
38. PinnedItem
39. SettingsRevision

### 3\.8 Maintenance：4モデル

40. BackupRecord
41. TrashEntry
42. DiagnosticRecord
43. FileOperation

合計：43モデル候補

実装時に必要に応じて
モデルの統合・分割・追加を行う。

---

## 4\. Mediaモデル

### 4\.1 Track

音楽・動画の論理的な管理単位。

|項目                  |型      |初期値・説明       |
|--------------------|-------|-------------|
|id                  |UUID   |自動生成         |
|title               |String |楽曲名          |
|normalizedTitle     |String |検索用楽曲名       |
|mediaType           |Enum   |audio / video|
|artistID            |UUID?  |アーティスト       |
|albumID             |UUID?  |アルバム         |
|artworkID           |UUID?  |ジャケット        |
|preferredMediaFileID|UUID?  |優先再生ファイル     |
|genre               |String?|ジャンル         |
|releaseYear         |Int?   |発売年          |
|trackNumber         |Int?   |トラック番号       |
|discNumber          |Int?   |ディスク番号       |
|duration            |Double |再生時間         |
|isFavorite          |Bool   |false        |
|rating              |Int    |0            |
|notes               |String?|メモ           |
|playCount           |Int    |0            |
|skipCount           |Int    |0            |
|totalPlayTime       |Double |0            |
|lastPlayedAt        |Date?  |最終再生日時       |
|addedAt             |Date   |登録日時         |
|excludeFromShuffle  |Bool   |false        |
|excludeFromHistory  |Bool   |false        |
|isHidden            |Bool   |false        |
|isTrashed           |Bool   |false        |
|createdAt           |Date   |作成日時         |
|updatedAt           |Date   |更新日時         |

制約：

- ratingは0から5
- durationは0以上
- playCountは0以上
- skipCountは0以上
- 優先再生ファイルは自身に所属するものに限定する
- ゴミ箱内の楽曲は通常検索から除外する

リレーション：

- Artist：多対一
- Album：多対一
- MediaFile：一対多
- Artwork：多対一
- Lyrics：一対多
- PlaylistEntry：一対多
- PlaybackHistory：一対多
- TrackTag：一対多

### 4\.2 MediaFile

実際の音楽・動画ファイルを管理する。

|項目               |型      |初期値・説明   |
|-----------------|-------|---------|
|id               |UUID   |自動生成     |
|trackID          |UUID   |所属Track  |
|relativePath     |String |相対パス     |
|originalFileName |String |元ファイル名   |
|fileExtension    |String |拡張子      |
|mimeType         |String?|MIME Type|
|containerFormat  |String?|コンテナ形式   |
|audioCodec       |String?|音声コーデック  |
|videoCodec       |String?|動画コーデック  |
|fileSize         |Int64  |ファイル容量   |
|duration         |Double |再生時間     |
|bitrate          |Int?   |ビットレート   |
|sampleRate       |Double?|サンプリングレート|
|channels         |Int?   |チャンネル数   |
|bitDepth         |Int?   |ビット深度    |
|width            |Int?   |動画幅      |
|height           |Int?   |動画高さ     |
|frameRate        |Double?|フレームレート  |
|sha256           |String?|ファイルハッシュ |
|isLossless       |Bool?  |ロスレス判定   |
|isOriginal       |Bool   |元ファイル判定  |
|parentMediaFileID|UUID?  |変換元ファイル  |
|fileStatus       |Enum   |available|
|createdAt        |Date   |作成日時     |
|updatedAt        |Date   |更新日時     |

fileStatus：

- available
- missing
- corrupted
- processing
- trashed

一つのTrackに複数のMediaFileを関連付けられる。

例：

- オリジナル動画
- 抽出した音声
- 高音質版
- 軽量版
- 形式変換後のファイル

独立した楽曲として管理する場合は
別のTrackを作成する。

### 4\.3 Artist

|項目            |型      |初期値・説明  |
|--------------|-------|--------|
|id            |UUID   |自動生成    |
|name          |String |アーティスト名 |
|normalizedName|String |検索用名称   |
|sortName      |String?|並べ替え用名称 |
|artworkID     |UUID?  |アーティスト画像|
|notes         |String?|メモ      |
|isFavorite    |Bool   |false   |
|createdAt     |Date   |作成日時    |
|updatedAt     |Date   |更新日時    |

リレーション：

- Track：一対多
- Album：一対多

同名アーティストを
名称だけで強制的に統合しない。

### 4\.4 Album

|項目             |型      |初期値・説明|
|---------------|-------|------|
|id             |UUID   |自動生成  |
|title          |String |アルバム名 |
|normalizedTitle|String |検索用名称 |
|artistID       |UUID?  |アーティスト|
|artworkID      |UUID?  |ジャケット |
|releaseYear    |Int?   |発売年   |
|genre          |String?|ジャンル  |
|isFavorite     |Bool   |false |
|notes          |String?|メモ    |
|createdAt      |Date   |作成日時  |
|updatedAt      |Date   |更新日時  |

リレーション：

- Artist：多対一
- Track：一対多

### 4\.5 Artwork

|項目           |型      |初期値・説明|
|-------------|-------|------|
|id           |UUID   |自動生成  |
|originalPath |String |元画像   |
|processedPath|String?|加工済み画像|
|sourceType   |Enum   |取得方法  |
|sourceURL    |String?|取得元URL|
|width        |Int?   |画像幅   |
|height       |Int?   |画像高さ  |
|fileSize     |Int64  |容量    |
|sha256       |String?|画像ハッシュ|
|cropX        |Double?|切り抜き位置|
|cropY        |Double?|切り抜き位置|
|cropWidth    |Double?|切り抜き幅 |
|cropHeight   |Double?|切り抜き高さ|
|scale        |Double |1.0   |
|isManual     |Bool   |手動設定判定|
|createdAt    |Date   |作成日時  |
|updatedAt    |Date   |更新日時  |

sourceType：

- manual
- embedded
- sourceThumbnail
- webSearch
- generatedCollage

画像取得優先順位：

1. 手動設定
2. 埋め込み画像
3. 保存元サムネイル
4. Web検索
5. デフォルトジャケット

デフォルトジャケットは
画像ファイルとして保存する必要はない。

実画像が存在しない場合のみ、
以下のデザインを描画する。

- ダークパープルのグラデーション
- 開始色：\#291438
- 終了色：\#7538A3
- 白色の音符
- 角丸の正方形

手動設定画像は自動取得で上書きしない。

複数モデルから参照されている画像は
参照がなくなるまで削除しない。

### 4\.6 Lyrics

|項目                |型      |初期値・説明        |
|------------------|-------|--------------|
|id                |UUID   |自動生成          |
|trackID           |UUID   |対象楽曲          |
|lyricsType        |Enum   |plain / synced|
|content           |String?|歌詞本文          |
|relativePath      |String?|歌詞ファイル        |
|language          |String?|言語            |
|offsetMilliseconds|Int    |0             |
|sourceURL         |String?|取得元           |
|isManual          |Bool   |手動設定判定        |
|createdAt         |Date   |作成日時          |
|updatedAt         |Date   |更新日時          |

通常歌詞とLRC同期歌詞に対応する。

歌詞本文または歌詞ファイルの
少なくとも一方を保持する。

### 4\.7 SourceReference

|項目          |型      |初期値・説明   |
|------------|-------|---------|
|id          |UUID   |自動生成     |
|trackID     |UUID   |対象楽曲     |
|mediaFileID |UUID?  |対象ファイル   |
|sourceType  |Enum   |取得方法     |
|sourceURL   |String?|保存元URL   |
|pageURL     |String?|WebページURL|
|sourceTitle |String?|元タイトル    |
|sourceDomain|String?|ドメイン     |
|importedAt  |Date   |取得日時     |
|createdAt   |Date   |作成日時     |

sourceType：

- webDownload
- filesImport
- shareImport
- audioExtraction
- conversion
- editorExport
- backupRestore

認証情報や一時的な秘密トークンを
通常の保存元URLに含めない。

---

## 5\. Libraryモデル

### 5\.1 Playlist

|項目             |型      |初期値・説明|
|---------------|-------|------|
|id             |UUID   |自動生成  |
|name           |String |名前    |
|normalizedName |String |検索用名称 |
|descriptionText|String?|説明    |
|folderID       |UUID?  |所属フォルダ|
|artworkID      |UUID?  |ジャケット |
|playlistType   |Enum   |manual|
|colorHex       |String?|カラー   |
|category       |String?|カテゴリー |
|position       |Int    |並び順   |
|sortType       |Enum   |manual|
|sortAscending  |Bool   |true  |
|isPinned       |Bool   |false |
|isHidden       |Bool   |false |
|lastPlayedAt   |Date?  |最終再生日時|
|lastTrackID    |UUID?  |最終再生楽曲|
|lastPosition   |Double |0     |
|createdAt      |Date   |作成日時  |
|updatedAt      |Date   |更新日時  |

playlistType：

- manual
- smart
- system

リレーション：

- PlaylistEntry：一対多
- SmartRule：一対多
- Folder：多対一
- Artwork：多対一

プレイリスト削除時に
元の音楽・動画ファイルを削除しない。

### 5\.2 PlaylistEntry

TrackとPlaylistの中間モデル。

|項目        |型   |初期値・説明|
|----------|----|------|
|id        |UUID|自動生成  |
|playlistID|UUID|プレイリスト|
|trackID   |UUID|楽曲    |
|position  |Int |並び順   |
|addedAt   |Date|追加日時  |

制約：

- playlistIDとtrackIDの組み合わせを一意にする
- 同じプレイリストへの重複登録を防止する
- 異なるプレイリストへの登録は許可する
- 並び順を保持する

楽曲を複数プレイリストに登録しても
MediaFileは複製しない。

複合一意制約はSwiftDataの対応状況に応じて
スキーマまたはRepositoryで保証する。

### 5\.3 Folder

|項目            |型      |初期値・説明|
|--------------|-------|------|
|id            |UUID   |自動生成  |
|name          |String |フォルダ名 |
|parentFolderID|UUID?  |親フォルダ |
|artworkID     |UUID?  |画像    |
|colorHex      |String?|カラー   |
|position      |Int    |並び順   |
|isPinned      |Bool   |false |
|isHidden      |Bool   |false |
|isLocked      |Bool   |false |
|createdAt     |Date   |作成日時  |
|updatedAt     |Date   |更新日時  |

自己参照による階層構造を採用する。

制約：

- 自身を親に指定しない
- 子孫フォルダを親に指定しない
- 循環参照を防止する

フォルダ削除時は
所属プレイリストの処理方法を確認する。

### 5\.4 SmartRule

|項目             |型      |初期値・説明           |
|---------------|-------|-----------------|
|id             |UUID   |自動生成             |
|playlistID     |UUID   |対象プレイリスト         |
|parentRuleID   |UUID?  |親条件              |
|ruleType       |Enum   |group / condition|
|field          |Enum?  |対象項目             |
|comparison     |Enum?  |比較方法             |
|value          |String?|比較値              |
|valueType      |Enum?  |値の型              |
|logicalOperator|Enum?  |AND / OR         |
|position       |Int    |条件順序             |
|createdAt      |Date   |作成日時             |
|updatedAt      |Date   |更新日時             |

条件候補：

- artist
- album
- genre
- tag
- rating
- playCount
- lastPlayedAt
- addedAt
- duration
- fileFormat
- bitrate
- isFavorite
- isLossless

比較方法：

- equals
- notEquals
- contains
- greaterThan
- lessThan
- between
- withinLastDays
- isEmpty

条件値は型に応じて検証する。

条件の入れ子とAND・ORに対応する。

スマートプレイリストは
保存された条件から動的に楽曲を取得する。

### 5\.5 Tag

|項目            |型      |初期値・説明|
|--------------|-------|------|
|id            |UUID   |自動生成  |
|name          |String |タグ名   |
|normalizedName|String |検索用名称 |
|colorHex      |String?|カラー   |
|position      |Int    |並び順   |
|createdAt     |Date   |作成日時  |
|updatedAt     |Date   |更新日時  |

正規化後の同名タグについて
重複登録を防止する。

### 5\.6 TrackTag

TrackとTagの中間モデル。

|項目       |型   |初期値・説明|
|---------|----|------|
|id       |UUID|自動生成  |
|trackID  |UUID|楽曲    |
|tagID    |UUID|タグ    |
|createdAt|Date|作成日時  |

trackIDとtagIDの組み合わせを
一意にする。

---

## 6\. Playbackモデル

### 6\.1 PlaybackHistory

|項目            |型      |初期値・説明    |
|--------------|-------|----------|
|id            |UUID   |自動生成      |
|trackID       |UUID?  |対象楽曲      |
|playlistID    |UUID?  |再生元       |
|mediaFileID   |UUID?  |再生ファイル    |
|titleSnapshot |String |再生時の曲名    |
|artistSnapshot|String?|再生時のアーティスト|
|startedAt     |Date   |再生開始日時    |
|endedAt       |Date?  |再生終了日時    |
|startPosition |Double |開始位置      |
|endPosition   |Double |終了位置      |
|playedDuration|Double |実際の再生時間   |
|playbackRate  |Double |1.0       |
|completed     |Bool   |false     |
|countedAsPlay |Bool   |false     |
|wasSkipped    |Bool   |false     |
|sourceType    |Enum   |再生元       |

再生履歴を基に統計情報を生成する。

楽曲削除後も必要に応じて
履歴のスナップショットを保持する。

履歴記録OFFの場合は登録しない。

### 6\.2 PlaybackQueue

|項目              |型      |初期値・説明|
|----------------|-------|------|
|id              |UUID   |自動生成  |
|name            |String?|キュー名  |
|sourcePlaylistID|UUID?  |再生元   |
|currentEntryID  |UUID?  |現在の項目 |
|shuffleEnabled  |Bool   |false |
|repeatMode      |Enum   |off   |
|shuffleCycle    |Int    |0     |
|isActive        |Bool   |false |
|createdAt       |Date   |作成日時  |
|updatedAt       |Date   |更新日時  |

repeatMode：

- off
- all
- one

元のプレイリストとは
独立した再生キューを管理する。

### 6\.3 QueueEntry

|項目                  |型    |初期値・説明|
|--------------------|-----|------|
|id                  |UUID |自動生成  |
|queueID             |UUID |所属キュー |
|trackID             |UUID |対象楽曲  |
|mediaFileID         |UUID?|優先ファイル|
|position            |Int  |現在の順序 |
|originalPosition    |Int  |元の順序  |
|isPlayed            |Bool |false |
|isTemporarilySkipped|Bool |false |
|playedCycle         |Int? |再生済み周回|
|addedAt             |Date |追加日時  |

シャッフル時は
元のプレイリストを変更しない。

手動でキューに追加した同一楽曲は
別のQueueEntryとして扱える。

### 6\.4 PlaybackState

|項目            |型     |初期値・説明|
|--------------|------|------|
|id            |UUID  |自動生成  |
|queueID       |UUID? |現在のキュー|
|queueEntryID  |UUID? |現在の項目 |
|trackID       |UUID? |現在の楽曲 |
|mediaFileID   |UUID? |再生ファイル|
|position      |Double|0     |
|playbackRate  |Double|1.0   |
|volumeGain    |Double|0dB   |
|wasPlaying    |Bool  |false |
|repeatMode    |Enum  |off   |
|shuffleEnabled|Bool  |false |
|updatedAt     |Date  |更新日時  |

アプリ全体で有効な再生状態を
原則として一つ管理する。

再起動時に前回の再生位置を復元する。

wasPlayingがtrueであっても
起動時の自動再生設定を優先する。

### 6\.5 PlaybackBookmark

|項目         |型      |初期値・説明|
|-----------|-------|------|
|id         |UUID   |自動生成  |
|trackID    |UUID   |対象楽曲  |
|mediaFileID|UUID?  |対象ファイル|
|name       |String |名前    |
|position   |Double |再生位置  |
|notes      |String?|メモ    |
|createdAt  |Date   |作成日時  |
|updatedAt  |Date   |更新日時  |

再生位置は対象ファイルの
再生時間以内とする。

### 6\.6 PlaybackProfile

|項目                  |型      |初期値・説明 |
|--------------------|-------|-------|
|id                  |UUID   |自動生成   |
|scopeType           |Enum   |適用範囲   |
|trackID             |UUID?  |楽曲別    |
|playlistID          |UUID?  |プレイリスト別|
|outputProfileID     |UUID?  |出力機器別  |
|eqPresetID          |UUID?  |EQプリセット|
|playbackRate        |Double?|再生速度   |
|volumeGain          |Double?|音量ゲイン  |
|startPosition       |Double?|開始位置   |
|endPosition         |Double?|終了位置   |
|normalizationEnabled|Bool?  |音量均一化  |
|gaplessEnabled      |Bool?  |ギャップレス |
|crossfadeEnabled    |Bool?  |クロスフェード|
|crossfadeDuration   |Double?|フェード時間 |
|silenceSkipEnabled  |Bool?  |無音スキップ |
|effectsConfiguration|Data?  |音響設定   |
|createdAt           |Date   |作成日時   |
|updatedAt           |Date   |更新日時   |

scopeType：

- global
- output
- playlist
- track

未設定の項目は
下位優先順位の設定を継承する。

設定優先順位：

1. 安全性に関する制限
2. 一時的な再生設定
3. 楽曲別設定
4. プレイリスト別設定
5. 出力機器別設定
6. 全体設定

---

## 7\. Downloadモデル

### 7\.1 DownloadJob

|項目                    |型      |初期値・説明       |
|----------------------|-------|-------------|
|id                    |UUID   |自動生成         |
|sourceURL             |String |保存元          |
|pageURL               |String?|Webページ       |
|title                 |String |ファイル名候補      |
|mediaType             |Enum   |audio / video|
|outputFormat          |String?|保存形式         |
|qualityMode           |Enum   |original     |
|targetBitrate         |Int?   |ビットレート       |
|targetSampleRate      |Double?|サンプリングレート    |
|targetChannels        |Int?   |チャンネル数       |
|targetResolution      |String?|動画画質         |
|status                |Enum   |queued       |
|progress              |Double |0            |
|downloadedBytes       |Int64  |0            |
|totalBytes            |Int64? |総転送量         |
|priority              |Int    |優先順位         |
|retryCount            |Int    |0            |
|maxRetries            |Int    |3            |
|taskIdentifier        |Int?   |URLSession識別子|
|sessionIdentifier     |String?|セッション識別子     |
|resumeDataPath        |String?|再開データ        |
|temporaryPath         |String?|一時ファイル       |
|destinationPlaylistIDs|Data?  |登録先ID一覧      |
|resultTrackID         |UUID?  |保存後の楽曲       |
|resultMediaFileID     |UUID?  |保存後のファイル     |
|scheduledAt           |Date?  |予約日時         |
|wifiOnly              |Bool   |false        |
|errorCode             |String?|エラーコード       |
|errorMessage          |String?|エラー情報        |
|createdAt             |Date   |作成日時         |
|startedAt             |Date?  |開始日時         |
|completedAt           |Date?  |完了日時         |
|updatedAt             |Date   |更新日時         |

status：

- queued
- downloading
- paused
- waitingForNetwork
- verifying
- awaitingUserDecision
- converting
- importing
- completed
- failed
- cancelled

progressは0\.0から1\.0とする。

転送進捗を過剰な頻度で
データベースへ書き込まない。

再開用データは
削除可能なキャッシュから分離する。

### 7\.2 AudioFingerprint

|項目              |型      |初期値・説明   |
|----------------|-------|---------|
|id              |UUID   |自動生成     |
|trackID         |UUID   |対象楽曲     |
|mediaFileID     |UUID   |対象ファイル   |
|algorithm       |String |解析方式     |
|algorithmVersion|String |方式バージョン  |
|fingerprintPath |String?|特徴量ファイル  |
|fingerprintData |Data?  |小規模特徴量   |
|sourceHash      |String?|元ファイルハッシュ|
|duration        |Double |解析時間     |
|sampleRate      |Double?|解析周波数    |
|analysisStatus  |Enum   |pending  |
|analyzedAt      |Date?  |解析日時     |
|createdAt       |Date   |作成日時     |
|updatedAt       |Date   |更新日時     |

解析方式の変更や
元ファイルの変更時は再解析する。

大容量の特徴量は
ファイルとして保存する。

### 7\.3 TrackRelation

楽曲同士の重複・関連性を管理する。

|項目             |型      |初期値・説明   |
|---------------|-------|---------|
|id             |UUID   |自動生成     |
|sourceTrackID  |UUID   |比較元      |
|relatedTrackID |UUID   |比較先      |
|relationType   |Enum   |関連性      |
|confidence     |Double |類似度      |
|detectionMethod|Enum   |検知方法     |
|reviewStatus   |Enum   |pending  |
|matchedStart   |Double?|比較元一致開始位置|
|matchedEnd     |Double?|比較元一致終了位置|
|relatedStart   |Double?|比較先一致開始位置|
|relatedEnd     |Double?|比較先一致終了位置|
|isManual       |Bool   |false    |
|notes          |String?|メモ       |
|createdAt      |Date   |作成日時     |
|updatedAt      |Date   |更新日時     |

relationType：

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

reviewStatus：

- pending
- confirmed
- rejected

制約：

- 自身との関連付けは禁止する
- confidenceは0\.0から1\.0
- 対称的な関係は重複登録を防止する
- 方向性が必要な関係は比較元と比較先を区別する
- 自動検知だけで楽曲を削除しない
- 誤検知の確認結果を保持する

### 7\.4 ConversionJob

|項目               |型      |初期値・説明   |
|-----------------|-------|---------|
|id               |UUID   |自動生成     |
|sourceMediaFileID|UUID?  |変換元      |
|downloadJobID    |UUID?  |元ダウンロード  |
|editProjectID    |UUID?  |元編集プロジェクト|
|outputFormat     |String |出力形式     |
|targetBitrate    |Int?   |ビットレート   |
|targetSampleRate |Double?|サンプリングレート|
|targetChannels   |Int?   |チャンネル数   |
|targetResolution |String?|解像度      |
|targetFrameRate  |Double?|フレームレート  |
|status           |Enum   |queued   |
|progress         |Double |0        |
|outputPath       |String?|出力先      |
|resultMediaFileID|UUID?  |出力ファイル   |
|deleteOriginal   |Bool   |false    |
|errorMessage     |String?|エラー情報    |
|createdAt        |Date   |作成日時     |
|completedAt      |Date?  |完了日時     |
|updatedAt        |Date   |更新日時     |

status：

- queued
- processing
- paused
- completed
- failed
- cancelled

変換成功を確認するまで
元ファイルを削除しない。

---

## 8\. Editorモデル

### 8\.1 EditProject

|項目                 |型     |初期値・説明       |
|-------------------|------|-------------|
|id                 |UUID  |自動生成         |
|name               |String|プロジェクト名      |
|projectType        |Enum  |audio / video|
|artworkID          |UUID? |画像           |
|duration           |Double|編集後の時間       |
|currentRevisionID  |UUID? |現在の編集履歴      |
|outputConfiguration|Data? |出力設定         |
|status             |Enum  |draft        |
|lastEditedAt       |Date  |最終編集日時       |
|createdAt          |Date  |作成日時         |
|updatedAt          |Date  |更新日時         |

status：

- draft
- editing
- exporting
- completed
- failed

元ファイルを変更せず、
編集内容をプロジェクトとして保存する。

### 8\.2 EditClip

|項目             |型      |初期値・説明   |
|---------------|-------|---------|
|id             |UUID   |自動生成     |
|projectID      |UUID   |所属プロジェクト |
|mediaFileID    |UUID?  |元ファイル    |
|assetPath      |String?|独立した編集素材 |
|clipType       |Enum   |素材の種類    |
|laneIndex      |Int    |編集レーン    |
|position       |Int    |並び順      |
|sourceStart    |Double |元ファイル開始位置|
|sourceEnd      |Double |元ファイル終了位置|
|timelineStart  |Double |タイムライン位置 |
|playbackRate   |Double |1.0      |
|volumeGain     |Double |0dB      |
|fadeInDuration |Double |0        |
|fadeOutDuration|Double |0        |
|isMuted        |Bool   |false    |
|isSolo         |Bool   |false    |
|isReversed     |Bool   |false    |
|createdAt      |Date   |作成日時     |
|updatedAt      |Date   |更新日時     |

clipType：

- audio
- video
- recording
- silence
- text
- subtitle

制約：

- sourceStartは0以上
- sourceEndはsourceStart以上
- 再生速度は正の値
- タイムライン位置は0以上
- 元ファイルの範囲を超えない

精密な編集位置については
実装時にCMTime相当の保存方式を検討する。

### 8\.3 EditEffect

|項目              |型    |初期値・説明   |
|----------------|-----|---------|
|id              |UUID |自動生成     |
|projectID       |UUID |所属プロジェクト |
|clipID          |UUID?|対象クリップ   |
|effectType      |Enum |エフェクト種類  |
|parameters      |Data |パラメーター   |
|parameterVersion|Int  |設定形式バージョン|
|position        |Int  |適用順序     |
|isEnabled       |Bool |true     |
|createdAt       |Date |作成日時     |
|updatedAt       |Date |更新日時     |

effectType候補：

- equalizer
- compressor
- limiter
- reverb
- echo
- normalize
- noiseReduction
- pitch
- tempo
- stereoWidth
- balance
- vocalSeparation
- brightness
- contrast
- saturation
- crop
- rotation
- flip

パラメーターは型と範囲を検証する。

### 8\.4 EditRevision

|項目              |型      |初期値・説明  |
|----------------|-------|--------|
|id              |UUID   |自動生成    |
|projectID       |UUID   |対象プロジェクト|
|revisionNumber  |Int    |履歴番号    |
|parentRevisionID|UUID?  |前の履歴    |
|actionType      |String |編集操作    |
|snapshotPath    |String?|保存データ   |
|revisionData    |Data?  |編集内容    |
|schemaVersion   |Int    |形式バージョン |
|createdAt       |Date   |作成日時    |

Undo・Redo・自動保存に利用する。

大容量の履歴データは
ファイルとして保存する。

---

## 9\. Browserモデル

### 9\.1 BrowserTab

|項目            |型      |初期値・説明|
|--------------|-------|------|
|id            |UUID   |自動生成  |
|groupID       |UUID?  |タブグループ|
|url           |String?|現在のURL|
|title         |String?|ページ名  |
|faviconPath   |String?|アイコン  |
|position      |Int    |並び順   |
|isActive      |Bool   |false |
|desktopMode   |Bool   |false |
|lastAccessedAt|Date   |最終アクセス|
|createdAt     |Date   |作成日時  |
|updatedAt     |Date   |更新日時  |

通常タブの復元に利用する。

プライベートタブのURLや閲覧状態は
原則として永続化しない。

### 9\.2 BrowserTabGroup

|項目       |型      |初期値・説明|
|---------|-------|------|
|id       |UUID   |自動生成  |
|name     |String |グループ名 |
|colorHex |String?|カラー   |
|position |Int    |並び順   |
|createdAt|Date   |作成日時  |
|updatedAt|Date   |更新日時  |

リレーション：

- BrowserTab：一対多

### 9\.3 Bookmark

|項目         |型      |初期値・説明|
|-----------|-------|------|
|id         |UUID   |自動生成  |
|folderID   |UUID?  |所属フォルダ|
|title      |String |名前    |
|url        |String |URL   |
|faviconPath|String?|アイコン  |
|position   |Int    |並び順   |
|isFavorite |Bool   |false |
|createdAt  |Date   |作成日時  |
|updatedAt  |Date   |更新日時  |

### 9\.4 BookmarkFolder

|項目            |型     |初期値・説明|
|--------------|------|------|
|id            |UUID  |自動生成  |
|name          |String|名前    |
|parentFolderID|UUID? |親フォルダ |
|position      |Int   |並び順   |
|createdAt     |Date  |作成日時  |
|updatedAt     |Date  |更新日時  |

階層構造を採用する。

循環参照を防止する。

### 9\.5 BrowserHistory

|項目       |型      |初期値・説明|
|---------|-------|------|
|id       |UUID   |自動生成  |
|url      |String |URL   |
|title    |String?|ページ名  |
|visitedAt|Date   |閲覧日時  |
|visitType|Enum   |閲覧方法  |

プライベートブラウズ中は
閲覧履歴を登録しない。

認証用の秘密情報を
履歴URLに残さないようにする。

### 9\.6 BrowserSiteSetting

|項目                    |型      |初期値・説明      |
|----------------------|-------|------------|
|id                    |UUID   |自動生成        |
|origin                |String |サイト識別情報     |
|desktopMode           |Bool?  |PC表示        |
|javascriptEnabled     |Bool?  |JavaScript設定|
|contentBlockingEnabled|Bool?  |ブロック設定      |
|autoplayPolicy        |Enum?  |自動再生        |
|mediaPriority         |Enum?  |再生優先        |
|textScale             |Double?|文字サイズ       |
|updatedAt             |Date   |更新日時        |

サイト単位で設定を管理する。

originの正規化と一意性を保証する。

CookieはWKWebsiteDataStoreで管理し、
通常のSwiftDataモデルへ保存しない。

---

## 10\. Settingsモデル

### 10\.1 EQPreset

|項目        |型     |初期値・説明   |
|----------|------|---------|
|id        |UUID  |自動生成     |
|name      |String|プリセット名   |
|eqType    |Enum  |graphic10|
|bandsData |Data  |バンド設定    |
|preampGain|Double|0        |
|isBuiltIn |Bool  |false    |
|isFavorite|Bool  |false    |
|createdAt |Date  |作成日時     |
|updatedAt |Date  |更新日時     |

eqType：

- graphic10
- graphic31
- parametric

バンド設定：

- frequency
- gain
- Q
- filterType
- isEnabled

基本ゲイン範囲：

- \-12dBから\+12dB
- 0\.5dB単位

初期プリセット：

- Flat
- Bass Boost
- Vocal
- Rock
- Pop
- Electronic
- Classical
- Night

組み込みプリセットの変更は
複製して保存する方式を基本とする。

### 10\.2 OutputProfile

|項目             |型      |初期値・説明|
|---------------|-------|------|
|id             |UUID   |自動生成  |
|name           |String |機器名   |
|routeIdentifier|String?|出力識別情報|
|outputType     |Enum   |出力種類  |
|eqPresetID     |UUID?  |EQ設定  |
|volumeGain     |Double |0dB   |
|volumeLimit    |Double?|音量上限  |
|balance        |Double |0     |
|effectsData    |Data?  |音響設定  |
|autoApply      |Bool   |true  |
|lastConnectedAt|Date?  |最終接続  |
|createdAt      |Date   |作成日時  |
|updatedAt      |Date   |更新日時  |

outputType：

- builtInSpeaker
- bluetooth
- wired
- usbDAC
- airPlay
- unknown

出力識別情報は
iOSから取得可能な範囲で管理する。

### 10\.3 ThemePreset

|項目                       |型      |初期値・説明    |
|-------------------------|-------|----------|
|id                       |UUID   |自動生成      |
|name                     |String |テーマ名      |
|appearanceMode           |Enum   |dark      |
|backgroundColor          |String |#09090B   |
|surfaceColor             |String |#18181B   |
|accentColor              |String |#A855F7   |
|secondaryAccentColor     |String |#C084FC   |
|primaryTextColor         |String |#F4F4F5   |
|secondaryTextColor       |String |#A1A1AA   |
|wallpaperPath            |String?|壁紙        |
|wallpaperBlur            |Double |0         |
|wallpaperOpacity         |Double |1.0       |
|playerBackground         |String?|プレイヤー背景   |
|miniPlayerBackground     |String?|ミニプレイヤー背景 |
|tabBarBackground         |String?|タブ背景      |
|cardBackground           |String?|カード背景     |
|defaultArtworkStart      |String |#291438   |
|defaultArtworkEnd        |String |#7538A3   |
|defaultArtworkSymbol     |String |music.note|
|defaultArtworkSymbolColor|String |#FFFFFF   |
|appIconName              |String?|アイコン名     |
|isBuiltIn                |Bool   |false     |
|createdAt                |Date   |作成日時      |
|updatedAt                |Date   |更新日時      |

appearanceMode：

- dark
- light
- system

テーマの変更は
実際のジャケット画像に影響させない。

アプリアイコンは
事前に組み込んだ画像から選択する。

### 10\.4 HomeSection

|項目           |型    |初期値・説明  |
|-------------|-----|--------|
|id           |UUID |自動生成    |
|sectionType  |Enum |セクション種類 |
|position     |Int  |並び順     |
|isEnabled    |Bool |項目ごとの初期値|
|displayStyle |Enum |表示形式    |
|itemLimit    |Int? |表示件数    |
|configuration|Data?|追加設定    |
|updatedAt    |Date |更新日時    |

sectionType：

- resumePlayback
- pinnedItems
- recentlyPlayed
- recentlyAdded
- recommendations
- quickAccess
- mostPlayed
- statistics
- recentVideos
- favoriteArtists
- favoriteAlbums
- unplayed
- longTimeNotPlayed
- downloads
- editProjects
- storage

初期表示ON：

- resumePlayback
- pinnedItems
- recentlyPlayed
- recentlyAdded
- recommendations
- quickAccess

その他は初期表示OFFとする。

### 10\.5 PinnedItem

|項目        |型   |初期値・説明|
|----------|----|------|
|id        |UUID|自動生成  |
|targetType|Enum|対象種類  |
|targetID  |UUID|対象ID  |
|position  |Int |並び順   |
|createdAt |Date|作成日時  |

targetType：

- track
- playlist
- folder
- artist
- album
- bookmark
- editProject

対象種類と対象IDの組み合わせで
参照先を管理する。

対象削除時に無効な参照を残さない。

### 10\.6 SettingsRevision

|項目           |型     |初期値・説明 |
|-------------|------|-------|
|id           |UUID  |自動生成   |
|category     |String|設定カテゴリー|
|settingKey   |String|設定項目   |
|previousValue|Data? |変更前    |
|newValue     |Data? |変更後    |
|valueType    |String|値の型    |
|changedAt    |Date  |変更日時   |

設定変更履歴に利用する。

パスワードや暗号化鍵などの
機密情報は記録しない。

---

## 11\. Maintenanceモデル

### 11\.1 BackupRecord

|項目               |型      |初期値・説明  |
|-----------------|-------|--------|
|id               |UUID   |自動生成    |
|backupType       |Enum   |バックアップ種類|
|destinationType  |Enum   |保存先     |
|relativePath     |String?|内部保存場所  |
|externalReference|Data?  |外部保存先参照 |
|baseBackupID     |UUID?  |差分元     |
|appVersion       |String |アプリバージョン|
|schemaVersion    |String |DBバージョン |
|formatVersion    |Int    |形式バージョン |
|fileCount        |Int    |ファイル件数  |
|totalSize        |Int64  |合計容量    |
|isEncrypted      |Bool   |false   |
|isCompressed     |Bool   |圧縮設定    |
|checksum         |String?|整合性確認   |
|status           |Enum   |pending |
|errorMessage     |String?|エラー情報   |
|createdAt        |Date   |作成日時    |
|completedAt      |Date?  |完了日時    |

backupType：

- full
- incremental
- metadataOnly

destinationType：

- local
- files
- iCloudDrive
- externalStorage

status：

- pending
- processing
- completed
- failed
- missing

外部保存先はiOSのアクセス権限に従う。

差分バックアップの参照元を
依存関係確認なしに削除しない。

### 11\.2 TrashEntry

|項目                  |型      |初期値・説明 |
|--------------------|-------|-------|
|id                  |UUID   |自動生成   |
|targetType          |Enum   |対象種類   |
|targetID            |UUID   |対象ID   |
|originalPath        |String?|元の場所   |
|trashPath           |String?|ゴミ箱の場所 |
|metadataSnapshot    |Data?  |復元用情報  |
|relationshipSnapshot|Data?  |関連情報   |
|fileSize            |Int64  |容量     |
|deletedAt           |Date   |削除日時   |
|expiresAt           |Date?  |削除期限   |
|status              |Enum   |trashed|

targetType：

- track
- mediaFile
- editProject

status：

- trashed
- restoring
- deleting
- failed

初期保存期間は30日。

無期限の場合はexpiresAtをnilとする。

プレイリスト所属情報や並び順を
可能な範囲で復元する。

### 11\.3 DiagnosticRecord

|項目        |型     |初期値・説明|
|----------|------|------|
|id        |UUID  |自動生成  |
|category  |Enum  |診断分類  |
|severity  |Enum  |重要度   |
|code      |String|診断コード |
|message   |String|診断内容  |
|targetID  |UUID? |対象ID  |
|details   |Data? |補足情報  |
|isResolved|Bool  |false |
|createdAt |Date  |発生日時  |
|resolvedAt|Date? |解決日時  |

category：

- database
- storage
- playback
- download
- conversion
- editor
- backup
- browser
- security
- signing

severity：

- info
- warning
- error
- critical

機密情報や個人情報を記録しない。

### 11\.4 FileOperation

ファイル操作とデータベースの
不整合を防ぐための操作記録。

|項目             |型      |初期値・説明 |
|---------------|-------|-------|
|id             |UUID   |自動生成   |
|operationType  |Enum   |操作種類   |
|targetID       |UUID?  |対象ID   |
|sourcePath     |String?|元ファイル  |
|temporaryPath  |String?|一時ファイル |
|destinationPath|String?|移動先    |
|expectedHash   |String?|期待ハッシュ |
|operationData  |Data?  |復旧用情報  |
|status         |Enum   |pending|
|retryCount     |Int    |0      |
|errorMessage   |String?|エラー情報  |
|createdAt      |Date   |作成日時   |
|updatedAt      |Date   |更新日時   |
|completedAt    |Date?  |完了日時   |

operationType：

- importFile
- moveFile
- copyFile
- replaceFile
- deleteFile
- moveToTrash
- restoreFromTrash
- exportFile
- backup
- restore

status：

- pending
- staged
- fileCompleted
- databaseCompleted
- completed
- rollingBack
- failed

アプリ起動時に未完了操作を確認する。

復旧処理は複数回実行されても
データを破損させない構造とする。

---

## 12\. ER図

### 12\.1 Media・Library

```mermaid
erDiagram
    ARTIST o|--o{ TRACK : artist
    ARTIST o|--o{ ALBUM : albums
    ALBUM o|--o{ TRACK : tracks
    ARTWORK o|--o{ TRACK : artwork
    ARTWORK o|--o{ ALBUM : artwork
    ARTWORK o|--o{ PLAYLIST : artwork
    TRACK ||--o{ MEDIA_FILE : files
    TRACK ||--o{ LYRICS : lyrics
    TRACK ||--o{ SOURCE_REFERENCE : sources
    TRACK ||--o{ PLAYLIST_ENTRY : entries
    PLAYLIST ||--o{ PLAYLIST_ENTRY : contains
    FOLDER o|--o{ PLAYLIST : contains
    FOLDER o|--o{ FOLDER : children
    PLAYLIST ||--o{ SMART_RULE : rules
    TRACK ||--o{ TRACK_TAG : tags
    TAG ||--o{ TRACK_TAG : tracks
```

### 12\.2 Playback

```mermaid
erDiagram
    TRACK o|--o{ PLAYBACK_HISTORY : history
    PLAYLIST o|--o{ PLAYBACK_HISTORY : source
    PLAYBACK_QUEUE ||--o{ QUEUE_ENTRY : entries
    TRACK ||--o{ QUEUE_ENTRY : track
    PLAYBACK_QUEUE o|--o{ PLAYBACK_STATE : state
    TRACK ||--o{ PLAYBACK_BOOKMARK : bookmarks
    TRACK o|--o{ PLAYBACK_PROFILE : settings
    PLAYLIST o|--o{ PLAYBACK_PROFILE : settings
    OUTPUT_PROFILE o|--o{ PLAYBACK_PROFILE : settings
    EQ_PRESET o|--o{ PLAYBACK_PROFILE : equalizer
```

### 12\.3 Download・Analysis

```mermaid
erDiagram
    TRACK ||--o{ AUDIO_FINGERPRINT : analysis
    MEDIA_FILE ||--o{ AUDIO_FINGERPRINT : fingerprint
    TRACK ||--o{ TRACK_RELATION : source
    TRACK ||--o{ TRACK_RELATION : related
    DOWNLOAD_JOB o|--o{ CONVERSION_JOB : conversion
    MEDIA_FILE o|--o{ CONVERSION_JOB : source
    EDIT_PROJECT o|--o{ CONVERSION_JOB : export
```

### 12\.4 Editor

```mermaid
erDiagram
    EDIT_PROJECT ||--o{ EDIT_CLIP : clips
    MEDIA_FILE o|--o{ EDIT_CLIP : source
    EDIT_PROJECT ||--o{ EDIT_EFFECT : effects
    EDIT_CLIP o|--o{ EDIT_EFFECT : effects
    EDIT_PROJECT ||--o{ EDIT_REVISION : revisions
```

### 12\.5 Browser

```mermaid
erDiagram
    BROWSER_TAB_GROUP o|--o{ BROWSER_TAB : tabs
    BOOKMARK_FOLDER o|--o{ BOOKMARK : bookmarks
    BOOKMARK_FOLDER o|--o{ BOOKMARK_FOLDER : children
```

### 12\.6 Settings・Maintenance

```mermaid
erDiagram
    EQ_PRESET o|--o{ OUTPUT_PROFILE : equalizer
    BACKUP_RECORD o|--o{ BACKUP_RECORD : incremental
```

PinnedItem、TrashEntry、FileOperationなどは
対象種類と対象IDによる論理参照を使用する。

これらの参照はRepositoryで整合性を確認する。

ER図は主要な関連を示す概念設計とする。

---

## 13\. 削除ルール

### 13\.1 基本方針

- 不用意な連鎖削除を防止する
- 音楽・動画ファイルの消失を防止する
- 複数モデルからの参照を確認する
- 完全削除前にユーザーへ確認する
- ファイル操作とDB操作を分離して管理する

### 13\.2 削除ルール一覧

|削除対象         |関連データ           |処理方針     |
|-------------|----------------|---------|
|Playlist     |PlaylistEntry   |削除       |
|Playlist     |SmartRule       |削除       |
|Playlist     |Track           |維持       |
|Playlist     |MediaFile       |維持       |
|Folder       |Playlist        |移動・削除を確認 |
|Folder       |子Folder         |移動・削除を確認 |
|Tag          |TrackTag        |削除       |
|Tag          |Track           |維持       |
|Artist       |Track           |関連解除     |
|Album        |Track           |関連解除     |
|Track        |MediaFile       |ゴミ箱経由    |
|Track        |PlaylistEntry   |復元用情報を保存 |
|Track        |PlaybackHistory |関連解除・履歴維持|
|Track        |AudioFingerprint|完全削除時に整理 |
|Track        |TrackRelation   |完全削除時に整理 |
|Track        |PlaybackBookmark|完全削除時に整理 |
|PlaybackQueue|QueueEntry      |削除       |
|EditProject  |EditClip        |削除       |
|EditProject  |EditEffect      |削除       |
|EditProject  |EditRevision    |削除       |
|EditProject  |元MediaFile      |維持       |
|DownloadJob  |保存済みTrack       |維持       |
|Artwork      |参照元             |参照状況を確認  |
|EQPreset     |PlaybackProfile |関連解除・既定値へ|
|EQPreset     |OutputProfile   |関連解除・既定値へ|
|BackupRecord |差分バックアップ        |依存関係を確認  |

### 13\.3 SwiftData削除ルール

利用候補：

- cascade
- nullify
- deny
- noAction

親モデルに完全に所属する
中間モデルなどにはcascadeを検討する。

共有データや重要ファイルについては
Service・Repositoryで明示的に処理する。

ファイルの物理削除を
SwiftDataのcascadeだけに依存させない。

---

## 14\. ファイル保存構成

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

### 14\.1 ファイル名

UUIDを利用した内部ファイル名を採用する。

例：

- Media/Audio/\{UUID\}\.m4a
- Media/Video/\{UUID\}\.mp4
- Artwork/Originals/\{UUID\}\.jpg
- Artwork/Processed/\{UUID\}\.jpg
- Lyrics/\{UUID\}\.lrc
- Analysis/\{UUID\}\.dat
- Projects/\{UUID\}/

元のファイル名は
MediaFileで別途管理する。

### 14\.2 相対パス

データベースに絶対パスを保存しない。

アプリコンテナの変更後も
相対パスからファイルを取得できるようにする。

### 14\.3 キャッシュ

キャッシュ削除対象：

- サムネイル
- 再生成可能な波形
- 不要な一時ファイル
- 再生成可能な解析結果

キャッシュ削除対象外：

- 保存済み音楽
- 保存済み動画
- 元ジャケット画像
- 編集プロジェクト
- 再開に必要な転送データ
- バックアップ
- 復旧用ファイル

---

## 15\. 一意性・整合性制約

### 15\.1 一意性

|モデル               |一意性の対象                           |
|------------------|---------------------------------|
|全モデル              |id                               |
|PlaylistEntry     |playlistID + trackID             |
|TrackTag          |trackID + tagID                  |
|Tag               |normalizedName                   |
|MediaFile         |管理領域内のrelativePath               |
|BrowserSiteSetting|origin                           |
|HomeSection       |sectionType                      |
|PinnedItem        |targetType + targetID            |
|EditRevision      |projectID + revisionNumber       |
|AudioFingerprint  |mediaFileID + algorithm + version|

ファイルハッシュは検索に利用するが、
無条件に一意制約を設定しない。

同じ音源を独立した用途で
管理する可能性を考慮する。

### 15\.2 値の範囲

- rating：0から5
- progress：0\.0から1\.0
- confidence：0\.0から1\.0
- duration：0以上
- fileSize：0以上
- playCount：0以上
- skipCount：0以上
- balance：\-1\.0から1\.0
- opacity：0\.0から1\.0

### 15\.3 参照整合性

- 存在しない楽曲への参照を防止する
- 存在しないファイルへの参照を検知する
- フォルダの循環参照を防止する
- プレイリスト内の重複を防止する
- 削除済み対象へのピン留めを整理する
- 編集素材の参照切れを防止する

---

## 16\. インデックス・検索設計

### 16\.1 インデックス候補

Track：

- normalizedTitle
- artistID
- albumID
- addedAt
- lastPlayedAt
- playCount
- isFavorite
- isTrashed

MediaFile：

- trackID
- sha256
- fileSize
- fileExtension

PlaylistEntry：

- playlistID
- trackID
- position

PlaybackHistory：

- trackID
- startedAt

DownloadJob：

- status
- priority
- createdAt

TrackRelation：

- sourceTrackID
- relatedTrackID
- reviewStatus

TrashEntry：

- expiresAt
- status

SwiftDataの対応OSと実装状況に応じて
利用可能なインデックスを設定する。

すべての項目に無条件で
インデックスを作成しない。

### 16\.2 検索正規化

検索用文字列について
以下の正規化を行う。

- 大文字・小文字
- 全角・半角
- ひらがな・カタカナ
- 空白
- 一部の記号

元の表示名は変更しない。

### 16\.3 ページング

大量データを一度に取得しない。

- FetchDescriptor
- fetchLimit
- fetchOffset
- Predicate
- SortDescriptor

などを利用候補とする。

大量データでの取得速度を測定し、
必要に応じて取得方式を変更する。

---

## 17\. データ集計設計

### 17\.1 再生統計

PlaybackHistoryを
再生統計の基本情報とする。

Trackに保持する以下の値は
高速表示用の集計値として扱う。

- playCount
- skipCount
- totalPlayTime
- lastPlayedAt

履歴削除や統計リセット時には
関連する集計値も適切に更新する。

集計対象となる再生条件は
実装時に定義する。

### 17\.2 プレイリスト集計

集計項目：

- 楽曲数
- 合計再生時間
- 合計ファイル容量
- 再生回数
- 最終再生日時

複数プレイリストに同一楽曲が存在しても、
端末全体の使用容量を二重計上しない。

### 17\.3 ストレージ集計

分類：

- 音楽
- 動画
- ジャケット画像
- 歌詞
- 編集プロジェクト
- 解析データ
- キャッシュ
- バックアップ
- ゴミ箱

実際のファイル容量を基に集計する。

---

## 18\. データ登録・更新処理

### 18\.1 楽曲登録

1. 一時領域へファイルを保存する
2. ファイル形式を確認する
3. ファイル整合性を確認する
4. ハッシュを計算する
5. 重複候補を確認する
6. メタデータを取得する
7. FileOperationを登録する
8. 正式な保存領域へ移動する
9. Trackを登録する
10. MediaFileを登録する
11. 関連情報を登録する
12. 操作完了を記録する

途中で失敗した場合は
操作記録を利用して復旧する。

### 18\.2 プレイリスト移動

1. 対象楽曲を取得する
2. 移動先を確認する
3. 重複登録を確認する
4. 移動先への登録を行う
5. 登録成功を確認する
6. 移動元の登録を解除する
7. Undo用情報を保持する

MediaFileは移動・複製しない。

### 18\.3 ファイル置き換え

1. 新しいファイルを生成する
2. 新しいファイルを検証する
3. 元ファイルを保護する
4. 操作記録を登録する
5. 新しいファイルを配置する
6. データベースを更新する
7. 関連する解析情報を無効化する
8. 完了確認後に不要ファイルを整理する

編集プロジェクトが元ファイルを
参照している場合は保護する。

---

## 19\. ゴミ箱設計

### 19\.1 削除処理

1. 削除対象を確認する
2. 編集プロジェクトの参照を確認する
3. 復元用メタデータを保存する
4. プレイリスト所属情報を保存する
5. FileOperationを登録する
6. ゴミ箱へファイルを移動する
7. isTrashedを更新する
8. TrashEntryを登録する
9. 操作完了を記録する

### 19\.2 復元処理

1. TrashEntryを取得する
2. ファイルの存在を確認する
3. 空き容量を確認する
4. 元の保存場所へ復元する
5. Trackの状態を復元する
6. プレイリスト所属情報を復元する
7. TrashEntryを整理する

既に削除されたプレイリストなどは
無効な参照として復元しない。

### 19\.3 保存期間

- 7日
- 14日
- 30日
- 60日
- 90日
- 無期限

初期設定は30日。

期限経過後の自動削除は
設定された方針に従って実行する。

編集プロジェクトから参照される
重要ファイルは保護する。

---

## 20\. バックアップ・復元設計

### 20\.1 バックアップ対象

- Track
- MediaFile
- Artist
- Album
- Artwork
- Lyrics
- SourceReference
- Playlist
- PlaylistEntry
- Folder
- SmartRule
- Tag
- TrackTag
- PlaybackHistory
- PlaybackQueue
- QueueEntry
- PlaybackState
- PlaybackBookmark
- PlaybackProfile
- DownloadJobの必要情報
- AudioFingerprintの必要情報
- TrackRelation
- EditProject
- EditClip
- EditEffect
- EditRevision
- BrowserTab
- BrowserTabGroup
- Bookmark
- BookmarkFolder
- BrowserSiteSetting
- EQPreset
- OutputProfile
- ThemePreset
- HomeSection
- PinnedItem
- 基本設定
- 音楽・動画ファイル
- ジャケット画像
- 歌詞ファイル
- 編集素材

閲覧履歴やゴミ箱などは
バックアップ対象を選択できる設計を検討する。

### 20\.2 バックアップ対象外

- パスワード
- Apple Account認証情報
- SideStoreペアリングファイル
- 署名用秘密鍵
- Cookie
- 一時的な認証トークン
- プライベートブラウズ情報
- 不要な一時ファイル
- 再生成可能なキャッシュ

### 20\.3 バックアップ形式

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

稼働中のデータベースを
無条件にコピーしない。

整合性のあるスナップショットまたは
バージョン管理された論理エクスポートを利用する。

### 20\.4 復元時のID管理

- 元のUUIDを可能な範囲で維持する
- UUID衝突を検知する
- 必要に応じて新しいUUIDを割り当てる
- ID変換表を作成する
- 関連モデルの参照先を更新する

### 20\.5 復元時の重複管理

- 完全一致ファイルの確認
- ファイルハッシュの比較
- UUIDの比較
- メタデータの比較
- プレイリスト所属情報の統合

RemixやCoverなどは
同一ファイルとして自動統合しない。

### 20\.6 復元の安全性

- 復元前バックアップ
- バージョン確認
- 整合性確認
- 空き容量確認
- 一時領域での検証
- 不正なファイルパスの拒否
- 復元失敗時のロールバック

既存データとの統合を
初期設定とする。

---

## 21\. データベースマイグレーション

### 21\.1 バージョン管理

VersionedSchemaを利用する。

構成候補：

- BellSchemaV1
- BellSchemaV2
- BellSchemaV3
- BellMigrationPlan

初期実装時のスキーマをV1とする。

### 21\.2 マイグレーション方針

- 既存データを維持する
- 追加項目には適切な初期値を設定する
- データ型変更時に変換処理を行う
- 関連モデルの整合性を確認する
- 削除予定項目のデータを必要に応じて移行する

### 21\.3 移行失敗時

- 既存データベースを自動削除しない
- エラー情報を記録する
- セーフモードを検討する
- バックアップから復旧できるようにする
- 必要に応じて旧形式からの復元を行う

### 21\.4 移行テスト

- 旧バージョンからの更新
- 大量データの移行
- 関連データの維持
- ファイルパスの維持
- 途中失敗時の復旧
- バックアップからの復元

---

## 22\. データ整合性チェック

### 22\.1 チェック対象

- 存在しないファイル
- データベース未登録ファイル
- 不正な相対パス
- ファイルハッシュ不一致
- 重複した中間モデル
- 無効なリレーション
- 循環参照
- 不正な再生位置
- 未完了ファイル操作
- 不完全なバックアップ
- 無効な編集素材

### 22\.2 修復方針

- 安全な修復処理を優先する
- 元データを可能な範囲で維持する
- 修復前に必要なバックアップを行う
- 診断結果を記録する
- 重要データの完全削除には確認を求める

孤立ファイルを検知した場合は
即座に完全削除しない。

---

## 23\. セキュリティ設計

- iOS App Sandboxを利用する
- 機密情報はKeychainへ保存する
- 適切なファイル保護設定を利用する
- 不要な外部通信を行わない
- 個人データをログへ出力しない
- Cookieを通常DBへ保存しない
- プライベートブラウズ情報を永続化しない
- バックアップ暗号化に対応する
- 不正なファイルパスを拒否する
- ファイル取り込み時に内容を検証する

バックグラウンド再生と
ファイル保護設定の両立を実機検証する。

Face IDによる画面保護と
ファイル自体の暗号化は区別する。

---

## 24\. パフォーマンス設計

### 24\.1 データベース

- 必要なデータのみ取得する
- ページ単位で取得する
- 適切なインデックスを利用する
- 一括更新を利用する
- 不要なデータベース書き込みを避ける
- 重い集計処理を分離する
- 集計結果を必要に応じてキャッシュする

### 24\.2 ファイル

- 大容量ファイルを分割処理する
- 音楽・動画をDBに直接保存しない
- 画像を表示サイズに応じて縮小する
- 波形データをキャッシュする
- 音声解析結果を再利用する

### 24\.3 非同期処理

- ModelContextのActor境界を管理する
- 重い処理をMainActorで実行しない
- 異なるActor間でモデルを直接共有しない
- UUIDやSendableな値を利用する
- ファイル操作の競合を防止する

---

## 25\. Repository設計

主なRepository候補：

- TrackRepository
- MediaFileRepository
- ArtistRepository
- AlbumRepository
- ArtworkRepository
- LyricsRepository
- PlaylistRepository
- FolderRepository
- TagRepository
- PlaybackRepository
- PlaybackHistoryRepository
- DownloadRepository
- FingerprintRepository
- TrackRelationRepository
- EditorRepository
- BrowserRepository
- BookmarkRepository
- SettingsRepository
- BackupRepository
- TrashRepository
- DiagnosticRepository
- FileOperationRepository

担当：

- データ取得
- データ登録
- データ更新
- データ削除
- 検索
- 並べ替え
- リレーション管理
- 一意性の確認
- データ整合性の確認

一つのモデルにつき必ず一つの
Repositoryを作成する必要はない。

関連する責務を適切にまとめる。

---

## 26\. データベーステスト

### 26\.1 基本テスト

- モデル登録
- モデル更新
- モデル削除
- UUIDの一意性
- 初期値
- Optional項目
- リレーション
- 値の範囲

### 26\.2 ライブラリテスト

- 同一楽曲の複数プレイリスト登録
- プレイリスト内の重複防止
- プレイリスト間の移動
- プレイリスト間のコピー
- プレイリスト削除時の楽曲維持
- フォルダの循環参照防止
- タグ登録
- スマートプレイリスト検索

### 26\.3 再生テスト

- 再生キュー保存
- 再生位置保存
- シャッフル状態復元
- リピート状態復元
- 再生履歴登録
- 履歴記録除外
- 再生統計更新

### 26\.4 ファイルテスト

- ファイル登録
- ファイル移動
- ファイル置き換え
- ハッシュ検証
- ファイル消失検知
- 孤立ファイル検知
- 操作途中での失敗
- アプリ再起動後の復旧

### 26\.5 編集テスト

- 編集プロジェクト保存
- 元ファイル維持
- クリップ順序
- 編集履歴
- Undo・Redo
- 編集素材の参照保護

### 26\.6 バックアップテスト

- フルバックアップ
- 差分バックアップ
- メタデータバックアップ
- 暗号化バックアップ
- 復元
- 選択復元
- データ統合
- UUID衝突
- 重複ファイル
- 破損バックアップ
- 容量不足
- 復元途中の失敗

### 26\.7 大量データテスト

検証用データ件数の候補：

- 1,000楽曲
- 10,000楽曲
- 50,000楽曲
- 100,000件の再生履歴

検索、並べ替え、集計、
スクロール性能を測定する。

これらはテスト条件であり、
アプリの登録件数制限ではない。

---

## 27\. モデル実装優先順位

正式な開発順序はroadmap\.mdに従う。
以下は各モデルの導入時期の目安とする。
依存関係やデータ保護の必要性に応じて先行導入する。

### Phase 00：設計・開発環境構築

- 最小限のテストモデル
- SwiftData永続化検証
- アプリ更新時・署名更新時のデータ保持検証

### Phase 01：アプリ基盤構築

- FileOperation
- BackupRecord（基本バックアップ）
- DiagnosticRecord（基本診断）
- SettingsRevision（設定管理基盤）
- データ永続化・マイグレーション基盤

### Phase 02：基本音楽プレイヤー

- Track
- MediaFile
- Artist
- Album
- Artwork
- PlaybackQueue
- QueueEntry
- PlaybackState
- PlaybackHistory（基本記録）

### Phase 03：ライブラリ・プレイリスト

- Playlist
- PlaylistEntry
- Folder
- SmartRule
- Tag
- TrackTag
- PinnedItem（基本ピン留め）
- TrashEntry（基本ゴミ箱）
- PlaybackProfile（個別設定の基盤）

### Phase 04：ブラウザ

- BrowserTab
- BrowserTabGroup
- Bookmark
- BookmarkFolder
- BrowserHistory
- BrowserSiteSetting

### Phase 05：ダウンロード・ファイル変換

- DownloadJob
- ConversionJob
- SourceReference
- AudioFingerprint
- TrackRelation

### Phase 06：高度な再生機能

- Lyrics
- PlaybackBookmark
- PlaybackProfile（高度な再生設定）
- PlaybackHistory（統計・履歴管理の拡張）
- PlaybackQueue・QueueEntry（高度なキュー管理）

### Phase 07：動画プレイヤー

- Track・MediaFile・Artworkの動画対応拡張
- PlaybackState・PlaybackHistoryの動画対応拡張

### Phase 08：音質・イコライザー

- EQPreset
- OutputProfile
- PlaybackProfile（音質設定の拡張）

### Phase 09：音楽・動画編集

- EditProject
- EditClip
- EditEffect
- EditRevision

### Phase 10：カスタマイズ

- ThemePreset
- HomeSection
- PinnedItem（ホーム画面等への拡張）
- SettingsRevision（設定履歴の拡張）

### Phase 11：データ保護・バックアップ

- BackupRecord（高度なバックアップ・復元）
- TrashEntry（高度なゴミ箱管理）
- DiagnosticRecord（診断・修復の拡張）
- FileOperation（復旧処理の拡張）

### Phase 12：iOS連携

- 既存モデルを利用したiOS連携
- 必要に応じたモデル・スキーマの拡張

### Phase 13：品質改善・完成

- スキーマ最適化
- インデックス調整
- データ整合性確認
- マイグレーション検証
- 大量データテスト

### 27\.1 データ保護の先行実装

データ保護に必要なモデルは
優先順位にかかわらず早期に導入する。

重要な音楽・動画を保存し、日常利用を開始する前に、
外部バックアップ、整合性確認、復元、
アプリ更新時および署名更新時のデータ保持を検証する。

モデルの導入・拡張時には関連するリレーション、
削除ルール、マイグレーションおよびテストを確認する。

---

## 28\. 技術検証項目

- SwiftDataの複合一意制約
- SwiftDataのインデックス
- 大量データの検索性能
- 自己参照リレーション
- 多対多リレーション
- ModelContextの並行処理
- スキーママイグレーション
- バックアップ用スナップショット
- データベース復旧
- ファイル操作の安全性
- 編集位置の精密な保存
- 大容量特徴量の管理
- 外部ストレージ参照
- 無料署名環境でのデータ保持
- アプリ更新時のデータ保持
- バックグラウンド再生とファイル保護

---

## 29\. 関連ドキュメント

- README\.md
- docs/requirements\.md
- docs/architecture\.md
- docs/database\.md
- docs/ui\-design\.md
- docs/design\-system\.md
- docs/roadmap\.md
- docs/signing\-guide\.md
- docs/backup\-guide\.md
- docs/testing\.md
- docs/decisions/

---

## 30\. 設計変更管理

本書は現時点での論理データベース設計とする。

実装時に以下を確認する。

- 要件定義との整合性
- 技術設計との整合性
- SwiftDataの対応状況
- データ型の適切性
- リレーションの適切性
- データ消失のリスク
- パフォーマンス
- セキュリティ
- バックアップ互換性
- マイグレーションへの影響

モデルや項目を変更する場合は
変更理由を記録する。

実装前にすべてのモデルを
一括作成する必要はない。

開発フェーズに応じて段階的に導入する。

---

Bell — Simple to use\. Powerful when needed\.
