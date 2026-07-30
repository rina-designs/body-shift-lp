
---
name: LP作成・編集
description: BODY SHIFT OnlineのランディングページをHTML/CSS/JSで作成・編集するスキル。
---
# LP作成・編集スキル

## AIへの指示

このスキルが起動されたら、以下の手順でLPの作成・編集を行ってください。

### ステップ1: 目的確認

ユーザーに以下を確認する。

- 新規セクションの追加か、既存セクションの修正か、LP全体の新規作成か
- 対象セクション（不明な場合は`index.html`の構成を読んで候補を提示する）

---

### ステップ2: 前提情報の確認（自動実行）

作業を始める前に、**必ず** 以下を読み込む。ユーザーへの確認は不要。

- `references/service-info.md` — サービス概要・料金・トレーナー・強み
- `references/design-direction.md` — カラー・フォント・トーン等のデザイン方針
- `references/lp-design-guide.md` — セクション構成の型・LP設計の基本ルール

既存の`index.html`のコード（配色変数・既存セクションの実装パターン）も確認し、新規追加分が既存デザインと統一感を保つようにする。

---

### ステップ3: 構成・コピーライティング

- `references/lp-design-guide.md`のセクション構成パターンに沿って、対象セクションの役割を明確にする
- コピーは`references/service-info.md`の情報のみを根拠にする（架空の数値・実績を新たに創作しない）
- トーンは`references/design-direction.md`のブランドトーンに合わせる

---

### ステップ4: 画像生成（必要な場合のみ・自動実行）

新しい画像素材が必要な場合、`scripts/lp-image-create.py`で生成する。
**ユーザーへの確認は不要。プリセットを選定して自動実行すること。**

```bash
python body-shift-lp/scripts/lp-image-create.py \
  --preset ＜hero/portrait/section-bg/icon/ogpのいずれか＞ \
  --style ＜photo-realistic/warm/professional/minimal/brightのいずれか＞ \
  --prompt "＜画像内容の説明＞" \
  --output "body-shift-lp/assets/images/＜ファイル名＞.png"
```

- 試作・検討段階の画像は`.workspace/`に出力する
- 本採用が決まった画像のみ`assets/images/`に配置し、`index.html`から参照する

---

### ステップ5: コーディング

- `index.html`に直接実装する（vanilla HTML/CSS/JS、フレームワーク・外部JS依存は追加しない）
- 既存の`:root`のCSSカスタムプロパティ（`--navy`, `--accent`等）を再利用する。新しい色を増やす場合は`design-direction.md`にも追記する
- フェードインアニメーションが必要な要素には`fade-in`クラスを付与する
- レスポンシブは既存の`@media (max-width: 900px)`, `@media (max-width: 640px)`のブレークポイントに合わせる

---

### ステップ6: 品質チェック（自動実行）

実装内容を`rules/lp-quality-check.md`のチェック項目すべてに照合し、各項目のOK/NG判定を行う。

- NG項目がある場合は修正してから再チェックする
- すべてOKの場合は「✅ 品質チェック通過」と報告する

---

### ステップ7: 保存・提示

1. 変更した`index.html`の差分を提示する
2. 画像を生成した場合はパスと採用理由を提示する
3. 品質チェックの結果を併せて提示する
4. 可能であればブラウザで表示確認するよう案内する

---

## ルール

- コピーの数値・実績は`references/service-info.md`に基づくもののみを使用する（誇張・断定表現は避ける）
- 外部ライブラリ・CDN依存を増やさない（vanilla実装を維持する）
- 画像出力は試作時`.workspace/`、本採用時`assets/images/`に置く
- 品質チェックは必ず実行する（スキップしない）

## 出力先

- LP本体 → `index.html`を直接編集
- 画像（試作） → `.workspace/`
- 画像（本採用） → `assets/images/`
