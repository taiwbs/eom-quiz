# 外眼筋クイズ（GitHub Pages 用）

静的な HTML/CSS/JS だけで動くクイズアプリです。GitHub Pages にそのままデプロイできます。

## ディレクトリ構成
```
/
├─ index.html      # アプリ本体（単一HTML）
├─ .nojekyll       # Jekyll無効化（必須ではないが安全のため設置）
└─ README.md
```

## 公開手順（プロジェクトページ）
1. GitHub で新規リポジトリを作成（例: `eom-quiz`）。
2. 上記ファイルを **リポジトリのルート** にアップロード。
3. リポジトリの **Settings → Pages** を開く。
4. **Branch** を `main` / **Folder** を `/root` に設定して Save。
5. 1〜2分ほどで公開され、**URL** は  
   `https://<your-username>.github.io/eom-quiz/` になります。

## ユーザーページにしたい場合
- リポジトリ名を `your-username.github.io` にすると、URL が  
  `https://your-username.github.io/` になります（1アカウント1つ）。

## よくあるハマりどころ
- `index.html` がリポジトリの **ルート直下** にない → トップURLで404になります。
- 反映に時間がかかる → 1〜2分待ってからリロード。キャッシュ削除やシークレットウィンドウで確認。
- 企業/組織アカウントのポリシーで Pages が無効 → Org設定の確認が必要。

## ローカルで開く
ダブルクリックで `index.html` をブラウザで開けばそのまま動作します。

---

必要に応じて PWA 対応（オフライン動作 & ホーム画面アイコン）も追加できます。
