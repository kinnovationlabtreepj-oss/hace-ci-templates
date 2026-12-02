# HACE CI Templates

新HACEで利用できる共通CIの固定原文を提供する。CIは利用者自身のGitHub Actionsで実行される。新HACE本体、アプリ固有の仕様・コード・テスト、配備資格は同梱しない。利用者は採用版を自分のリポジトリに保持できる。新HACEの接続なしでもCIを実行できるが、GitHub Actionsと参照する上流サービスの利用可能性が必要である。

## 提供する版・対応範囲

| テンプレート | 対象 | HACE profile | SHA-256 |
| --- | --- | --- | --- |
| [templates/static-web.yml](templates/static-web.yml) | 依存なしのHTML/CSS/JavaScript、Node標準テスト | static_web | 66f26c5b57d3fe0e0d50c7cfee70450e706058dbda86c02c8dacb03c558585b0 |

固定原文のGit blob: `72539c15ce83266d9540365ce6824dd961d2d2de`。配置後の `.github/workflows` tree: `c9c8f6efdb64f0279c87ee6f3a1b34a84bbce2a6`。新HACE v33の非本番実装に対応する原文であり、正式本番提供や独立利用者での検証完了を示すものではない。提供リポジトリ上の採用commitを版として記録する。将来のテンプレートや対象技術は実際に提供されたものだけを選ぶ。

## 導入（GitHubのブラウザ操作で可能）

1. 利用者の管理する開発repo、既定branch main、Actionsの利用可否・利用枠、push/PRによる既存CI・配備の副作用を確認する。他のworkflowが必要なrepoでは本テンプレートを既存のものと併用できると仮定しない。既存ファイルを無断削除・上書きしない。
2. 提供repoで採用するcommitを選び、固定commitの `templates/static-web.yml` をRawで開く。コピーする原文はLF/UTF-8、空白や末尾改行を変更しない。自分のrepoの main に `.github/workflows/hace-ci.yml` として保存する。公開repoのworkflowを直接呼び出す設定には置き換えない。必要なライセンス全文・著作権表示・第三者通知はworkflowフォルダ外の例 `hace-ci-notices/` に保持する（既存の利用者ファイルと衝突させない）。採用元commitと原文のhashを記録する。
3. GitHubの通常のAPI/ツールで実際のworkflowの数値IDとGit blob/treeを確認する。利用可能なら `gh api repos/OWNER/REPO/actions/workflows/hace-ci.yml --jq '.id'` でも取得できる。CLIは必須ではない。新HACEの既存照合も利用する。ハッシュ不一致を無視して登録しない。
4. 新HACEを利用する場合、接続済みPluginの必要なTool定義が最新か確認し、対象appを選択。既存の接続対象・仕様更新権限・notes権限を維持し、必要な開発パスを個別に登録する。CI登録は `{"mode":"push_only","profile":"static_web","workflow_id":"実数値ID"}`。本人が必要な追加許可を正規確認画面で確認する。既存接続の詳細や資格が不明な場合は推測して上書きしない。通常のコード編集や会話切替で一律再認可を要求しない。
5. アプリの入口 `index.html`（root、public/またはsrc/）と通常のHTML/CSS/JS/MJS、アプリ固有の `tests/**/*.test.js` または `tests/**/*.test.mjs` を用意する。テストはNode標準runnerで実行できるものにする。mainとhace/code/**の更新pushで実行される。初期設置時に入口・テストがまだない場合のCI失敗は想定内であり、ソース作成後の候補版CIで判定する。

## 結果の意味と制約

CIは実Git SHA、入口の有無、対象JS/MJS構文、テスト実行を検査する。失敗・テストなし・実テスト合格0件は不合格。HTML/CSSの見た目、ブラウザ動作、仕様充足、配備成功までは証明しない。利用者側GPT/Codexと本人が必要な検証を行う。依存パッケージの導入、任意build command、TypeScript/React等の一般framework、他workflowとの任意併用はこの版の提供範囲外。固定CIの完全な内容とworkflow treeを新HACEが照合する。

GitHub-hosted runnerでcontents read、checkout資格を残さず、配備secretや特権runnerを付与しない。ただしテストコードは実行されるため、利用者が内容・外部通信・費用・実行枠を管理する。アプリのVercel等への配備は別途本人の正規操作・許可・実稼働確認による。既存の自動公開や他の実行経路の副作用を確認する。

## 更新・復帰・独立利用

運営者がレビューした新しい原文と対応するHACE版を案内した場合に、利用者が必要な版を選ぶ。自動的に最新版へ追従しない。採用済み原文と通知文書を自分のGit履歴に保持し、変更差分、対応するHACEの認識可否、実workflow IDを確認して更新する。復帰も既知版を同様に採用する。新HACEなしでCIを実行できることと、現行HACEが旧版のCIを照合できることは別である。改変したテンプレートをHACEが公式版として認識するとは限らない。供給停止時も採用版と固有テストを使って開発を継続できる（外部サービスと契約が利用可能な場合）。

Supabase Edge用の隔離配備プログラムは別の [HACE Deployment Runner](https://github.com/kinnovationlabtreepj-oss/hace-deploy-runner) で提供する。本repoは配備Runnerや資格を含まない。

## 利用条件

[LICENSE](LICENSE) と [THIRD_PARTY.md](THIRD_PARTY.md) を参照。利用条件は正式提供された版に適用される。対象アプリ固有のコード・データには本ライセンスを適用しない。新HACE本体の提供条件は別である。
