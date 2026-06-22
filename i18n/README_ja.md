<p align="center">
  <a href="https://grok-automation.com?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=grok-automation-extension&amp;utm_content=ja">
    <img src="../assets/grok-automation-banner.webp" alt="Grok Automation Chrome extension — batch-generate AI images and videos on grok.com and auto-download results" width="100%">
  </a>
</p>

[![Chrome Web Store からインストール](https://img.shields.io/badge/⬇_Install-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/grok-automation-%E2%80%94-batch-p/cgnllmfkfodlkpppgdofknpkephlmgoj?hl=ja)
[![公式サイト](https://img.shields.io/badge/🌐_Website-grok--automation.com-blue?style=for-the-badge)](https://grok-automation.com?utm_source=github&utm_medium=readme&utm_campaign=grok-automation-extension&utm_content=ja)

# 🚀 Grok 自動化 — 一括プロンプト＆自動ダウンロード

> **数百件の Grok プロンプトを自動運転で実行。** grok.com で AI 画像と動画を一括生成し、すべての結果を手間なくダウンロードできます。

**言語:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · **日本語** · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

---

**Grok Automation** は、**grok.com** をハンズフリーの **一括画像・動画ジェネレーター**に変える Chrome 拡張機能です。プロンプトを 1 件ずつ入力する代わりに、リスト全体を貼り付けて **Run** を押すだけ。拡張機能が各プロンプトを自動送信し、Grok の生成完了を待ち、自動でアップスケールして、すべてのファイルを整理されたプロジェクトフォルダーに保存します。

サムネイル、ショート動画、ゲームアセット、広告クリエイティブなど、AI コンテンツを大量に制作する方にとって、**Grok Automation** は繰り返しのクリック作業を一掃します。バッチ全体をキューに入れたら、あとは席を立つだけです。

- 🌐 **公式サイト:** [grok-automation.com](https://grok-automation.com?utm_source=github&utm_medium=readme&utm_campaign=grok-automation-extension&utm_content=ja)
- 🧩 **インストール:** [Chrome Web Store の Grok Automation](https://chromewebstore.google.com/detail/grok-automation-%E2%80%94-batch-p/cgnllmfkfodlkpppgdofknpkephlmgoj?hl=ja)

---

## ✨ 主な機能

* **🚀 一括プロンプト自動化:** 100 件以上のプロンプトを 1 回の実行でキューに登録。拡張機能が各プロンプトを Grok に自動送信し、生成を最初から最後まで処理します。
* **🎬 テキストから動画への自動化:** テキスト説明を動画へ一括変換。**Concat モード**で複数のシーンを 1 本の連続クリップにつなげられます。
* **🖼️ 画像から動画:** 静止画から始めて、Grok が動きを加えてダイナミックな動画を作成します。
* **🧩 素材から動画:** 複数のコンポーネント画像やキャラクター画像を 1 本のアニメーション動画に組み合わせます。
* **🖼️ テキストから画像の一括生成:** **5 つのアスペクト比**（16:9、9:16、1:1、2:3、3:2）で、多数の画像を一度に生成します。
* **🔄 画像から画像への変換:** 既存の画像をテキストプロンプトでリスタイル・強化します。
* **⚡ 同時実行 1〜6 プロンプト:** 複数のプロンプトを並列実行し、大量のバッチをより速く完了させます。
* **⏱️ 長いキューに対応するスマートディレイ:** プロンプト間のペースを適応的に調整し、大規模なジョブでも Grok のレート制限内に収めます。
* **⬆️ 自動アップスケール＆自動ダウンロード:** 結果を自動でアップスケールし、クリック不要でパソコンに保存します。
* **📂 プロジェクトフォルダー＋キャラクター自動マッチ:** ダウンロードをプロジェクトごとのサブフォルダーに振り分け、プロンプト内のファイル名と一致するキャラクター画像を自動で添付します。
* **📊 リアルタイムのキューモニター:** Chrome の **Side Panel**（サイドパネル）で、ビジュアルなステータスバーと実行中プロンプト一覧により進捗をライブで確認できます。
* **🌐 多言語対応 UI:** お使いの言語で拡張機能を利用できます。

---

## 🎯 どんな人に向いている？

| クリエイター | Grok Automation の活用方法 |
| :--- | :--- |
| **🎥 YouTube クリエイター** | サムネイルや B ロール用クリップを 1 回の実行で一括生成。 |
| **📱 ショート動画制作者** | テキストから動画で TikTok / Reels / Shorts 用のシーンを大量に制作。 |
| **🎮 インディーゲーム＆アプリ開発者** | 画像やアニメーションの大規模なアセットライブラリを高速に構築。 |
| **📈 マーケティング＆広告クリエイティブチーム** | キャンペーン用の A/B クリエイティブバリエーションを大量生産。 |

---

## 🎬 生成モード

Grok Automation は **Grok の 5 つの生成モード**すべてに対応しています。

1. **テキストから画像** — テキストプロンプトから画像を生成します。
2. **テキストから動画** — テキストプロンプトから動画を生成します（Concat モード対応）。
3. **画像から動画** — 静止画のスタート画像にアニメーションを加えます。
4. **素材から動画** — 複数のコンポーネント画像／キャラクター画像をまとめてアニメーション化します。
5. **画像から画像** — 既存の画像をプロンプトで変換します。

---

## 📥 インストール

### Chrome Web Store（推奨）

1. Chrome Web Store の [Grok Automation のページ](https://chromewebstore.google.com/detail/grok-automation-%E2%80%94-batch-p/cgnllmfkfodlkpppgdofknpkephlmgoj?hl=ja)を開きます。
2. **Chrome に追加**をクリックします。
3. すばやくアクセスできるよう、拡張機能のアイコンをツールバーにピン留めします。

Chrome および Chromium ベースのブラウザ（Edge、Brave など）で動作します。

---

## 📖 ユーザーガイド

### はじめに

1. **Grok にアクセスします。** [grok.com/imagine](https://grok.com/imagine) を開き、Grok アカウントにサインインしていることを確認します。
2. **拡張機能を開きます。** Chrome のツールバーにある Grok Automation のアイコンをクリックします（アクセスしやすいようピン留めしておきましょう）。
3. **バッチを設定します。** **Control** タブで次の項目を設定します。
   - **Concurrent Prompts** — 同時に実行するプロンプト数（1〜6）。
   - **Prompt Delay** — レート制限を管理するための、送信間の待機時間。
   - **Save to Folder** — このプロジェクトのダウンロード先サブフォルダー名。
   - **Auto-download / Auto-upscale** — ハンズフリー保存のオン／オフ切り替え。
4. **モードを選びます** — テキストから画像、テキストから動画、画像から動画、素材から動画、または画像から画像。
5. **プロンプトを貼り付けて Run をクリックします。**

### 1. テキストから動画モード

1. **Text to Video** を選択します。
2. 入力ボックスにプロンプトを入力します（各プロンプトは**空行**で区切ります）。
3. または **Upload** をクリックして、`.txt` ファイルからプロンプトリストを読み込みます。
4. **Run** をクリックしてバッチを開始します。

**プロンプト例:**
```
ネオンの光が雨に反射する、未来的なサイバーパンクの街。
カメラが狭い路地を滑るように進んでいく。

桜の花びらが池に舞い落ちる、静かな日本庭園。
水面下を泳ぐ錦鯉へとゆっくりズームしていく。
```

### 2. 画像から動画モード

1. **Frame to Video** を選択します。
2. ソース画像をアップロード、またはドラッグ＆ドロップします。
3. プロンプトを入力します（空行で区切られたブロックごとに 1 件）。
4. **Run** をクリックして各フレームをアニメーション化します。

### 3. 素材から動画モード

1. **Ingredients to Video** を選択します。
2. アニメーション化したいコンポーネント画像やキャラクター画像をアップロードします。
3. プロンプトを入力します（空行で区切ります）。
4. 必要に応じて **Auto-add character images** を有効にすると、プロンプト内のキャラクター名と一致するファイル名の画像を自動で添付できます。
5. **Run** をクリックします。

### 4. テキストから画像モード

1. **Text to Image** を選択します。
2. 詳細な画像の説明を入力します。
3. **Aspect Ratio**（16:9、9:16、1:1、2:3、3:2）を選びます。
4. **Run** をクリックして一括生成します。

### 5. 画像から画像モード

1. **Image to Image** を選択します。
2. 変換するソース画像をアップロードします。
3. プロンプトを入力します（空行で区切ります）。
4. 必要に応じて **Auto-add character images** を有効にすると、ファイル名でマッチングできます。
5. **Run** をクリックします。

---

## ⚙️ 設定

**Settings** タブを開いて、ワークフローを自分好みに調整できます。

| 設定項目 | 説明 |
| :--- | :--- |
| **Default Mode** | デフォルトで開く生成モード。 |
| **Default Aspect Ratio** | 16:9、9:16、1:1、2:3、または 3:2。 |
| **Concurrent Prompts** | 同時に実行するプロンプト数（1〜6）。 |
| **Smart / Random Delay** | レート制限を避けるための、プロンプト間の待機時間。 |
| **Auto-Upscale** | 保存前に結果を自動でアップスケールします。 |
| **Auto-Download** | 完成した画像／動画をパソコンに自動保存します。 |
| **Save to Folder** | プロジェクトごとのカスタムサブフォルダー名。 |
| **Auto Change File Name** | ダウンロードを自動でリネームして整理された状態を保ちます。 |
| **Auto-add Character Images** | 素材から動画／画像から画像で、ファイル名によって画像をプロンプトにマッチングします。 |
| **Max Retries on Failure** | 生成に失敗した際の再試行回数。 |
| **Language** | 拡張機能の UI 言語を切り替えます。 |

---

## 💡 ヒント＆ベストプラクティス

1. **同時実行は少なめから始めましょう。** まず同時実行 1 プロンプトから始め、お使いのアカウントが対応できる範囲を見極めながら少しずつ増やします。
2. **レート制限に達したら？** Settings の **Smart / Random Delay** を増やしましょう。
3. **具体的なプロンプトを書きましょう。** 詳細な説明ほど良い結果が得られます。プロンプト同士は必ずわかりやすい空行で区切ってください。
4. **フォルダーで整理しましょう。** **Save to Folder** を使って、各プロジェクトのダウンロードをまとめておきましょう。
5. **キャラクター名でファイルを命名しましょう。** `hero.png` / `villain.jpg` のようなファイル名を使い、**Auto-add character images** を有効にすると自動でマッチングされます。
6. **Concat でシーンをつなげましょう。** テキストから動画の **Concat モード**を使えば、複数のプロンプトを 1 本の連続した動画につなぎ合わせられます。
7. **あとは席を立つだけ。** 自動ダウンロードをオンにしてキューを実行すれば、バッチ全体がハンズフリーで完了します。

---

## ❓ よくある質問

**Grok Automation とは？**
Grok（grok.com）を自動化する Chrome 拡張機能です。プロンプトを 1 件ずつ送信する代わりに、AI 画像や動画を一括生成して自動でダウンロードできます。

**Grok Imagine でも使えますか？**
はい。[grok.com/imagine](https://grok.com/imagine) での Grok の画像・動画生成向けに作られています。

**Grok で画像を一括生成できますか？**
はい。プロンプトのリストを貼り付けると、拡張機能がそれらを順番に（または並列で）送信し、すべての結果を保存します。

**何件のプロンプトをキューに入れられますか？**
1 回の実行で 100 件以上のプロンプトをキューに登録できます。長いバッチでもスマートディレイがレート制限を管理します。

**データは安全ですか？**
はい。自動化はお使いのブラウザ内でローカルに実行されます。プロンプト、画像、アカウントデータがアップロードまたは収集されることはありません。**プライバシーとデータ**をご覧ください。

**Grok Automation は xAI と提携していますか？**
いいえ。Grok Automation は独立したサードパーティ製ツールであり、xAI Corp. と提携・推奨・後援の関係にはありません。「Grok」は xAI の商標です。

**料金はいくらですか？**
Grok Automation は早期アクセス段階です。現在のプランと料金については [grok-automation.com](https://grok-automation.com?utm_source=github&utm_medium=readme&utm_campaign=grok-automation-extension&utm_content=ja) をご覧ください。

---

## 🔧 トラブルシューティング

| 問題 | 解決方法 |
| :--- | :--- |
| **拡張機能が有効にならない** | [grok.com/imagine](https://grok.com/imagine) を開いているか確認し、ページを再読み込みしてください。 |
| **生成エラーが出る** | Grok が混雑している可能性があります。拡張機能は **Max Retries** の設定に従って自動的に再試行します。 |
| **ダウンロードが機能しない** | Chrome の設定で「ダウンロード前に各ファイルの保存場所を確認する」を**オフ**にしてください。 |
| **ログインが必要** | Grok アカウントにサインインしているか確認してください。 |
| **画像が足りない** | 画像から動画では、プロンプト数に見合うだけの画像をアップロードしてください。 |

---

## 🔒 プライバシーとデータ

* **ローカル処理:** すべての自動化ロジックはお使いのブラウザ内でローカルに実行されます。
* **データ収集なし:** プロンプト、画像、アカウントデータが当社のサーバーにアップロードまたは保存されることは一切ありません。
* **安全な保存:** 設定はお使いのブラウザのローカルストレージにのみ保存されます。

---

## 📞 サポート

- 🌐 **公式サイト＆ドキュメント:** [grok-automation.com](https://grok-automation.com?utm_source=github&utm_medium=readme&utm_campaign=grok-automation-extension&utm_content=ja)
- 🧩 **Chrome Web Store:** [Grok Automation のページ](https://chromewebstore.google.com/detail/grok-automation-%E2%80%94-batch-p/cgnllmfkfodlkpppgdofknpkephlmgoj?hl=ja)

---

## ⚖️ 免責事項

Grok Automation は独立したブラウザ拡張機能であり、**xAI Corp. と提携・推奨・後援の関係にはありません。**「Grok」および関連するマークは、それぞれの所有者の商標です。本拡張機能は grok.com の利用規約に従ってご利用ください。

---

<p align="center">
  <a href="https://grok-automation.com?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=grok-automation-extension&amp;utm_content=ja"><b>🚀 grok-automation.com で始めましょう</b></a>
</p>
