# Explorer++R — 全機能切り分け表 (2026-12-08)

Claude 席の停止を受けて、本家 Explorer++ の全機能を小さな自己完結ピースに
切り分けた。各ピースが1実装単位（1仕様ファイル＝1投函）。依存のあるものは
依存先のピース番号を明記。状態: ✅実装済(コードのみ) / 📄仕様あり未実装 /
⬜仕様これから / ⏸後回し確定。

ティア表記は実装席ルーティング用: **Neon** = 不変条件が多く逸脱が事故になる
もの、**Hydrogen** = 機械的・定型的なもの。

## 既存ピース

| # | ピース | 仕様 | 状態 | ティア |
|---|--------|------|------|--------|
| P1 | rawthumb — RAF/TIFF系RAW埋め込みJPEG抽出 | spec-rawthumb.md | ✅ | Neon |
| P2 | shell — IShellFolder列挙・表示名・ソート | spec-m1-shell.md | ✅ | Neon |
| P3 | thumbs — 並列サムネ＋優先度キュー＋ディスクキャッシュ | spec-thumbs.md | ✅ | Neon |
| P4 | ui M1 — 窓・タブ・リストビュー・アドレスバー(表示) | spec-ui-m1.md | 📄 Claude停止で未完 | Neon |
| P5 | fileops — IFileOperation/クリップボード/シェルコンテキストメニュー | spec-fileops.md | 📄 Claude停止で未完 | Neon |

## M1 完成に要るピース（最優先バッチ）

| # | ピース | 仕様 | 依存 | ティア |
|---|--------|------|------|--------|
| A1 | watcher — SHChangeNotify変更監視（未知イベントで落ちない、本家PORT #1） | spec-shell-watcher.md | P2 | Neon |
| A2 | settings — 設定ストア（INI形式、EXPLORERPP_CONFIG対応、原子セーブ） | spec-settings.md | — | Neon |
| A3 | session — セッション復元（タブ/履歴/窓状態、版数付き） | spec-session.md | A2 | Hydrogen |
| A4 | cmdline — コマンドライン解析（パス複数、--select、新規窓） | spec-cmdline.md | — | Hydrogen |
| A5 | icons — シェルアイコン＋オーバーレイ＋システムイメージリスト供給 | spec-icons.md | P2 | Neon |
| A6 | ci — WindowsビルドCI＋リリース（NoBeggingCal型） | spec-ci.md | 全体 | Hydrogen |

## M2 拡張（サムネ本線）

| # | ピース | 仕様 | 依存 | ティア |
|---|--------|------|------|--------|
| B1 | rawthumb-cr3 — CR3 (ISO-BMFF) 埋め込み抽出 | spec-rawthumb-cr3.md | P1 | Neon |
| B2 | thumbs-large — 大/特大サムネサイズ対応（本家 3edb0b1） | spec-thumbs-large.md | P3 | Hydrogen |
| B3 | preview — プレビュー表示窓（埋め込みJPEGの実サイズ表示） | spec-preview.md | P1,P3 | Hydrogen |

## M3（タブと操作の完成）

| # | ピース | 仕様 | 依存 | ティア |
|---|--------|------|------|--------|
| C1 | tree — 左ツリーペイン（独自実装、本家の完成は待たない） | spec-tree.md | P2,A5 | Neon |
| C2 | addressbar — 編集/補完/ドロップ対応の本実装 | spec-addressbar.md | P4 | Neon |
| C3 | dnd — ドラッグ&ドロップ（非フォルダへのドロップ、修飾キー制御） | spec-dnd.md | P5 | Neon |
| C4 | rename — インラインリネーム＋一括リネーム（/N連番・/L・/U、本家4084bd3） | spec-rename.md | P4,P5 | Neon |
| C5 | newitem — 新規作成メニュー＋プロパティ表示＋ドライブのリネーム | spec-newitem.md | P5 | Hydrogen |
| C6 | tabs-advanced — 閉じるボタン/複製/ロック/カスタム名/タブ検索ダイアログ | spec-tabs-advanced.md | P4,A3 | Hydrogen |
| C7 | menus — メニューバー/ツールバー/アクセラレータ一式 | spec-menus.md | P4 | Hydrogen |
| C8 | view — 列設定/ソート/グループ化/列自動サイズ | spec-view.md | P4 | Neon |
| C9 | multiwindow — 複数ウィンドウ＋起動時フォルダセット指定 | spec-multiwindow.md | P4,A3,A4 | Hydrogen |

