# 花しらべ（セットアップ）

## 使い方
1. 設定でAnthropic APIキーを入力 →「この端末に保存」
2. 「写真を選ぶ」で調べたい写真を複数選択（スマホならGoogleフォトの写真も選べます）
3. 花が写った写真と、花の名前・確度・見分けた特徴が表示されます
4. 「結果を保存」で写真つきHTML、「CSVで保存」で表としてダウンロードできます

## スマホで使う（ホーム画面アプリ）: GitHub Pages
1. GitHubで新しいリポジトリ（例: flower-finder）を作り、このフォルダの中身を全部アップロード
2. Settings → Pages → Branch を main / (root) にして保存
3. 表示されたURLをスマホのChromeで開く → メニュー「ホーム画面に追加」
※ APIキーを入力して使うので、公開URLを他人に教えない（キーは各端末の中にだけ保存されます）

## PCで試す
index.html をダブルクリックで開けば動きます（写真選択方式のみ）。

## Googleフォトピッカー（任意）
Google Cloud Console → プロジェクト作成 → 「Google Photos Picker API」を有効化 →
OAuth同意画面（自分をテストユーザーに追加）→ 認証情報「OAuthクライアントID（ウェブアプリ）」を作成。
「承認済みのJavaScript生成元」にアプリのURL（例: https://ユーザー名.github.io）を追加し、
クライアントIDを設定画面に貼り付けます。
