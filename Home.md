# Claude Code 実行環境 テンプレートリポジトリ

## 🎯 このテンプレートリポジトリの目的

このテンプレートリポジトリは、**非エンジニアが「Claude Code を実行できる環境」を超簡単に準備する**ためのものです。

従来の複雑な開発環境セットアップを全てスキップして、GitHub Codespaces を使って数クリックで Claude Code が動く環境を構築できます。

## 🚀 解決される課題

### Windows ユーザーの課題
- WSL のインストールと Ubuntu の操作で躓く（PCによっては、そもそもインストールできない時もある）
- Node.js のバージョン管理、Python のインストールなど複雑な環境構築
- WSL という仮想環境でのファイルのやり取りで発生する様々な問題
- 注意事項だらけで挫折必至

### macOS ユーザーの課題
- Windows ユーザーに比べれば簡単だが、それでも複雑（非エンジニアにとっては）
- Homebrew、Node.js、Python などの環境構築で何をしているか分からない
- Xcode のインストールで 10GB 以上の容量を消費

### 🎉 このテンプレートによる解決
- テンプレートリポジトリから、リポジトリを作成
- Codespace を作成（マウスで数クリック）
- **上記の問題を全てスルー！**

## 📋 事前準備

以下のアカウントを作成し、ログインしておいてください：

1. **[GitHub](https://github.com/) アカウント**
   - [GitHub](https://github.com) でアカウントを作成してログイン

2. **[Claude](https://claude.ai/) アカウント**
   - [Claude](https://claude.ai) でアカウントを作成してログイン
   - **Pro プランに入ってください**（API 契約でも良いですが、Pro プランの方が安くなるはずです）

## 🛠️ セットアップ手順

### Step 1: テンプレートリポジトリをコピー
1. https://github.com/toiee-lab/non-eng-vibe にアクセス
2. **Use this template**（緑のボタン）をクリック
3. **Create a new repository** を選択

### Step 2: 新しいリポジトリを作成
1. リポジトリ名を設定
2. 説明を入力（任意）
3. **Private** に設定することを推奨
4. **Create repository** をクリック

### Step 3: Codespace を作成
1. 作成したリポジトリで **Code**（緑のボタン）をクリック
2. **Codespaces** タブを選択
3. **+** ボタンをクリックして Codespace の作成を開始
4. しばらく待つ（数分程度）

### Step 4: 完成！
環境の準備が完了しました 🎉

### Step 5: Claude Code を起動
1. ブラウザ上で開いている Visual Studio Code でターミナルを開く
2. `claude` コマンドを実行
3. 指示に従いながら Claude にログイン（API キーを設定）

## 📚 Codespaces について

### Codespace の管理
- **一覧表示**: https://github.com/codespaces で自分のスペース一覧を確認
- **停止**: 使わない時はこまめに停止してください
  - 上記のページから停止を実行
  - Visual Studio Code 内でも実行できますが、非エンジニアには難しいかもしれません

### 💡 Tips

- Codespace は使用時間に応じて課金されるため、使わない時は必ず停止しましょう
- 無料枠は、毎月60時間です。おそらく足りると思いますが、こまめに停止した方が安心です！
- 超過分は、１時間あたり $0.18 (25円ぐらい) で使えます（総合計70時間使う人は、250円ぐらい） ※ [料金について](https://docs.github.com/ja/billing/managing-billing-for-your-products/managing-billing-for-github-codespaces/about-billing-for-github-codespaces)
- 長期間使わない Codespace は削除することをお勧めします（ディスク容量も制限があります）
- claude-tmp というフォルダは、Claude Codeに仕様書や、スクショ、モックアップの画像を渡す際の「ファイル置き場」として使ってください（Gitの対象から外してあるので、ソースコードを保存したときには、除外されます）

## 🤝 サポート・質問

- このテンプレートに関する質問や問題があれば、リポジトリの Issues でどうぞ！ ←難しいかもしれないけど、チャレンジ！
- 非エンジニアの方に限ります💦 プロには不要でしょうし


---

**これで Claude Code を使った AI 開発が始められます！** 🚀