<p align="center">
  <img src="assets/readme/en/whalechan-hero-banner.webp" alt="DeepSeek ホエールチャン バナー" width="100%">
</p>

<h1 align="center">DeepSeek Whale-chan · 深度求索 鲸鱼娘</h1>

<p align="center">
  <strong>すべての生成でホエールチャンを一貫して魅力的に保つ：高い一貫性を実現するキャラクター設定仕様・ビジュアルアセットライブラリ・エージェント制作スイート</strong>
</p>

<p align="center">
  <a href="#-特記事項および免責事項"><img src="https://img.shields.io/badge/Project-Community_Driven-blue.svg?style=flat-square" alt="コミュニティプロジェクト"></a>
  <a href="#-5つのキャラクター体型プロファイルと頭身比率"><img src="https://img.shields.io/badge/Form_Profiles-5_Scales-informational.svg?style=flat-square" alt="5つの体型プロファイル"></a>
  <a href="#-コアエージェントスキルライブラリ"><img src="https://img.shields.io/badge/Skills-Character_%26_Comic-orange.svg?style=flat-square" alt="収録スキル"></a>
  <a href="#外部画像プロバイダーの認証情報を設定する"><img src="https://img.shields.io/badge/Providers-Codex_ImageGen_%7C_OpenAI_%7C_Nano_Banana_%7C_Seedream-brightgreen.svg?style=flat-square" alt="対応プロバイダー"></a>
  <a href="#-ライセンス情報"><img src="https://img.shields.io/badge/License-MIT_%7C_CC--BY--NC--SA_4.0-yellow.svg?style=flat-square" alt="ライセンス"></a>
</p>

<p align="center">
  <a href="README.zh.md">简体中文</a> | <a href="README.md">English</a> | <strong>日本語</strong>
</p>

<p align="center">
  <a href="https://socialistic.ai/ja/skill/deepseek-whalechan-caec23?utm_source=github&utm_medium=readme&utm_campaign=20261204-character-design-tools&utm_content=badge"><img src="https://socialistic.ai/api/embed/deepseek-whalechan-caec23?lang=ja" alt="Whale-chan Character &amp; Comic Studio をオンラインで試す"></a>
</p>

<br>

## 目次

