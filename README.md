# 🤖 Claude × 🐙 Git ライブボード

Claude Code と GitHub がつながっていることを **目で見て分かる** ようにするデモページです。

## 何ができる？

- このリポジトリのコミット履歴を GitHub API から取得して表示
- Claude が作ったコミット（`Co-Authored-By: Claude`）には **🤖 Claude** バッジが付く
- 30秒ごとに自動更新されるので、Claude が push すると画面に新しいコミットが現れる

## 使い方

1. `index.html` をブラウザで開く（ダブルクリックでOK）
   - GitHub Pages を有効にすると URL で共有できます（Settings → Pages → ブランチを選択）
2. Claude Code にお願いする。例:
   > demo/ に「こんにちは」と書いたファイルを追加して、コミットして push して
3. 画面に 🤖 Claude 付きのコミットが増えるのを後輩と一緒に見る

## しくみ

```
あなた → Claude → git commit / push → GitHub → このページ(API で取得)
```

## demo/ フォルダ

Claude が追加したメッセージが入っていきます。
