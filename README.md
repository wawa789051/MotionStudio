[README.md](https://github.com/user-attachments/files/36042624/README.md)
<div align="center">

<img src="assets/leverse_wordmark.png" alt="LeVERs'E Motion Studio" width="560">

# Motion Studio

**After Effects / AviUtl 風の、軽量モーショングラフィックス編集ソフト**

made by **LeVERs'E**

![platform](https://img.shields.io/badge/platform-Windows-0A0712?style=flat-square)
![framework](https://img.shields.io/badge/.NET-10%20/%20WinForms-4F7BFF?style=flat-square)
![version](https://img.shields.io/badge/version-1.0.1-22E0D6?style=flat-square)

</div>

---

## 概要

Motion Studio は、キーフレームでアニメーションを作る Windows 向けのモーショングラフィックス編集ソフトです。
図形・テキスト・画像・手描きのパス（線）を並べ、位置・スケール・回転・不透明度などをキーフレームで動かして、
PNG 連番や MP4 として書き出せます。コンポジションを重ねたマルチシーン構成、カメラ、エフェクト、
手描き線の「描いて消す」アニメなど、本格的な演出を軽快な動作で作れます。

プロジェクトは `.mtst`（JSON 形式）で保存され、起動時に GitHub のリリースから自動で更新を確認します。

---

## 主な機能

- **コンポジション** — 解像度 / fps / 長さ / 背景色。コンポを入れ子にしたマルチシーン構成
- **レイヤー** — 長方形 / 楕円 / スター / テキスト / 画像 / パス（手描き線）。種類は後から変更可
- **トランスフォーム** — 位置 X/Y・スケール・回転・不透明度（すべてキーフレーム対応）
- **キーフレーム補間** — リニア / 加速 / 減速 / イージーイーズ / ホールド、
  さらに **ループ・ランダム**（ループ / 往復 / ランダム移動：範囲と速さを指定）
- **パス（線）** — 自由に点を打って描画。角 / 滑らかを全体・点ごとに切り替え。
  **「線を描く」「線を消す（なぞって戻る）」** などの描画アニメ
- **文字をパスに変換** — テキストを線でなぞり描きするアニメに
- **エフェクト** — 塗り / 線 / ドロップシャドウ / **モーションブラー（強度指定可）**
- **ゆれ・振動** — レイヤーを揺らすアニメ、文字だけに付く **「ずっとバラバラに揺れる」**（揺れ幅指定可）
- **カメラ** — 3D的な奥行き・パン・ズーム、**視差（parallax）** 付きのカメラ移動
- **レイヤー操作** — Z（前後）の並び替え（パスにも対応）、Ctrl+クリックで **ソロ表示**
- **プレビュー** — ドラッグ移動（再生中は自動キーフレーム）、**Ctrl+ホイールで拡大縮小**、グリッド / 三分割ガイド
- **書き出し** — PNG 連番 / MP4（`ffmpeg` が PATH にある場合）/ 静止画
- **自動アップデート** — 新しいリリースを検知して案内

---

## スクリーンショット

<!-- 画像を assets/ に置いて差し替えてください -->
<div align="center">
<img src="assets/screenshot.png" alt="Motion Studio screenshot" width="820">
</div>

---

## インストール（通常の使い方）

1. [**Releases**](../../releases/latest) ページを開く
2. `MotionStudio_Setup_X.Y.Z.exe` をダウンロード
3. ダウンロードした exe をダブルクリックしてインストール
4. スタートメニューまたはデスクトップの **Motion Studio** から起動

> 以降のバージョンアップは、起動時にアプリが自動で確認して案内します。

### ⚠ ウイルス対策ソフト / SmartScreen の警告について

このインストーラーは**コード署名証明書を付けていない個人開発ソフト**のため、
Windows SmartScreen や Norton などが「発行元不明」として警告を出すことがあります（**誤検知**で、ウイルスではありません）。

- **SmartScreen の青い画面** … 「詳細情報」→「実行」で進めます
- **Norton などがファイルを隔離する場合** … 検疫から復元し、`MotionStudio_Setup_*.exe` と
  インストール先フォルダを**除外（例外）リストに追加**してください

気になる場合は、下の「ソースからビルド」で自分の PC 上でビルドして使うこともできます。

---

## 動作環境

- Windows 10 / 11（64bit）
- MP4 書き出しを使う場合のみ **ffmpeg**（PATH に通しておく）

---

## ソースからビルド（開発者向け）

```bash
# 1. 取得
git clone https://github.com/wawa789051/MotionStudio.git
cd MotionStudio

# 2. 実行（.NET 10 SDK が必要）
dotnet run --project MotionStudio
```

または **Visual Studio 2022 以降**で `MotionStudio.sln` を開き、`▶ 開始`（F5）で実行します。

### インストーラーを作る
リポジトリ直下の `build_setup.bat` をダブルクリックすると、
バージョンを自動で上げて `MotionStudio_Setup_X.Y.Z.exe` を生成します。

```bat
build_setup.bat          :: パッチ +1 (1.0.1 -> 1.0.2)
build_setup.bat minor    :: マイナー +1 (1.0.2 -> 1.1.0)
build_setup.bat major    :: メジャー +1 (1.1.0 -> 2.0.0)
build_setup.bat 1.2.3    :: 指定のバージョンに設定
```

---

## 使い方 / ショートカット

| キー | 動作 | キー | 動作 |
|---|---|---|---|
| `Space` | 再生 / 停止 | `←` `→` | 1フレーム移動 |
| `Shift+←/→` | 10フレーム移動 | `Home` / `End` | 先頭 / 末尾 |
| `J` / `K` | 前後のキーフレームへ | `F9` | イージーイーズ |
| `Delete` | 削除 | `Ctrl+D` | 複製 |
| `Ctrl+T` | テキスト追加 | `Ctrl+K` | コンポ設定 |
| `Ctrl+S` | 保存 | `Ctrl+M` | 書き出し |
| `Ctrl+ホイール` | プレビュー拡大縮小 | `Shift+クリック` | パスに点を追加 |

---

## プロジェクトファイル（.mtst）

`.mtst` は人間が読める **JSON** です。コンポジション・レイヤー・キーフレーム・エフェクトがそのまま保存され、
バージョン間で互換を保つよう読み込み時に値を補正します。

---

## クレジット

**Motion Studio** — developed by **LeVERs'E**

<div align="center">
<img src="assets/leverse_github_circle.png" alt="LeVERs'E" width="72">
</div>