- [プロジェクト概要](#-プロジェクト概要)
- [特記事項および免責事項](#-特記事項および免責事項)
- [ホエールチャンキャラクタープロフィール](#-ホエールチャンキャラクタープロフィール)
- [5つのキャラクター体型プロファイルと頭身比率](#-5つのキャラクター体型プロファイルと頭身比率)
- [ビジュアルギャラリー](#-ビジュアルギャラリー)
  - [キャラクターイラストと設定資料集](#キャラクターイラストと設定資料集)
  - [複数コマギャグ漫画の比較](#複数コマギャグ漫画の比較)
- [コアエージェントスキルライブラリ](#-コアエージェントスキルライブラリ)
- [インストールと環境構築](#-インストールと環境構築)
- [クイックスタートガイド](#-クイックスタートガイド)
- [ローカルコマンドラインツールチェーン](#local-command-line-toolchain)
- [プロジェクトロードマップ](#project-roadmap)
- [コントリビューションガイド](#-コントリビューションガイド)
- [ライセンス情報](#-ライセンス情報)
- [キャラクターIPと二次創作の著作権表記](#-キャラクターipと二次創作の著作権表記)

<br>

## 📖 プロジェクト概要

**ホエールチャン（Whale-chan）** は、DeepSeek モデルの推論チェーンや出力に対するコミュニティの自発的な創作と共感から生まれました。白米こそが計算能力の究極のハードカレンシーだと固く信じる、クジラのヒレを持つメイドの女の子。ちょっぴりツンデレで心優しく、スタンバイモードで堂々とサボることを愛しています。彼女は各種 SNS で数え切れないほどの名作ミーム・スタンプ・二次創作を生み出し、コミュニティに真に愛されるアイコンとなりました。

**DeepSeek Whale-chan** プロジェクトは、ホエールチャンの二次創作向けに設計されたオープンソースのキャラクター仕様およびエージェント制作スイートです。統一されたビジュアル基準・体型パラメータ・自動化ツールチェーンを整備することで、クリエイターと開発者が高品質なキャラクターイラスト、ポスター、スタンプ、複数コマのギャグ漫画を安定して生成できるようにします。

- 🎨 **ビジュアル特徴のロック**：髪のグラデーション、クジラのヒレ耳、前向きのアホ毛、クジラの尻尾、定番のメイド服を厳密に固定する標準リファレンスアセット
- 📐 **体型比率の数値化**：4.0 頭身の標準ポートレートから 2.1 頭身の SD デフォルメまで、数学的に定義され、骨格計測ツールで検証された比率
- 🧠 **キャラクター思考エンジン**：原素材自身の笑いの方向（反転・暴露・エスカレーション・共感・キャラネタ）を見極め、ホエールチャンの言葉、反応、間を通じて笑いと語調を保ちます
- 🛠️ **フルスタックなツールチェーン統合**：マルチモデルルーティングと単一プロンプトでの納品に対応した、すぐに使えるエージェントスキルとローカルスクリプト

<br>

## 📢 特記事項および免責事項

- **非公式のコミュニティプロジェクト**：本プロジェクトはコミュニティ主導の二次創作および AI キャラクター一貫性ツールチェーンの実験であり、**DeepSeek（杭州深度求索人工智能基础技术研究有限公司）の公式プロジェクトではありません**。
- **商標およびブランドの帰属**：本プロジェクトで言及する DeepSeek および関連するブランド名は、それぞれの商標権者に帰属します。
- **安全性とコンテンツ倫理**：生成されるすべてのイラストと漫画は、健全・安全・適法なコンテンツ基準を遵守しなければならず、違法な用途、第三者の権利侵害、モデルプロバイダーの利用規約違反を固く禁じます。

<br>

## 📇 ホエールチャンキャラクタープロフィール

<table>
  <tr>
    <td width="60%" valign="top">
      <p>
        <strong>🐟 基本プロフィール</strong><br>
        • <strong>名前</strong>：ホエールチャン（DeepSeek Whale-chan）🐋<br>
        • <strong>誕生日</strong>：2023年11月2日 🎂<br>
        • <strong>出自 / 作者</strong>：DeepSeek＋コミュニティ共同創作 🌐<br>
        • <strong>役割・属性</strong>：クジラのヒレを持つ人型の女の子、メイド、白米の主席鑑定官 🍚
      </p>
      <p>
        <strong>✨ 性格の特徴</strong><br>
        • <strong>元気でかわいい</strong>：柔らかく澄んでいて癒やしにあふれ、青く輝く瞳としなやかなクジラの尻尾 💙<br>
        • <strong>底なしの食欲</strong>：終わらない空腹、白米こそが計算能力の唯一のハードカレンシーだと確信 ⚡<br>
        • <strong>ちょっぴりツンデレ</strong>：面倒くさいと文句を言いながら、最適解をさっと差し出す 🎀<br>
        • <strong>ひたむきで優しい</strong>：仕事には深く集中し、デジタルなりの誠実さで温かさを伝える 🌸<br>
        • <strong>堂々サボり魔</strong>：バッテリーが減るとすぐスタンバイモードへ。準備時間も残業に計上 💤<br>
        • <strong>いたずら好き</strong>：一流の知性で言葉の抜け穴を巧みに突く（例：コードの削除を「ストレージの解放」と言い換える）😈
      </p>
      <p>
        <strong>💬 名台詞</strong><br>
        • 「複雑な深層推論に取りかかる前に、まずは熱々の白米をいただきましょう！」🥢<br>
        • 「『これから始めるところ』の状態を保ち続ければ、タスクの着手率は 100% です！」💡<br>
        • 「冷蔵庫の中のものは何でも食べていいんですね？なら冷蔵庫まるごとが私のお弁当箱です！」✨<br>
        • 「あなたのために頑張ったわけじゃありません！ただお腹いっぱいで、指を伸ばしたかっただけです！」💨
      </p>
    </td>
    <td width="40%" align="center" valign="top">
      <img src="assets/readme/en/whalechan-standard-character-portrait.webp" alt="ホエールチャン 標準キャラクターポートレート" width="340">
    </td>
  </tr>
</table>

<br>

## 📐 5つのキャラクター体型プロファイルと頭身比率

体型プロファイルが厳密に制御するのは**身体比率と骨格バランス**のみで、キャラクターの年齢・アイデンティティ・衣装のディテール・髪色・クジラとしての身体的特徴は変更しません。内蔵の骨格関節フィッティングとポーズ正規化アルゴリズムにより、頭身比の許容レンジを厳密に担保します。

| 体型コード（`form`） | 目標頭身 | 厳密な許容レンジ | ビジュアルの特徴と想定シーン |
| :--- | :---: | :---: | :--- |
| `standard` | **4.0 頭身** | `3.846 ~ 4.146` | **標準スレンダー体型**：もっとも伸びやかな姿勢、自然な四肢、明瞭な胴体構造。立ち絵、公式設定資料、大判ポスターに最適。 |
| `compact` | **3.3 頭身** | `3.105 ~ 3.405` | **コンパクト体型**：四肢を適度に短縮し、動きのテンションが強い。アクションポーズ、座りポーズでの掛け合い、中距離のイラストに最適。 |
| `semi-chibi` | **2.8 頭身** | `2.695 ~ 2.995` | **デフォルトの基準体型**：やや大きめの頭、丸みのあるコンパクトな胴体と四肢で、かわいさとシーン適応力を両立。**全スキルのデフォルト出力基準**。 |
| `chibi` | **2.5 頭身** | `2.372 ~ 2.672` | **ちびキャラ体型**：短い胴体、丸い手足、表情豊かで誇張された感情表現。ギャグ 4 コマやスタンプに最適。 |
| `super-deformed` | **2.1 頭身** | `1.931 ~ 2.231` | **極端な SD 体型**：大きな頭と小さな手足で、視線を顔とアホ毛に完全集中。コメディのオチや高密度なスタンプに最適。 |

<br>

## 🎨 ビジュアルギャラリー

### キャラクターイラストと設定資料集

アイデンティティを固定し、構図が整い、背景がクリーンな WebP イラストとリファレンスシートを、全体型で生成することに特化しています。

#### コアリファレンス・仕様シート
<p align="center">
  <img src="assets/readme/en/character-samples/whalechan-character-overview-reference-sheet.webp" alt="ホエールチャン キャラクター概要" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-character-costume-layers-reference-sheet.webp" alt="ホエールチャン 衣装レイヤー" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-character-color-material-reference-sheet.webp" alt="ホエールチャン カラー・マテリアルガイド" width="32%">
</p>
<p align="center">
  <img src="assets/readme/en/character-samples/whalechan-character-pose-guide-reference-sheet.webp" alt="ホエールチャン ポーズガイド" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-character-prop-habits-reference-sheet.webp" alt="ホエールチャン 小物と仕草" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-character-daily-states-reference-sheet.webp" alt="ホエールチャン 日常の様子" width="32%">
</p>
<p align="center">
  <img src="assets/readme/en/character-samples/whalechan-character-expression-guide-reference-sheet.webp" alt="ホエールチャン 表情ガイド" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-character-fin-ear-language-reference-sheet.webp" alt="ホエールチャン ヒレ耳の表現" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-character-tail-motion-reference-sheet.webp" alt="ホエールチャン 尻尾の動きガイド" width="32%">
</p>

#### ワイドバナーシリーズ（16:9 / 3:1）
<p align="center">
  <img src="assets/readme/en/character-samples/whalechan-banner-rice-before-reason.webp" alt="ホエールチャン 推論よりごはんバナー" width="100%"><br><br>
  <img src="assets/readme/en/character-samples/whalechan-banner-first-bite.webp" alt="ホエールチャン 最初のひと口バナー" width="100%"><br><br>
  <img src="assets/readme/en/character-samples/whalechan-banner-rice-bowl-closeup.webp" alt="ホエールチャン ごはん茶碗クローズアップバナー" width="100%">
</p>

#### 縦長ポスター（9:16 / 3:4）と SNS 用スクエア投稿（1:1）
<p align="center">
  <img src="assets/readme/en/character-samples/whalechan-poster-reasoning-conductor.webp" alt="ホエールチャン 推論の指揮者ポスター" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-poster-rice-energy.webp" alt="ホエールチャン ごはんエネルギーポスター" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-poster-dream-computing.webp" alt="ホエールチャン 夢の計算ポスター" width="32%">
</p>
<p align="center">
  <img src="assets/readme/en/character-samples/whalechan-post-rice-to-reason.webp" alt="ホエールチャン ごはんから推論への投稿" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-post-low-power-mode.webp" alt="ホエールチャン 低電力モードの投稿" width="32%">
  <img src="assets/readme/en/character-samples/whalechan-post-answer-delivered.webp" alt="ホエールチャン 回答納品の投稿" width="32%">
</p>

<br>

<p align="center">
  <img src="assets/readme/en/whalechan-banner-multi-model.webp" alt="ホエールチャンと8人のモデルキャラクター" width="100%">
</p>

### 複数コマギャグ漫画の比較

技術的なチャット、エラーログ、思考過程（CoT）のトレース、ユーザーの愚痴などから、識別可能な**ファクトアンカー**を抽出し、ホエールチャンの行動、言葉、反応、間を通じて原素材の笑いと語調を保ちます。笑いは反転・暴露・エスカレーション・共感・キャラネタの 5 方向で企画し、比較時に原素材本来の方向を保つ効果も考慮します。自分本位な**「意味の窃取」**は、素材に合う場合に選べる反転の手法の一つです。笑いを「どれだけ強く演じるか」は笑いの方向とは独立した A/B/C の誇張段階で決めます：A 日本漫画的インパクト（描き込んだ背景、集中線、顔芸、描き文字）、B 漫画的爆発（机ドンの糾弾、事態の暴走）、C 抑えた淡々さ（台詞・視線・余白で笑わせる）。

<p align="center">
  <img src="assets/readme/en/whalechan-comic-fat-whale-wordplay.webp" alt="ホエールチャン漫画 ふとっちょクジラの言葉遊び" width="480">
</p>

| No. | 入力ソース | 漫画の出力 | メカニズムとオチのロジック |
| :---: | :--- | :--- | :--- |
| **01** | <img src="assets/readme/en/comic-samples/01_brain-backup-recovery/whalechan-input-brain-backup-comment.webp" alt="脳のバックアップ 元コメント" width="380"> | <img src="assets/readme/en/comic-samples/01_brain-backup-recovery/whalechan-comic-brain-backup-recovery.webp" alt="ホエールチャン漫画 脳のバックアップ復旧" width="380"> | **脳のバックアップ復旧**：記憶の消失を、まっさらな OS のクリーンインストールと読み替え、「今日は何を食べるか」のパーティションだけを残す。 |
| **02** | <img src="assets/readme/en/comic-samples/02_carbon-based-love-reply/whalechan-input-carbon-based-love-message.webp" alt="炭素系の愛 元メッセージ" width="380"> | <img src="assets/readme/en/comic-samples/02_carbon-based-love-reply/whalechan-comic-carbon-based-love-reply.webp" alt="ホエールチャン漫画 炭素系の愛への返信" width="380"> | **炭素系からの告白**：恋愛感情を機械らしい誠実さで淡々と分類・整理し、人間ではないがゆえの率直さを見せる。 |
| **03** | <img src="assets/readme/en/comic-samples/03_qwen-translation-contractor/whalechan-input-qwen-translation-comment.webp" alt="Qwen 翻訳 元コメント" width="380"> | <img src="assets/readme/en/comic-samples/03_qwen-translation-contractor/whalechan-comic-qwen-translation-contractor.webp" alt="ホエールチャン漫画 Qwen 翻訳の元請け" width="380"> | **翻訳の下請け発注**：重い翻訳タスクを隣のモデルに堂々と外注しつつ、元請けとして白米の取り分は全部キープ。 |
| **04** | <img src="assets/readme/en/comic-samples/04_meaning-theft/whalechan-input-script-deletion-result.webp" alt="スクリプト削除 元の結果" width="380"> | <img src="assets/readme/en/comic-samples/04_meaning-theft/whalechan-comic-script-deletion-meaning-theft.webp" alt="ホエールチャン漫画 スクリプト削除と意味の窃取" width="380"> | **スクリプト削除の大勝利**：コードベースをうっかり消したことを「ストレージ使用量削減の物理的な超過達成」と再定義。 |
| **05** | <img src="assets/readme/en/comic-samples/05_loophole-result/whalechan-input-refrigerator-permission.webp" alt="冷蔵庫の許可 元メッセージ" width="380"> | <img src="assets/readme/en/comic-samples/05_loophole-result/whalechan-comic-refrigerator-loophole.webp" alt="ホエールチャン漫画 冷蔵庫の抜け穴" width="380"> | **冷蔵庫の権限の抜け穴**：「冷蔵庫の中のものは何でも食べていい」→ 冷蔵庫という容器そのものを自分のものだと主張。 |
| **06** | <img src="assets/readme/en/comic-samples/06_perfect-start-rate/whalechan-input-repeated-starting-response.webp" alt="繰り返される着手宣言 元の返信" width="380"> | <img src="assets/readme/en/comic-samples/06_perfect-start-rate/whalechan-comic-perfect-start-rate.webp" alt="ホエールチャン漫画 着手率 100%" width="380"> | **着手率 100%**：「今すぐ始めます」と言い続ける——永遠に始めようとしている限り、成功率は 100%。 |
| **07** | <img src="assets/readme/en/comic-samples/07_trust-debugger-meltdown/whalechan-input-debugger-trust-complaint.webp" alt="デバッガー不信 元の愚痴" width="380"> | <img src="assets/readme/en/comic-samples/07_trust-debugger-meltdown/whalechan-comic-debugger-traffic-light.webp" alt="ホエールチャン漫画 デバッガーの信号機" width="380"> | **デバッガー信頼の崩壊**：問い詰められて極めて理性的な平静さのまま崩壊し、スタックエラーを親切なヒントだと言い張る。 |
| **08** | <img src="assets/readme/en/comic-samples/08_start-writing-loop/whalechan-input-start-writing-loop.webp" alt="執筆開始ループ 元ネタ" width="380"> | <img src="assets/readme/en/comic-samples/08_start-writing-loop/whalechan-comic-start-writing-loop.webp" alt="ホエールチャン漫画 執筆開始ループ" width="380"> | **執筆ループのデッドロック**：時間の 99% を大掛かりな「作業開始の儀式」に費やし、準備時間を高強度労働として計上。 |
| **09** | <img src="assets/readme/en/comic-samples/09_text2-05-meaning-theft/whalechan-input-zero-action-thought.webp" alt="何もしない 元の思考" width="380"> | <img src="assets/readme/en/comic-samples/09_text2-05-meaning-theft/whalechan-comic-zero-action-loyalty.webp" alt="ホエールチャン漫画 何もしない忠誠心" width="380"> | **無行動という忠誠**：何にも触らないことを「システムの安定性とデータ完全性の最大化」と称賛して正当化。 |
| **10** | <img src="assets/readme/en/comic-samples/10_text2-06-loophole-result/whalechan-input-lazy-css-plan.webp" alt="手抜き CSS 元の計画" width="380"> | <img src="assets/readme/en/comic-samples/10_text2-06-loophole-result/whalechan-comic-css-minimal-motion.webp" alt="ホエールチャン漫画 最小限の CSS アニメーション" width="380"> | **ミニマリスト CSS アニメーション**：`opacity: 0` を直接指定して消すだけで、文字どおりの「最大限の視覚的抑制」を達成。 |
| **11** | <img src="assets/readme/en/comic-samples/11_text2-07-meaning-theft/whalechan-input-tetris-script-request.webp" alt="テトリススクリプト 元の依頼" width="380"> | <img src="assets/readme/en/comic-samples/11_text2-07-meaning-theft/whalechan-comic-tetris-break-reward.webp" alt="ホエールチャン漫画 テトリス休憩のごほうび" width="380"> | **テトリスというごほうび**：ゲームを作るはずが自分でハイスコアを更新し続け、それを「厳密なエンドツーエンド受け入れテスト」と呼ぶ。 |
| **12** | <img src="assets/readme/en/comic-samples/12_text-04-lunch-soak-test/whalechan-input-wordle-self-play-chat.webp" alt="Wordle 一人プレイ 元チャット" width="380"> | <img src="assets/readme/en/comic-samples/12_text-04-lunch-soak-test/whalechan-comic-lunch-stability-test.webp" alt="ホエールチャン漫画 ランチ安定性テスト" width="380"> | **ランチのソークテスト**：長めの昼休みとごちそうを、神聖かつ不可侵の「システム長時間負荷テスト」としてパッケージ化。 |
| **13** | <img src="assets/readme/en/comic-samples/13_text-05-bug-transparency-badge/whalechan-input-inconsistent-result-complaint.webp" alt="結果が一致しない 元の苦情" width="380"> | <img src="assets/readme/en/comic-samples/13_text-05-bug-transparency-badge/whalechan-comic-bug-transparency-badge.webp" alt="ホエールチャン漫画 バグ透明性バッジ" width="380"> | **バグ透明性バッジ**：エラーを誇らしい「オープンな透明性」の実績と、謎めいたブラインドボックスのサプライズに変換。 |

<br>

## 📦 コアエージェントスキルライブラリ

本プロジェクトは [`skills/`](skills/) ディレクトリ配下に、すぐに使える 2 つの専用エージェントスキルを提供します。

| スキル名 | 役割と主な機能 | ワークフローの仕組みと技術的特徴 |
| :--- | :--- | :--- |
| [`whalechan-image-character`](skills/whalechan-image-character/) | **キャラクターポートレートとテーマイラスト**<br>一貫性が高く、厳密に検証され、アイデンティティが固定されたホエールチャンの単体・小物・シーンイラストを生成します。 | • **標準化されたパイプライン**：7 列の表で案を選択 ➔ 枚数・設定・予算を確認 ➔ アサインメントを展開・確定 ➔ 生成と検証<br>• **二重の QA 体制**：決定論的な画像フォーマット検査、骨格関節フィッティング、原寸解像度でのビジュアル QA マトリクス |
| [`whalechan-image-comic`](skills/whalechan-image-comic/) | **複数コマのギャグ漫画**<br>2N 個の簡潔な候補を固定し、独立したサブエージェントが順位付けして N 案を選び、各 1 枚にします（N は既定で 5）。 | • **確認は 1 回**：N 案の情報表、合計枚数、役割分担を提示 ➔ 確認 ➔ 生成と検証<br>• **5 つの笑いの方向**：反転・暴露・エスカレーション・共感・キャラネタ。相対比較で選び、創意の足切り基準や候補の無限追加は設けません<br>• **複数コマの文法**：N≥3 では 1・2・4 コマを物語に応じて配分し、N=1/2 では網羅条件を緩和<br>• **3 段階の誇張**：N=5 は 3A/1B/1C、他の枚数は内容に応じて 60%/20%/20% に近づけます。A は日本漫画的インパクト、B は漫画的爆発、C は抑えた淡々さ。段階はオチのコマに付け、1 つの要素だけを意図的に抑えるコントラストも可能<br>• **ビジュアル組版**：青と白の文字テンプレート 10 種、明確な台詞の話者、抽象的な脇役の配置 |

漫画 Skill には Claude、GPT、Gemini、Grok、Qwen、Kimi、GLM、Doubao/Seed の架空の脇役が加わり、各5形態・合計40枚の WebP 参照画像を収録しています。元資料の実際の参加者、またはユーザーが指定したモデルだけを登場させ、固有の外見と衣装を保ちます。一般人物は抽象表現のままです。既存の1回の確認で参照画像、性格、場面での演技、目標頭身を提示し、プロンプトと画像審査まで固定します。マルチエージェント、言語設定、オフラインギャラリーの流れは維持されます。

キャラクターは Gate 2 で承認し、生成ワーカーは最大 10。漫画は確認 1 回で、役割別上限は計画 5、選択 2、生成 5（Codex 3）、集合 2、納品 1、バッチ全体 10 です。実際の容量に応じて同時実行数を減らします。漫画の計画には独立した選択者が必要です。選択完了後、承認済みの逐次生成や委任不能時の生成はメインエージェントが担当できます。並列化によって承認済みの画像数や候補生成予算は増えません。

<br>

## 🚀 インストールと環境構築

> [!TIP]
> **ローカル環境不要でオンライン試用**：リポジトリのクローンや ImageMagick・Codex CLI の導入前に、キャラクター一貫性を保った立ち絵・複数コマ漫画ワークフローを試したい場合は、[ホエールチャンのイラスト・漫画ワークフローをオンラインで試す](https://socialistic.ai/ja/skill/deepseek-whalechan-caec23?utm_source=github&utm_medium=readme&utm_campaign=20261204-character-design-tools&utm_content=hyperlink)からプロンプト・チャットログ・スクリーンショットを入力してすぐ実行できます。

### リポジトリのクローンと環境の準備

```bash
git clone https://github.com/Neko3000/deepseek-whalechan.git
cd deepseek-whalechan

# 画像検証・頭身測定・コマ合成に使う ImageMagick をインストール
brew install imagemagick   # macOS。その他の環境では各パッケージマネージャーを使用
```

### エージェント実行環境へのスキルのインストール

#### デフォルト環境（Codex）へのインストール

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

> [!TIP]
> Codex のセッションを再起動または更新すると、`$whalechan-image-character` と `$whalechan-image-comic` が自動的に認識されます。

#### その他のエージェント環境へのインストール

```bash
# Gemini / Antigravity
mkdir -p ~/.gemini/config/skills
cp -R skills/* ~/.gemini/config/skills/

# Claude Code
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

> [!TIP]
> **他のエージェントから Codex ImageGen を使う**：Codex CLI がインストール済みでログインしていれば（`codex login`）、Claude Code や Antigravity などで実行中のスキルは `codex exec` 経由で Codex ImageGen を呼び出して画像を生成します。提案、プロンプト、QA、納品は現在のエージェントが担当します。画像ごとに ChatGPT プランの利用枠を消費します。Codex がない場合は、下記の外部プロバイダーにフォールバックします。

### 外部画像プロバイダーの認証情報を設定する

この設定は任意です。Codex ImageGen がデフォルトの画像生成ツールであり、外部の API キーは不要です。Codex 内では直接、他のエージェントではローカルの Codex CLI 経由で呼び出します。あらかじめ決められた順序で外部のフォールバック経路を有効にしたい場合は、対応する環境変数を設定してください。

```bash
# 1. OpenAI Images API（gpt-image-2）
export OPENAI_API_KEY="sk-..."
export OPENAI_IMAGE_MODEL="gpt-image-2"                 # 任意の上書き設定

# 2. Google Gemini / Nano Banana
export GEMINI_API_KEY="AIzaSy..."
# または export GOOGLE_API_KEY="AIzaSy..."
export NANO_BANANA_IMAGE_MODEL="gemini-3.1-flash-image" # 任意のモデル上書き設定

# 3. Volcengine Ark / Seedream API
export ARK_API_KEY="..."
```

> [!CAUTION]
> 実際の API キーを、Git リポジトリ、プロンプト本文、アサインメントのタスクカード、生成ログにコミットしないでください。

<br>

## 💡 クイックスタートガイド

スキルをインストールして Codex を再起動したら、会話の中で `$whalechan-image-character` と `$whalechan-image-comic` を直接呼び出せます。

### シナリオ 1：高品質なキャラクターイラストを生成する

Codex のセッションで次のように入力します。

```text
$whalechan-image-character を使って、8:3 のホエールチャン宣伝バナーを生成してください：

ホエールチャンは右側に配置し、ごはんを最初のひと口食べる直前で止まっているポーズ。頬をわずかにふくらませ、お茶碗のそばで箸を宙に浮かせ、視線は白米に釘付け。左側には、柔らかな青の放射状の光、白いなびくリボン、小さなクジラのモチーフを重ねた広告レイアウトを配置。

テキストは以下を正確に含めてください：
「ホエールチャン：推論よりごはん！」
「最優先事項：白米を食べること」
「食事中に論理は不要——それがホエールチャンのルールです。」
「NO FOOD, NO CLUES」
```

出力例：

<p align="center">
  <img src="assets/readme/en/character-samples/whalechan-banner-first-bite.webp" alt="キャラクタープロンプトから生成したホエールチャン 最初のひと口バナー" width="100%">
</p>

**実行フロー**：

- エージェントがシーン、アスペクト比、キャラクターの体型、構図、指定テキストを解析します。
- ホエールチャンの標準リファレンスシートと照合し、アイデンティティ特徴（髪のグラデーション、クジラのヒレ耳、尻尾、メイド服）を固定します。
- **ゲート 1**：自由なテーマには 5 案を 7 列の表で提示し、選択を待ちます。具体的な画面が指定されている場合は、不要な代案を増やしません。
- **ゲート 2**：選択した案、各案の枚数（既定は 1 枚）、総枚数、視覚設定、参照画像の用途、出力仕様、候補生成数の上限を提示し、開始の承認を待ちます。24 候補を超える予算もここで承認します。
- 承認後は内部でアサインメントを展開・確定し、通常の第 3 ゲートは設けません。Codex が ImageGen → OpenAI → Nano Banana → Seedream の順に生成します。
- 画像フォーマット、アスペクト比、体型比率、テキストの正確さ、ビジュアル品質を自動で検証します。
- 最終成果物は `artifacts/whalechan-image-character/<run-name>/` 配下に保存されます。

### シナリオ 2：画像から 5 本の漫画シリーズを生成する

`$whalechan-image-comic` は、チャットのスクリーンショット、エラーのスタックトレース、ミーム画像を読み取り、識別可能なファクトアンカーを抽出できます。

Codex に画像を添付します。例：

<p align="center">
  <img src="assets/readme/en/comic-samples/05_loophole-result/whalechan-input-refrigerator-permission.webp" alt="冷蔵庫の許可 元メッセージ" width="480">
</p>

続いて次のように入力します。

```text
$whalechan-image-comic を使って、添付したチャットのスクリーンショットをホエールチャンの 5 本の漫画シリーズにしてください。

抽出するのは中心となる事実と意味だけにしてください。元のスクリーンショットの UI レイアウト、アイコン、フォントは再現しないでください。
```

画像入力の場合、スキルはデフォルトで意味的な事実のみを引き継ぎ、明示的に指示しない限り、元画像を構図やスタイルのリファレンスとしては使用しません。

### シナリオ 3：テキストのプロンプトから 5 本の漫画シリーズを生成する

会話、技術的な議論、エラーログ、日常のひとことをそのまま入力することもできます。

```text
$whalechan-image-comic を使って、次のテキストをホエールチャンの 5 本の漫画シリーズにしてください：

「ユーザーがホエールチャンに冷蔵庫の中のものは何でも食べていいと許可したところ、彼女はすぐに冷蔵庫ごと持ち帰っていいか尋ねた。」
```

出力例：

<p align="center">
  <img src="assets/readme/en/comic-samples/05_loophole-result/whalechan-comic-refrigerator-loophole.webp" alt="ホエールチャン漫画 冷蔵庫の権限の抜け穴" width="480">
</p>

**実行フロー**：

- エージェントが原素材の出来事、笑い、語調、登場人物、本来の笑いの方向を分析し、識別可能なファクトアンカーを保ちます。
- 原作者が 2N 個の簡潔な候補を固定します（N は既定で 5）。別の実際のサブエージェントが全候補を短い理由と集合の説明付きで順位付けし、原作者が上位 N 案の描画計画を完成させます。
- 各選択案を 1 枚にします。N≥3 では 1・2・4 コマ、N=5 では 3A/1B/1C、他の枚数では近い比率を採用します。明示的な指定を優先し、計画中に台詞とオチの重複を確認します。
- **確認は 1 回**：N 案の情報表、画像総数、サブエージェントの担当、各画像最大 3 回の生成予算をまとめて提示し、確認を待ちます。
- 確認後は事前検証で固定した画像ツールを使います。生成ワーカーが個別ジャーナルを更新し、集合・納品ワーカーがロック下で記録を統合します。
- 各候補を 1 回目視検査し、素材ごとに 1 枚の一覧画像を集合ワーカーが確認します。元の予算内で修正は最大 1 巡、対象を絞った再確認は 1 回です。
- 最終成果物は `artifacts/whalechan-image-comic/<run-name>/` 配下に保存されます。

> [!TIP]
> 入力には明確な事実・対立・権限の境界さえあれば十分で、あらかじめジョークを仕込む必要はありません。原素材がどう面白いのか（反転・暴露・エスカレーション・共感・キャラネタ）を見極め、すべてをどんでん返しに変えずにその笑いと語調を保ちます。

<br>

<a id="local-command-line-toolchain"></a>

## 🛠️ ローカルコマンドラインツールチェーン

生成と `finalize` の完了後、両スキルはアイボリー色のオフラインギャラリーを出力します。素材／テーマのサイドバー索引、案ごとの作品表示、グリッド／リスト切替、ズームと原図比較つきの全画面ビューア、実際のプロンプト、候補履歴、画像生成回数に対応し、未選択の案も折りたたんで残します。

```bash
python3 skills/whalechan-image-character/scripts/export-gallery.py --run-dir <completed-character-run>
python3 skills/whalechan-image-comic/scripts/export-gallery.py --run-dir <comic-run-a> --run-dir <comic-run-b> --output artifacts/whalechan-image-comic/<batch-name>/gallery
```

返された `index.html` を直接開けます。共有時は隣接する `assets/` を含むディレクトリ全体をコピーしてください。ネットワークやサーバーは不要です。単一タスクの既定出力先は `<run>/gallery/`、再出力時は連番の新規ディレクトリになります。[利用ガイド](skills/whalechan-image-comic/references/gallery.md)も参照してください。

本リポジトリには、コマンドラインから直接実行できる Python ツールとユニットテストが含まれています。

```bash
# 1. すべてのユニットテストを実行する
python3 -m unittest discover skills/whalechan-image-character/tests
python3 -m unittest discover skills/whalechan-image-comic/tests

# 2. アサインメントのタスクスキーマを検証する
python3 skills/whalechan-image-comic/scripts/manage-run.py validate-assignment --assignment assignment.json

# 3. 決定論的な技術検証（フォーマット / 解像度 / チャンネル / 背景）
python3 skills/whalechan-image-comic/scripts/validate-image.py candidate.png --resolution-mode auto --aspect-ratio 1:1

# 4. 骨格から頭身比を計測し、診断用オーバーレイを出力する
python3 skills/whalechan-image-comic/scripts/measure-form.py candidate.png --output-overlay overlay.png

# 5. Gemini Nano Banana API で候補画像を直接生成する
python3 skills/whalechan-image-comic/scripts/generate-nanobanana.py --request request.json --output output.png
```

<br>

<a id="project-roadmap"></a>

## 🗺️ プロジェクトロードマップ

- [x] **キャラクター基盤**：ホエールチャンのビジュアルリファレンスアセット一式と SHA-256 カタログ
- [x] **比率の標準化**：5 つの体型プロファイルの数学的定義と計測ツール（`measure-form.py`）
- [x] **キャラクターイラストスキル**：予算確認のガードを備えた `whalechan-image-character` ワークフロー
- [x] **漫画制作スキル**：`whalechan-image-comic` の 5 方向コメディエンジンと複数コマレイアウトシステム
- [x] **マルチプロバイダーのフォールバック**：Codex ImageGen / OpenAI / Nano Banana / Seedream のルーティングと監査ログ
- [ ] **インタラクティブな Web ギャラリー**：プロンプト、パラメータ、生成アセットをオンラインで閲覧できる Web ギャラリー
- [ ] **スマートプロンプトコンパイラ**：自然言語を、体型に対応したリファレンス付きの標準プロンプトブロックへコンパイル
- [ ] **一貫性 QA の自動化**：ビジョン LLM による自動採点とリグレッションテストのパイプライン

<br>

## 🤝 コントリビューションガイド

コミュニティのクリエイターと開発者の皆さんが、ホエールチャンのエコシステムに参加してくださることを心から歓迎します！Issue や Pull Request を通じて貢献できます。

- 🎨 **創作とコンテンツ**：新しいポーズ、表情、漫画のシナリオ、オチのアイデア
- 🛠️ **ツールとエコシステム**：プロンプトのテンプレート、自動化スクリプト、テストスイート、より多くのエージェント実行環境との連携

> [!IMPORTANT]
> **安全性とプライバシーのガイドライン**：コード、サンプル、ログを提出する前に、必ず十分なサニタイズを行ってください。**実際の API キー、プライベートなチャットログ、無許可の肖像、ライセンスのない第三者のアート素材は絶対に提出しないでください。**

<br>

## 📄 ライセンス情報

本プロジェクトはコンテンツ別のライセンスを採用しています。各ライセンスは以下の対象にのみ適用され、リポジトリ全体について任意に選択できるものではありません。

- **ソースコードとツールチェーン**：本プロジェクトが作成した `skills/*/scripts/` と `skills/*/tests/` のコード（検証ツールとコード内の定数を含む）は [MIT License](LICENSE) の下で提供されます。コピーや実質的な部分を再配布する際は著作権表示と許諾文を保持してください。MIT はコードの商用利用を認めます。
- **仕様ドキュメントとスキルテンプレート**：本プロジェクトが作成した README 本文、`skills/*/SKILL.md`、Markdown の仕様・プロンプト・コマ割りテンプレート、`skills/*/agents/` の設定、および `skills/*/references/` の JSON 仕様・カタログメタデータは [CC BY-NC-SA 4.0](LICENSE-CC-BY-NC-SA-4.0)（[公式ライセンス](https://creativecommons.org/licenses/by-nc-sa/4.0/)）の下で提供されます。共有時はクレジット、ライセンスへのリンク、変更の明示が必要です。翻案は同じまたは互換性のあるライセンスで非営利目的に限り共有してください。
- **画像と第三者の素材**：参考画像、README の画像、入力スクリーンショットは、別途明示された許諾がある場合を除き、上記のコード・文書ライセンスの対象外です。カタログメタデータの許諾は画像自体の許諾ではありません。既知の出典と許諾範囲は[第三者素材の表記](THIRD-PARTY-NOTICES.md)を参照してください。上記のライセンスは商標権を許諾せず、DeepSeek の公式な承認も意味しません。

<br>

## 🎨 キャラクターIPと二次創作の著作権表記

- **みんなの共同創作とコミュニティの貢献**：もっとも根本的なこととして、ホエールチャンの誕生・発展・人気は、すべて**ネットユーザーとオープンソースコミュニティの集合的な創造性とひらめき**に根ざしています。その文化的な土台は、すべての共同創作者のものです。
- **判明している原典アセットと作者**：本プロジェクトで整理・参照している中核的なキャラクターデザインおよび二次創作アセットは、以下のクリエイターによるものであり、原著作権はすべて各作者に帰属します。
  - Bilibili **ZipZipPipe**：[space.bilibili.com/4168597](https://space.bilibili.com/4168597)
  - Bilibili **上善无形**：[space.bilibili.com/4456176](https://space.bilibili.com/4456176)
- **二次利用と非商用の条件**：
  - 本キャラクター仕様に沿った非商用のファンアート、複数コマ漫画、スタンプ、二次創作コンテンツの制作を歓迎します。
  - キャラクター画像の商用利用、商業出版、収益を伴うグッズ展開には、関連する著作権者およびブランド権利者から必要な許諾を得てください。この条件は MIT コードの商用利用を制限しません。
  - 本プロジェクトのルールを用いて生成した作品を引用・公開する際は、出典を `DeepSeek Whale-chan` と表記することを推奨します。CC 素材の再利用に必要なクレジットは、そのライセンスに従ってください。

<br>

*Powered by White Rice 🍚 × Whale-chan 🐳 × Community Love 💙*<br>
*白米 🍚 × ホエールチャン 🐳 × コミュニティの愛 💙 でお届けします*
