# おうちクエスト GitHub移行ガイド

## 目的

Ver.0.6のブラウザ版を GitHub Pagesで無料公開する。NetlifyのAIクレジットに依存せず、静的ページを公開・更新する。

## 重要：既存データのバックアップ

GitHub Pagesに移行するとURLが変わるため、Netlify版に保存されたXP・ガチャ・クエスト記録は自動引継ぎされない。

- 旧アプリの「おうち」→「記録をファイルに保存する」でJSONを保存する。
- 新しいGitHub Pages版にて「保存した記録から復元する」を押す。
- 個人のバックアップJSONはGitHubにアップロードしない。

## 公開設定（リポジトリ作成後）

1. このZIPを**解凍**して、中の `index.html` と `assets` フォルダなどを公開リポジトリのルートに配置する。**ZIPだけをそのままGitHubにアップロードしてもPagesは動かない。**
2. GitHubリポジトリの「Settings」→「Pages」を開く。
3. Build and deployment の Source を「Deploy from a branch」、Branch を「main」、Folder を「/(root)」にして保存。
4. 公開URL（通常 `https://ユーザー名.github.io/ouchi-quest/`）をSafariで開く。
5. XP・クエスト・ガチャ・画像・保存／復元機能を確認する。
6. 問題ないことを確認するまでNetlify版を残す。

## 更新

`main` の `index.html` や `assets` を更新するとGitHub Pagesが再公開する。GitHub Pagesの無料枠や用途制限には注意。

## Ver.0.7について

Netlify CodexのVer.0.7作業はクレジット不足で中断され、動作検証ができていない。安全のため、この移行ZIPは完成確認済みのVer.0.6がベース。Ver.0.7の追加素材は後で統合する。
