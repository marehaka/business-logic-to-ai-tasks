# Rebuilding Business Systems for a Print-on-Demand Service

[English](README.md) · 日本語

[プロフィール](https://github.com/marehaka/marehaka/blob/main/README.ja.md) · [AI Agent Workflows](https://github.com/marehaka/ai-agent-workflows/blob/main/README.ja.md) · [Case Study](case-study.ja.md)

アーティストにマーチャンダイズの制作・販売を提供するPrint-on-Demand（POD）サービスで、業務システムの再構築を担当しています。2025年9月からフリーランスとして参画し、既存業務の分析、カタログデータベースと社内アプリの設計・実装、データ移行、業務知識の整備をAIエージェントと進めています。

**My Contribution:** 業務分析、データベース・受注管理の設計と実装、移行、チームへの説明と調整  
**Core Stack:** Next.js / TypeScript, PostgreSQL / Supabase  
**Integrations:** Shopify, WooCommerce, DHL, Brevo, Google Sheets / Drive  
**Legacy Systems:** Webflow, Airtable, Make.com

## The Challenge

既存環境は、Webflowによるフロントエンドと顧客管理の仕組みをAirtableへつなぎ、Make.comの自動化やGoogle Drive、Sheets、ショップの情報を組み合わせた構成でした。データの重複・欠損・不整合に加え、多くの自動処理が想定どおりに動かず、仕組みを理解して保守することも難しい状況でした。

As-Is分析で問題と依存関係を整理し、既存構造の改修を続けるより、新しい基盤を設計して移行する方針を2026年1月に決めました。日々の業務を継続しながら、この移行を進める必要がありました。

## My Approach

業務をドメインに分け、情報の意味、実際の処理、足りないデータや機能を整理しました。サービスやサプライヤーの条件も調べ、データモデルと業務ルールを定義しました。

新基盤の開発と並行して、既存環境でB2C業務を支える自動化を作り、社内アプリの開発が進んだ段階で統合・拡張しました。人間のオペレーターが画面で状況を確認し、必要な判断と操作を行えることを前提に設計しています。

## What I Built

- **Catalog Database:** アーティスト、デザイン、ベースアイテム、商品、外部商品などの関係を整理し、共通のカタログDBへ再構成。社内業務と、Webflowからの移行を目指すWebサイトのバックエンドを支える設計です。
- **Order Management:** このDBを基に、Shopify・WooCommerceの受注から生産指示・配送へつなぐ受注管理を設計・実装。注文のステートマシン、オペレーター向け画面、サプライヤー向けGoogle Sheets出力を組み合わせました。
- **Shipping and Tracking:** ドイツ国内、EU域内、スイス・米国など域外への配送条件と通関情報を整理。DHLのラベル生成・追跡、配送状態の管理、状態変化に応じたBrevoでのメール通知を組み込みました。
- **Business Knowledge:** 散在・重複・陳腐化した資料と不足する業務情報を整理・補完し、ドメイン別のWikiへ構造化。人向けの要約・図と、Agentが必要な定義や根拠を参照するための情報を整えました。

## Current Work

2026年10月現在、オンボーディング、画像・制作情報、ショップとのデータ連携を実際の業務に合わせて整えています。社内アプリの機能をAgentから利用できるよう、認証・権限管理・APIと利用資料の整備も進めています。

[Case Study](case-study.ja.md)では、課題、設計上の判断、実装、現在の取り組みを詳しく説明します。会社・取引先の識別情報、顧客データ、アプリケーションコードは非公開です。
