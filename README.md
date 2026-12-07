# 伊東颯紀 / Fuki Ito

**データ設計に強い SE（システムエンジニア）志望** — Aspiring systems engineer with strong data design skills

東京国際工科専門職大学 工科学部 情報工学科 AI戦略コース（2028年3月 卒業見込み）  
International Professional University of Technology, Department of Information Technology, AI Strategy Course (Class of 2028)

🌐 **https://itofuki.dev** （[English](https://itofuki.dev/en)） ・ ✉️ contact@itofuki.dev

## 大事にしていること / What I focus on

- **整合性は DB の制約で守る** — CHECK 制約・排他制約・式インデックスで、不正なデータを DB 自体が拒否する
- **権限も DB で守る** — 行レベルセキュリティ（RLS）と PL/pgSQL の関数で、権限とロジックを DB 側に持たせる
- **止めずにスキーマを変える** — expand / contract でマイグレーションを分け、デプロイ中も壊れないようにする

- **Integrity enforced by the database** — CHECK constraints, exclusion constraints and expression indexes make the database itself reject invalid data
- **Permissions enforced by the database** — row-level security and PL/pgSQL functions keep authorization and logic next to the data
- **Schema changes without downtime** — expand/contract migrations that never break the running code

## 制作物 / Projects

| | |
| --- | --- |
| [**my-profile**](https://github.com/itofuki/my-profile) | このプロフィールサイト。ER 図・制約・インデックスを `pg_catalog` から自動で作る [DB 設計ページ](https://itofuki.dev/db) 付き / This profile site, with a [database design page](https://itofuki.dev/en/db) generated from `pg_catalog` |
| [**FMS**](https://github.com/itofuki/FMS) | 時間割・課題の締め切り・出席率をまとめる学生向け Web アプリ。Supabase（PostgreSQL）、14 テーブルの RLS、PL/pgSQL、pg_cron / Campus life web app on Supabase with RLS on 14 tables, PL/pgSQL and pg_cron |
| [**lms-deadline-badge**](https://github.com/itofuki/lms-deadline-badge) | Moodle の締め切りをバッジと通知で知らせる Chrome 拡張機能 / Chrome extension for Moodle deadlines |
| [**totp-autofill**](https://github.com/itofuki/totp-autofill) | ワンタイムパスワードを自動入力する Chrome 拡張機能 / Chrome extension that fills in TOTP codes |
| [**logo-robust-phishing-target-identification**](https://github.com/itofuki/logo-robust-phishing-target-identification) | ロゴが消えた偽サイトのなりすまし先を特定する研究（進行中） / Research on identifying impersonated brands without logos (in progress) |

## 技術 / Skills

PostgreSQL · SQL · Prisma · Supabase · TypeScript · Node.js · React · Next.js · JavaScript · Python
