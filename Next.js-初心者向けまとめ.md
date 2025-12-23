

# サーバーコンポーネント

おすすめ動画：[【ハンズオン】0から始めるNext.js入門講座 Part5【サーバーコンポーネント/クライアントコンポーネント】](https://youtu.be/mIO0BLDbB4w?si=SXKPXO9i4P5y5XRj)


## ✔ 何者？
- Next.js の **標準**
- Node.js（サーバー）側で実行 → HTML を生成して返す
- 速い / 安全 / SEO に強い

## ✔ できること
- DBアクセス
- 外部 API 呼び出し
- 認証チェック
- 重い処理

## ❌ できないこと
- useState / useEffect / useRef
- onClick などのイベント
- DOM 操作
- localStorage / window などブラウザ API

## ✔ 例
~~~tsx
export default async function Page() {
  const res = await fetch("https://api.example.com/todos", {
    cache: "no-store",
  });
  const todos = await res.json();

  return (
    <div>
      <h1>Todo</h1>
      {todos.map(t => <p key={t.id}>{t.title}</p>)}
    </div>
  );
}
~~~

## 🎯 ルール
> 「**動的 UI が不要ならサーバーコンポーネントで書く**」

---

# クライアントコンポーネント

## ✔ 何者？
- `"use client"` を付けたコンポーネント
- React がブラウザ側で動く
- 動的 UI 用

## ✔ 使う場面
- useState / useEffect が必要
- onClick / 入力フォーム
- localStorage
- モーダル / UI操作
- グラフ / アニメーション

## ✔ 例
~~~tsx
"use client";
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      count: {count}
    </button>
  );
}
~~~

## ⚠ よくある失敗
- なんでも `"use client"` にする  
  → JS 増えて重くなる  
  → セキュリティ弱くなる

## 🎯 ルール
> 「**本当に動的な部分だけ Client に切り出す**」

---

# サーバーアクション

## ✔ 何者？
- フォームから **サーバーの関数を直接呼べる**
- API Route を書かなくても DB 更新ができる
- 安全 & シンプル

## ✔ 基本形
~~~tsx
// actions.ts
"use server";

export async function createTodo(data: FormData) {
  const title = data.get("title");
  // DB書き込みなど
}
~~~

利用側：
~~~tsx
import { createTodo } from "./actions";

export default function Page() {
  return (
    <form action={createTodo}>
      <input name="title" />
      <button type="submit">追加</button>
    </form>
  );
}
~~~

## ✔ メリット
- fetch("/api/...") 不要
- `.env` 利用OK
- DB 情報がクライアントに漏れない
- Next.js の正式推奨手段

## ⚠ 注意
- サーバー側でしか動かない
- 非同期 UI は useTransition や useFormStatus を併用すると便利

---

# Hooks（よく使うもの）

---

## 🧷 useState
「値を覚える」ためのフック。  
→ 画面上の状態を持ちたいときに使う（カウンタ、入力値、フラグなど）

### いつ使う？
- ボタン押したら数字が増える
- 入力フォームの値を保持したい
- 「今開いてる？閉じてる？」などの状態を持ちたい


~~~tsx
const [value, setValue] = useState(0);
~~~

---

## 🔁 useEffect
- 初回や依存変化時に処理を走らせる

> 画面がレンダリングされた後に動く処理を書くところ

### いつ使う？
- 初回だけ API を呼びたい
- 値が変わったら処理したい
- タイマー、イベント登録など


~~~tsx
useEffect(() => {
  console.log("初回 or value 変更時に実行");
}, [value]);
~~~

⚠ サーバーコンポーネントでは使えない  
→ 使うなら `"use client"`


---

# 🧠 判断基準（超シンプル版）

| やりたいこと | 使うもの |
|--------------|---------|
| データ取得して表示したい | サーバーコンポーネント |
| UI 動かしたい / 入力したい | クライアントコンポーネント |
| DB に書き込み / 安全な更新 | サーバーアクション |
| Hooks 使いたい | ほぼクライアント |

---

# 👍 チーム運用おすすめルール
1️⃣ まず **サーバーコンポーネント**で書く  
2️⃣ 動く UI が必要なら、その部分だけ `"use client"`  
3️⃣ 更新系は **サーバーアクション優先**  
