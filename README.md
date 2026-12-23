# 岡嶋 秀記 (okazy)

| key      | value                                                             |
|----------|-------------------------------------------------------------------|
| Name     | 岡嶋 秀記 (Hideki Okajima)                                           |
| GitHub   | [okazy](https://github.com/okazy)                                 |
| X        | [@OwOkazy](https://x.com/OwOkazy)                                 |
| Facebook | [hideki.okajima.758](https://www.facebook.com/hideki.okajima.758) |


## 職務要約 / Profile Summary

バックエンド開発を軸に、SRE・セキュリティの経験も持つソフトウェアエンジニア（エンジニア歴 11年以上）。「技術でビジネスを加速させる」ことを信条に、サービスの信頼性と安全性を土台として、アプリケーションの設計・開発から運用・監視、DevSecOpsまで一貫して取り組めることが強み。

PHPを中心に、Symfony製のECパッケージ「EC-CUBE」の本体開発とWeb API（OAuth 2.0 / GraphQL）の設計・開発をリード。Classiでは高負荷サービス（最大RPS 6,000 / DAU 640,000）のテックリードを務め、Laravelへのレガシー刷新を主導。PO・SM・開発者を兼任してスクラムを導入・定着（認定スクラムマスター）。

その後、セキュリティエンジニア、SREへと領域を広げ、IaCによるクラウドのガードレール整備、脆弱性診断の開発サイクルへの組み込み（Shift Left）、生成AIを活用したアラート対応の標準化を推進。チームを巻き込んで仕組み化を進める実行力と、OSS・コミュニティ運営の実績を持つ。


## 実績ハイライト / Achievements

### バックエンド開発

- **高負荷サービスの性能改善と安定運用（2021/10–2023/03）**
  - 学校向けのコミュニケーション関連サービス（最大RPS 6,000 / DAU 640,000）で、登校時間帯や一斉連絡時のアクセス急増に対応。時間帯とリソース使用率を組み合わせたオートスケールを設定し、監視を強化してボトルネックを特定し、解消。障害時はインシデントコマンダーとして対応を指揮し、ポストモーテムを主導。
- **レガシーシステムの刷新（2021/10–2023/03）**
  - PHP7 / FuelPHP / AngularJSからPHP8 / Laravel / Angularへの移行を主導し、リリースの安定化と保守性・開発生産性の向上を実現。
- **EC-CUBE Web APIプラグインの開発（2020/01–2020/09）**
  - リリースまでの開発をリード。認証認可は方式の検討から担当し、OAuth 2.0で設計・実装。GraphQLのQuery / Mutation、拡張機構、開発者向けドキュメントも実装。
- **EC-CUBE本体の開発（2017/10–2021/09）**
  - EC-CUBE 4のメジャーバージョンアップに参画し、その後は4.0系の保守と4.1の開発を担当。Symfony 3.4から4.4、Composer 1から2への更新に主要メンバーとして参加し、コードレビューも担当。[公開リポジトリ](https://github.com/EC-CUBE/ec-cube)のコミット数で歴代上位のコントリビュータ（[2026/12時点で5位](https://github.com/EC-CUBE/ec-cube/graphs/contributors?all=1)）。

### チーム開発・スクラム

- **スクラムの導入と定着（2021/10–2023/03）**
  - レガシー刷新のチーム（数人規模）で、PO・SM・開発者を兼任してスクラムを導入。計画・レビュー・振り返りを定着させ、リードタイムの短縮と進捗の見える化を実現。EC-CUBE 4のメジャーバージョンアップでもスクラム開発に参加。

### SRE・セキュリティ

- **アラート対応の仕組み化と監視基盤の移行（2026/04–現在）**
  - 調査手順をRunbookとClaude Agent Skillsにまとめ、SREチームの誰でも一次対応できる体制を整備。検知ルールはTerraformでコード管理し、変更はプルリクエストでレビュー。監視基盤の移行も主担当として推進。
- **脆弱性診断の導入と開発チームへの移管（2023/04–現在）**
  - 自動診断を導入し、結果の確認から修正までを開発サイクルに組み込むプロセスを構築。その後、「ツール管理はSRE、調査・改善は開発チーム」という分担で合意し、開発チームが自分で回せる運用に移行。
- **インシデント対応体制の構築とXDRの導入（2023/04–2026/03）**
  - 対応フロー・役割定義・ドキュメントを整備し、インシデントコマンダーとして対応を指揮。クローズまでの時間を従来の1/4に短縮。ログを横断して分析できるようXDRを導入し、アラート監視・トリアージ・初動調査を運用。

### 生成AIの活用とガバナンス

- **生成AIの導入支援とガイド整備（2023/04–現在）**
  - リスクアセスメントと全社向けセキュア活用ガイドの策定に主要メンバーとして参画。2026/04以降はClaude Code / Coworkの導入支援と、事業部を横断した活用ガイドの整備を担当。

### OSS・コミュニティ

- **コミュニティ運営（2018/10–2021/09）**
  - ユーザー・開発コミュニティを運営し、1,000人規模のイベントで実行委員長を担当。


## スキル / Skills

- **バックエンド**：PHP / Laravel / Symfony / FuelPHP / Doctrine / Twig / PHPUnit
- **API・認証認可**：GraphQL / OAuth 2.0
- **データベース**：MySQL / PostgreSQL / SQLite
- **フロントエンド**：JavaScript / Angular / HTML / CSS / SCSS
- **クラウド・IaC**：AWS / Google Cloud / さくらのクラウド / Terraform / Docker
- **CI/CD・テスト**：GitHub Actions / CircleCI / Travis CI / AWS CodeDeploy / Renovate / Selenium
- **監視・運用**：Datadog / Sentry / Runbook整備 / インシデント指揮
- **セキュリティ製品**：XDR（Taegis XDR）/ EDR（CrowdStrike Falcon）/ CASB（Microsoft Defender for Cloud Apps）/ AWS GuardDuty / AWS Security Hub / Microsoft Entra ID / Google Workspace
- **セキュリティ運用・ガバナンス**：脆弱性診断（AeyeScan）/ 脆弱性管理 / ISMS（ISO/IEC 27001/27017）
- **生成AI**：Claude Code / Claude Cowork / Claude Agent Skills
- **開発の進め方**：テックリード / スクラム（PO・SM・開発者を兼任）/ コードレビュー
- **開発ツール・OS**：Git / GitHub / Jira / Linux


## 職務経歴 / Work Experience

**株式会社ベネッセコーポレーション（SRE、2026/04–現在）** ※2026/04 Classi 株式会社が吸収合併されたことに伴い所属変更

- アラート対応の仕組み化（Runbook、Claude Agent Skills、検知ルールのコード管理）と、監視基盤の移行（主担当）。
- 脆弱性診断の開発チームへの移管。新規AWSアカウントのセキュリティ設定をIaCで標準化。
- OS・ミドルウェアのアップデート、ログ基盤の棚卸しによるクラウドコスト最適化、Renovate / CIの改善。
- 認証基盤の移行の支援。
- Claude Code / Coworkの導入支援と、事業部を横断した活用ガイドの整備。
- 使用技術：AWS / Terraform / Datadog / GitHub / Claude Code

**Classi 株式会社（セキュリティエンジニア、2023/04–2026/03）**

- XDRの導入・運用、インシデント対応フローの整備と指揮、内部脅威対策。
- 自動脆弱性診断の導入と、脆弱性管理プロセスの構築・運用。
- ISMS（ISO/IEC 27001/27017）の認証取得・更新を技術面から支援。
- 生成AIのリスクアセスメントと、全社向けセキュア活用ガイドの策定に参画。

**Classi 株式会社（バックエンドエンジニア / テックリード、2021/10–2023/03）**

- 学校向けのコミュニケーション関連サービスの開発・運用。テックリードとして十数人のチームを牽引。
- 性能改善（オートスケール、監視の強化、ボトルネックの解消）と、障害対応の指揮・ポストモーテムの主導。
- レガシー刷新（PHP7 / FuelPHP / AngularJS → PHP8 / Laravel / Angular）。PO・SM・開発者を兼任し、数人のチームを牽引。
- 使用技術：PHP / Laravel / FuelPHP / Angular / MySQL / AWS / Datadog / Sentry

**株式会社イーシーキューブ（バックエンドエンジニア / コミュニティマネージャー、2019/01–2021/09）** ※2019/01 株式会社イルグルムから出向、2019/10 転籍

- **EC-CUBE本体の開発（2020/04–2021/09）**：
  - 4.0系の保守と4.1の開発。Symfony 4.4 / Composer 2.0対応、機能追加、不具合修正、コードレビュー、脆弱性診断。
- **EC-CUBE Web API 開発（2020/01–2020/09）**：
  - [Web APIプラグイン](https://github.com/EC-CUBE/eccube-api4)の開発をリリースまでリード。認証認可（OAuth 2.0）は方式の検討から担当。GraphQL、拡張機構、開発者向けドキュメントを実装。
- **コミュニティマネージャー（出向前の2018/10から担当、–2021/09）**：
  - [ユーザーグループ](https://ec-cube-kansai.doorkeeper.jp/)と[開発コミュニティ](https://xoops.ec-cube.net/)のリード。[1,000人規模のイベント](https://www.ec-cube.net/lp/eccube-day-2019/)の実行委員長。
- 使用技術：PHP / Symfony / Doctrine / GraphQL / GitHub Actions

**株式会社イルグルム（旧：ロックオン）（バックエンドエンジニア、2015/04–2019/09）**

- **EC-CUBE メジャーバージョンアップ（2017/10–2018/10）**：
  - [EC-CUBE4](https://github.com/EC-CUBE/ec-cube)のPoC開発。スクラム開発に参画。フレームワーク拡張の実装。UI/UXを考慮した画面設計。自動テスト/CI/CDを実施。
- **受託開発（2015/04–2017/09）**：
  - ECサイトを中心にインフラ〜フロントまで担当。要件定義〜運用サポートを一気通貫で対応。オフショア開発を経験。
  - 代表案件：アーティストEC（新規構築/高アクセス対策）/ 健康食品EC（基幹システム連携/高アクセス対策）/ オンプレ→クラウド移行 / 事業移管 / ステップメール・キャンペーン・見積もり機能開発。


## 学歴 / Education

- **京都工芸繊維大学（Kyoto Institute of Technology）**
  - 大学院 工芸科学研究科 情報工学専攻（博士前期課程/修士課程） 2013/04–2015/03
  - 研究室：ソフトウェア工学（Software Engineering Lab）
  - 学術活動：修士学位論文（2015）/ [IEICE Technical Report（2015）](https://cir.nii.ac.jp/crid/1520290884299554944) / [IWESEP 2014 Poster](https://se.is.kit.ac.jp/pman4/ja/detail/694) / [FORCE 2014](https://se.is.kit.ac.jp/pman4/ja/detail/699)


## 資格 / Certifications

- 認定スクラムマスター（Scrum Master certification）
- 第二種電気工事士（Second Class Electrician, Japan）
- 危険物取扱者 乙種第4類（Hazardous Materials Handler Class B-4）
- 高圧ガス販売主任者 第二種（High-Pressure Gas Sales Safety Manager Class 2）
- 普通自動車第一種運転免許（Class 1 Driver’s License, Japan）
- 世界遺産検定 4級（World Heritage Test Level 4）


## 登壇・受賞 / Talks & Awards

### 登壇 / Talks

- 登壇資料一覧：[Speaker Deck](https://speakerdeck.com/okazy) / [SlideShare](https://www.slideshare.net/hidekiokajima758)

### 受賞 / Awards

- **2018/12** KansaiLT 2nd @ さくらインターネット - さくらインターネット賞
- **2016/08** 築地ッカソン 迷路(仮) - リアルだね賞
- **2015/11** [Hardening 10 ValueChain](https://wasforum.jp/2015/08/hardening-10-valuechain/) - [主催者に取り上げられました](https://www.lac.co.jp/lacwatch/people/20151120_000284.html)
- **2015/08** [茶ッカソン](https://peatix.com/event/101862) - 3位入賞 / ABC特別賞
- **2015/06** [Teamwork Hack Vol.1「YuSulio」](https://appresso-cybozu.doorkeeper.jp/events/22358) - AWS賞 / YuMake賞
- **2014/10** [NTT西日本 × TBS TV HACK DAY](https://www.tbs.co.jp/nw_tv_hack_day/) 「スマイレイト」 - 優秀賞 / アイデア賞 / API企業賞 / オムロン賞
- **2013/12** mixi Scrap Challenge - Most Valuable Team
- **2013/11** [テクノアイデアコンテスト “テクノ愛2014”](https://www.khc.or.jp/ology/tecno25.html)「へそくリスト」 - 大学の部 準グランプリ


## 出版・執筆 / Publications

### Academic

- **2015/03** [*An Approach for Abbreviated Identifier Expansion with Machine Learning*](https://cir.nii.ac.jp/crid/1520290884299554944). IEICE Technical Report, 114(SS2014-68), pp.79–84. H. Okajima, O. Mizuno
- **2015** 「単語ベクトルによる省略識別子の復元推定手法に関する研究」. 修士学位論文（京都工芸繊維大学大学院 工芸科学研究科）. 岡嶋 秀記
- **2014/12** [「単語ベクトルを用いた省略識別子の復元手法」](https://se.is.kit.ac.jp/pman4/ja/detail/699). ソフトウェア信頼性研究会 FORCE2014 予稿集, 2-2. 岡嶋・河端・水野
- **2014/11** [*Applying Vector Calculation for Identifiers in Source Code Towards Bug Prediction*](https://se.is.kit.ac.jp/pman4/ja/detail/694). [IWESEP2014 Poster](https://iwesep2014.github.io/). H. Okajima, O. Mizuno

### Articles

- 技術記事：[Qiita](https://qiita.com/okazy)


## コミュニティ / Volunteer

- **[EC-CUBE Kansai User Group](https://ec-cube-kansai.doorkeeper.jp/) — Organizer（運営）**
- **Symfony Meetup Kansai — Co-founder（立ち上げ）**


## 言語 / Languages

- 日本語 / Japanese — ネイティブ（業務・登壇・コミュニティ運営で使用）
- 英語 / English — 技術文書・学術論文の読解 / 執筆・ポスター発表の実績（IEICE Tech Report, IWESEP 2014 Poster）
