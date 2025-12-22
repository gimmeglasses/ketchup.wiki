
## このプロジェクトの基本方針
Next.js App Router を使い、src/app は「ルーティングとレイアウトだけ」を扱うレイヤとする（ビジネスロジックは持たない想定）。

- 機能ごとの実装は src/features 以下にコロケーション（UI / Server Actions / DBアクセス / バリデーション / テストを近くに置く）。
- API Route は原則作成せず、データ操作は Server Actions から Supabase / Drizzle を直接呼ぶ。
- テストは各 feature 配下の __tests__ に配置し、<対象>.test.ts(x) 形式で命名する。


このディレクトリ構成は「理想形」として示し、状況に応じて簡略化・調整してよいものとする。


```

.
├── drizzle.config.ts                 # Drizzle Kit設定: スキーマの場所/マイグレーション出力/DB接続等
├── public/                           # 画像やアイコンなどの静的アセット
│   ├── file.svg
│   ├── globe.svg
│   ├── next.svg
│   ├── vercel.svg
│   └── window.svg
├── tsconfig.json
├── middleware.ts                     # SSRのセッション更新などを行うミドルウェア（@supabase/ssr想定）
│
├── src/
│  ├── app/                           # Next.js App Router: ルーティング/レイアウト（基本はServer Component）
│  │  ├── (public)/                   # 公開ページグループ（LP等）
│  │  │  └── page.tsx                 # トップページ（Server Component）
│  │  ├── (auth)/                     # 認証ページグループ
│  │  │  ├── login/page.tsx           # ログイン画面（Server Component）。必要なフォーム部品のみClient化
│  │  │  └── register/page.tsx        # 会員登録画面（Server Component）。必要なフォーム部品のみClient化
│  │  ├──── todos/page.tsx            # 認証後のダッシュボード Todo一覧（Server Component）。SSRでユーザー取得→RLSで本人データのみ表示
│  │  ├── globals.css                 # Tailwind等のグローバルスタイル
│  │  └── layout.tsx                  # ルートレイアウト（メタ/ヘッダ/フッタなど）
│  │
│  ├── features/                      # 機能（ドメイン）単位のコロケーション: UI/Actions/Data/Testsを近接配置
│  │  ├── auth/
│  │  │  ├── actions.ts               # Server Actions: signUp/signIn/signOut（FormDataをZodで検証→Supabase Auth）
│  │  │  ├── components/              # 認証UI（Client島のみをここに。フォームやボタンなど）
│  │  │  │  ├── LoginForm.tsx         # ログインフォーム（actionにServer Actionを渡す）
│  │  │  │  └── RegisterForm.tsx      # 会員登録フォーム
│  │  │  ├── validations/
│  │  │  │  └── auth.ts               # Zodスキーマ: email/passwordなどのサーバー側検証
│  │  │  └── __tests__/               # コロケーションテスト（Vitest）
│  │  │     ├── LoginForm.test.tsx    # UIイベント/表示のユニット
│  │  │     └── auth.schema.test.ts   # Zodスキーマのユニット
│  │  │
│  │  ├── todos/
│  │  │  ├── actions.ts               # Server Actions: create/update/delete（DB変更→revalidatePathで一覧更新）
│  │  │  ├── components/
│  │  │  │  ├── TodoForm.tsx          # 追加フォーム（Client島）
│  │  │  │  └── TodoItem.tsx          # 行単位のClient島（例: トグル/削除ボタン）
│  │  │  ├── data/
│  │  │  │  ├── schema.ts             # Drizzleスキーマ（todosテーブル定義）
│  │  │  │  └── repo.ts               # クエリ集約（list/create/update/deleteを関数化して再利用）
│  │  │  ├── validations/
│  │  │  │  └── todos.ts              # Zodスキーマ: Todoタイトル等の検証
│  │  │  └── __tests__/               # コロケーションテスト（Vitest）
│  │  │     ├── TodoForm.test.tsx     # UIユニット
│  │  │     ├── repo.test.ts          # クエリ関数ユニット（DBはモック/スタブ）
│  │  │     └── todos.schema.test.ts  # Zodスキーマのユニット
│  │  │
│  │  └── shared/                     # 共有ユーティリティ（必要に応じて）
│  │     ├── validations/             # 共通Zod（共通フィールド/パターン）
│  │     └── __tests__/               # 共有のユニットテスト
│  │
│  ├── lib/
│  │  ├── db.ts                       # Drizzle接続（postgres-js）。Supabase Pooler(Transaction)利用時はprepare:false推奨
│  │  └── supabase/
│  │     ├── server.ts                # SSR用Supabaseクライアント（@supabase/ssr + cookies連携）※サーバー側専用
│  │     └── client.ts                # ブラウザ用Supabaseクライアント（Client Components/イベントで利用）
│  │
│  └── vitest.setup.ts                # Vitestセットアップ（React Testing Libraryやmatchersの登録等）
│
└── supabase-project/                 # 自己ホストSupabase資材（DB/Pooler/Functions/CLI）
   ├── docker-compose.yml
   ├── dev/
   ├── utils/
   └── volumes/
```

## 仕様ライブラリ

### Zod の用途

スキーマベースのバリデーションと型定義を一元化するためのライブラリ。

- フォーム入力やサーバーアクションの引数など、「外部から入ってくる値」を安全に扱うために使う。
- 1つの Zod スキーマから、実行時バリデーションと TypeScript の型を同時に得られるため、フロント・バックで一貫した仕様を保ちやすい。
- 典型的な利用箇所:
  - features/**/validations/*.ts でドメインごとの入力ルールを定義
  - Server Actions 内で schema.parse() や schema.safeParse() を呼び、DB / 外部 API に渡す前に検証
  - テスト（*.schema.test.ts）で「この入力なら通る / 落ちる」を保証する

### Vitest の用途

Vite / Next.js と相性がよいテストランナー（Jest 互換 API）。

- ユニットテストやコンポーネントテストを実行し、リグレッションを防ぐために使う。
- describe / it / expect など、Jest に近い書き味でテストを書けるので、学習コストが低い。
- 典型的な利用箇所:
  - features/**/__tests__/*.test.ts(x) にユニットテスト・コンポーネントテストを配置
  - React Testing Library と組み合わせて、フォームやボタンなどの UI 挙動を検証
  - Zod スキーマのテスト（*.schema.test.ts）や、リポジトリ層（repo.test.ts）のテストを実行
- プロジェクト共通のセットアップ（jest-dom の matcher 登録など）は vitest.setup.ts にまとめ、設定ファイルから読み込む運用を想定する。