# 家族カレンダー Firebase版 セットアップ

## 重要
- Firebaseの料金プランは **Spark（無料）** のままにしてください。
- Blaze（従量課金）へアップグレードしないでください。
- この版はGoogleログイン、家族作成、招待リンク、予定CRUDの初期実装です。
- 招待リンクは7日間有効のランダムトークンです。リンクを知っている人は参加できるため、家族だけに送ってください。
- 公開前に必ずFirestoreルールを適用してください。

## 1. Firebaseプロジェクト作成
1. https://console.firebase.google.com/ を開き、Googleアカウントでログイン。
2. 「プロジェクトを追加」。名前は例 `uchi-family-calendar`。
3. Google Analyticsは今回オフで構いません。
4. 作成後、プロジェクトのプランがSparkであることを確認。

## 2. Webアプリを登録
Webアプリは登録済みで、共有してもらった `firebaseConfig` は `index.html` に組み込み済みです。再入力は不要です。

## 3. Googleログインを有効化
1. Firebase Console > Authentication > Sign-in method（またはログイン方法）。
2. Googleを有効にして保存。
3. Authentication > Settings > Authorized domains に公開ドメインを登録。
   - GitHub Pagesなら `あなたのユーザー名.github.io` を追加。
   - ローカル検証では `localhost` が必要な場合があります。

## 4. Firestoreを作成
1. Build > Firestore Database > データベースを作成。
2. 本番環境モードで作成。
3. リージョンは後から変更できないため、日本から使うなら近いリージョンを選択（例 asia-northeast1）。
4. Firestore > Rules を開き、同梱の `firestore.rules` の内容に置き換えて公開。

## 5. GitHub Pagesへ公開
1. GitHubで新しいPublicまたはPrivateリポジトリを作成。
2. `index.html` をリポジトリ直下に配置。
3. Settings > Pages > Deploy from a branch > main / root を選択。
4. 発行されたURLをFirebase AuthenticationのAuthorized domainsに追加。

## 6. 動作確認
1. 公開URLを開きGoogleログイン。
2. 初回ログイン時に自分用の家族カレンダーが自動作成されます。
3. 「予定を追加」で予定を登録し、再読み込みして残るか確認。
4. 「招待リンク」でリンクをコピーし、別のGoogleアカウントで開いて参加。
5. 2アカウント間で予定が同期されるか確認。

## 現在の実装上の注意
- 招待リンク参加時は招待トークンをメンバー情報に保存し、Firestoreルールで有効な招待か確認します。初回作成者は家族ドキュメントの `ownerUid` と照合します。
- 家族参加後のユーザー文書への書き込みは本人のみ許可しています。
- この初期版は家族のメンバー削除・招待失効管理・繰り返し予定・通知・競合編集制御をまだ実装していません。
- Firestore Rulesはアプリの一部です。ルールを緩めて「テストモード」のまま公開しないでください。
- `index.html` はFirebaseの公開クライアント設定を含む前提です。APIキー自体を秘密鍵として扱うのではなく、Authenticationの許可ドメインとFirestore Security Rulesで保護してください。
