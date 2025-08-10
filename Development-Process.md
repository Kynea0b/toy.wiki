# 開発手順

## localhostで確認

コード変更
```
--- a/src/App.js
+++ b/src/App.js
@@ -9,7 +9,7 @@
 
   return (
     <div className="App">
-      <h1>簡単なコメント投稿アプリ</h1>
+      <h1>もっと簡単なコメント投稿アプリ</h1>
       <CommentBox addComment={addComment} />
       <CommentList comments={comments} />
     </div>
   );
```

```
npm start
```

```
http://localhost:3000
```

## Build and Deploy

```
npm run deploy
```