## core 機能群

| # | ピース | 仕様 | 依存 | ティア |
|---|--------|------|------|--------|
| D1 | bookmarks — ブックマークモデル/保存/ツールバー＋ドロップダウン | spec-bookmarks.md | A2 | Hydrogen |
| D2 | history — 全体履歴＋頻出場所メニュー（Goメニュー） | spec-history.md | A3 | Hydrogen |
| D3 | filter — ワイルドカードフィルタ＋カラールール | spec-filter.md | P4 | Hydrogen |
| D4 | search — フォルダ内検索＋検索タブ | spec-search.md | P2,P4 | Neon |
| D5 | special — 特殊フォルダ/仮想フォルダへの貼り付け等の汎用化 | spec-special.md | P5 | Neon |

## 見た目と仕上げ

| # | ピース | 仕様 | 依存 | ティア |
|---|--------|------|------|--------|
| E1 | darkmode — ダークモード＋フォント/ズーム（Ctrl+±） | spec-darkmode.md | P4 | Hydrogen |
| E2 | options — オプション画面（一般/表示/ファイル/詳細/既定） | spec-options.md | A2,P4 | Hydrogen |
| E3 | dialogs — 一括リネームUI/フィルタ/結合・分割・完全削除/アプリ編集/About | spec-dialogs.md | C4,D3 | Hydrogen |
| E4 | i18n — 文字列テーブル＋日本語訳 | spec-i18n.md | 全UI | Hydrogen |
| E5 | shell-integration — 既定のファイルマネージャ登録等 | spec-shell-integration.md | A4 | Neon |
| E6 | filetools — ファイル結合/分割/完全削除（DestroyFiles相当） | spec-filetools.md | P5 | Neon |

## Fバッチ: 本家とのギャップ解消（2026-12-10、実機並走比較から）

詳細は docs/gap-list-2026-12-10.md。部品はあるが本体ウィンドウが抱えていない統合ギャップが中心。

| # | ピース | 仕様 |
|---|--------|------|
| F1 | window-chrome — メインウィンドウのレイアウト/ホスティング（ツールバー・ツリー・各バーの受け皿） | spec-window-chrome.md |
| F2 | bookmarks-ui — ブックマークのメニュー/バー/追加・整理ダイアログ | spec-bookmarks-ui.md |
| F3 | menus-full — 選択/操作/ウィンドウ メニューの追加 | spec-menus-full.md |
| F4 | drives-bar — ドライブ文字バー | spec-drives-bar.md |
| F5 | statusbar-full — ステータスバー（選択合計/空き容量）＋情報ストリップ | spec-statusbar-full.md |
| F6 | icons-perfile — ファイル毎アイコンの是正（zip/exe/lnk） | spec-icons-perfile.md |

## 後回し確定

- プラグインAPI互換 — ⏸ 対象外（本家チェックリスト未解決の問い #4 のまま）
- フォルダサイズ表示 — ⏸ 本家が表示窓から削除（2026 bde6c8c）。代替が固まるまで入れない
- demosaic フォールバック — ⏸ M4以降の検討事項

## 投函順の原則

1. Aバッチ（M1完成）→ P4/P5 の未完分と並行
2. Bバッチ（売りの強化）
3. C/Dバッチ（0.1.0 の中身）
4. Eバッチ（仕上げ）
各ピースは単独でビルド検証可能な単位に保つ。配線（モジュール同士の接続）は
メイン側の一括ビルド時に行う。
