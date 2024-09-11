# ＜削除予定＞
# ライブラリ

## classnamesライブラリ
1. インストール
   1. 以下を実行する。
        ```
        npm install classnames
        ```

## PropTypes
1. インストール
   ```
   npm install prop-types
   ```

## Immerライブラリ
1. インストール
   ```
   npm install use-immer
   ```

## React Hook Form
1. インストール
   ```
   npm install react-hook-form
   ```
2. 検証ライブライ(Yup)連携
   ```
   npm install @hookform/resolvers yup
   ```

## Styled JSX
1. インストール
   ```
   npm install styled-jsx
   ```
2. 設定ファイルをEject
   ```
   npm run eject
   ```
3. package.jsonの編集
   以下をbable配下の要素に追加する。
   ```
       "plugins": [
      "styled-jsx/babel"
    ]
   ```

## Styled Components
1. インストール
   ```
   npm install styled-components
   ```

## Emotion
1. インストール
   ```
   npm install @emotion/react @emotion/styled
   ```

## react-error-boundary
1. インストール
   ```
   npm install react-error-boundary
   ```

## MUI
1. インストール
   ```
   npm install @mui/material @mui/icons-material @emotion/react @emotion/styled
   ```

## Storybookのインストール
1. インストール
   ```
   npx storybook@latest init
   ```
2. 起動コマンド
   ```
   npm run storybook
   ```

## Interactionsインストール
1. インストール
   ```
   npm install @storybook/jest
   ```

## React Query
1. インストール
   ```
   npm install react-query
   ```

## Recoil
1. インストール
   ```
   npm install recoil
   ```

## React Router
1. インストール
   ```
   npm install react-router-dom
   ```

## React Helmet Async
1. インストール   
   ```
   npm install react-helmet-async
   ```

## Mock Service Worker(msw)
1. インストール
   ```
   npm install msw
   ```

## Cypress
1. インストール
   ```
   npm install cypress --save-dev
   ```
2. cypressコマンド
   ```
   npx cypress open
   ```

## Prisma
1. インストール
   ```
   npm install prisma --save-dev
   ```
2. SQLiteを使用する場合 
   ```
   npx prisma init --datasource-provider sqlite
   ```
3. DBの作成/確認
   1. npx prisma db push
   2. npx prisma studio