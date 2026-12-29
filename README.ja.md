<p align="center"><img src="docs/images/logo.png" width="112" alt="WeDX Hospitality Studio のロゴ"></p>

<h1 align="center">WeDX Hospitality Studio</h1>

<p align="center">ホテルの既存システムはそのままに、一つの日次売上レポートから始める</p>

<p align="center">
  <a href="https://github.com/motojinc25/wedx-hospitality-studio/releases/latest"><b>Windows 版のダウンロード</b></a> &middot;
  <a href="README.md">English</a> &middot;
  <a href="#ライセンス">ライセンス</a> &middot;
  <a href="https://motojin.com/solutions/hospitality-studio/">製品ページ</a>
</p>

WeDX Hospitality Studio は、各ホテルの PMS（宿泊管理システム）が毎朝書き出す売上 CSV から、**一つの日次売上レポート**を
作ります。レポートには次のものが並びます。

- ホテルごとの売上
- グループの合計（届いていないホテルがある間は「暫定合計」）
- ホテルごとの取込状況
- すべての数字の参照元（元の CSV の行）

受け取ったファイルはそのまま保管し（Bronze）、行をそろえ（Silver）、合意した一つの売上の定義で集計します（Gold）。
どれもワークスペースのフォルダーに Parquet ファイルとして保存します。一連の作業を一つの Windows アプリケーションで行い、
すべてお使いの PC の中で動きます。ネットワーク接続もアカウントも要りません。

> **このリポジトリには、Windows アプリケーションのライセンス、利用規約、リリースを置いています。ソースコードは
> ありません。** 現在のバージョン: **0.9.0**（プレビュー）

![レポート画面: ホテルごとの売上、合計、取込状況、参照元ファイル、30 日分のグラフ](docs/images/report.png)

## できること

- **ルール**: グループで一つの売上の定義（例: 客室売上、税抜き）と、日が欠けたときの扱いを決めます。届いていない
  ホテルを 0 円として数えることはありません。
- **マッピング**: ホテルごとの CSV の列を、ノードエディターで共通の項目に対応付け、実際の読み込みで結果を確かめます。
  各ホテルは今の書き出し形式と文字コードのままで構いません。
- **取込**: 朝の CSV をアップロードし、直近 14 営業日について、届いた日、欠けた日、訂正された日、受け付けなかった
  ファイルを確かめます。本当に 0 円の日の確定や、保管した元ファイルからの作り直しもできます。
- **レポート**: ホテルごとの売上、合計または暫定合計、30 日分のグラフ、数字の元になった行と元のファイルを表示します。
  レポートはテキストでコピーできます。
- **ナレッジグラフ**: 日次売上を RDF のグラフにし、OWL 2 RL で推論します。用意したクエリと、読み取り専用の SPARQL が
  使えます。
- **ツールコンソール**: 読み取り専用の AI ツール関数を、JSON スキーマと一緒に試せます。
- **サンプル**: 架空のホテル二つのサンプルワークスペースがあります。ホテルからまだ届いていない日のサンプル CSV も
  必要なときに作れます。画面は日本語と英語です。

![取込画面: 直近 14 営業日の状況と受領の記録](docs/images/ingestion.png)

![ナレッジグラフ画面: 同期の状態と、日次売上に対する用意したクエリ](docs/images/knowledge-graph.png)

## ダウンロードとインストール

1. [最新のリリース](https://github.com/motojinc25/wedx-hospitality-studio/releases/latest)を開き、
   `WeDXHospitalityStudio-0.9.0-win-amd64-setup.exe` と `.sha256` ファイルをダウンロードします。
2. 必要ならファイルを確かめます。
   - PowerShell で `(Get-FileHash .\WeDXHospitalityStudio-0.9.0-win-amd64-setup.exe).Hash` を実行し、結果が
     `.sha256` ファイルの最初の語と同じであること。
   - ファイルのデジタル署名（Motojin Investment, Inc.）が有効であること。
3. インストーラーを実行します。最初のページにプレビュー利用規約とライセンスが出ます。インストールすると、それらに
   同意したことになります。アプリケーションも、最初の起動時にもう一度利用規約への同意を求めます。
4. WeDX Hospitality Studio を起動して、次の順に操作します。
   1. **サンプルワークスペースを作成** で空のフォルダーを選ぶ。
   2. **取込 > CSV アップロード** で、サンプルの inbox フォルダーにある二つのファイルを選ぶ。
   3. **レポート** を見る。

動作環境: Windows 10（バージョン 1809 以降）または Windows 11 の 64 ビット（x64）。必要なものはインストーラーに入って
いるので、Python は要りません。現在のユーザーへのインストールに管理者権限は要りません。

## ライセンス

WeDX Hospitality Studio は**ソースコードを公開するオープンソースではありません**。
[PolyForm Noncommercial License 1.0.0](LICENSE) と、別の商用ライセンスで提供しています。

| 利用する人 | 必要なもの |
|---|---|
| 商用の見込みがない個人の学習、研究、実験、趣味で使う個人 | なし（PolyForm Noncommercial 1.0.0 のもとで無料） |
| 慈善団体、教育機関、公的研究機関、環境保護団体、公権力を行使する政府機関 | なし（PolyForm Noncommercial 1.0.0 のもとで無料） |
| 規模を問わず企業（ホテルやホテルグループを含み、試用や評価も含む） | 商用ライセンス |
| 雇用主、顧客、自分の事業のために使う個人 | 商用ライセンス |
| 公営企業（国や自治体が所有する企業や事業体） | 商用ライセンス |
| このソフトウェアやその出力を製品やサービスに組み込む場合 | 商用ライセンス |

この表は要約です。判断の基準は [LICENSE](LICENSE)、[LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md)、
[NOTICE.md](NOTICE.md) です（いずれも英語）。NOTICE.md には「government institution」をライセンサーがどう読むかを書いて
います。商用ライセンスのお問い合わせは https://motojin.com（日本）または https://wedx.cc のフォームからどうぞ。

プレビューは [TERMS.txt](TERMS.txt) の利用規約で提供しています。アプリケーションとインストーラーは、最初に使う前に
これを表示します。レポートは日々の売上業務を助けるもので、会計記録ではありません。

## 通知

- サードパーティのコンポーネントとそのライセンス: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。インストールした
  プログラムには、全体の表 `third-party-notices.txt` と、ライセンスファイルの `licenses\` も入っています。
- サンプルのホテルとその数字は架空のものです。
- ロゴは PolyForm の対象外で、すべての権利を留保しています（[docs/images/LICENSE-LOGO.txt](docs/images/LICENSE-LOGO.txt)）。

## 質問と報告

- 不具合やインストーラーの問題: [Issue](https://github.com/motojinc25/wedx-hospitality-studio/issues/new/choose) を作成してください。ホテルの CSV、
  レポート、宿泊客や売上のデータは決して添付しないでください。多くの問題はサンプルワークスペースで再現できます。
- セキュリティの問題: [SECURITY.md](SECURITY.md) をご覧ください。
- 商用ライセンス、評価、そのほかのご相談: https://motojin.com（日本）または https://wedx.cc のフォーム。

Copyright (c) 2026 Motojin Investment, Inc. dba WeDX Digital Twins Solutions (https://wedx.cc).
