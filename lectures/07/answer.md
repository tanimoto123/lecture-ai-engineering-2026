# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```terraform apply day7.tfplan
terraform output
aws_cloudfront_origin_access_control.website: Creating...
aws_iam_role.chat_lambda: Creating...
aws_cloudwatch_log_group.chat_lambda: Creating...
aws_api_gateway_rest_api.chatbot: Creating...
aws_cognito_user_pool.chatbot: Creating...
aws_s3_bucket.website: Creating...
aws_cloudfront_origin_access_control.website: Creation complete after 1s [id=E343CQHILCET6T]
aws_iam_role.chat_lambda: Creation complete after 1s [id=simplechat-chat-lambda-role]
aws_iam_role_policy_attachment.chat_lambda_basic: Creating...
aws_iam_role_policy.chat_lambda_bedrock: Creating...
aws_cloudwatch_log_group.chat_lambda: Creation complete after 1s [id=/aws/lambda/simplechat-chat]
aws_api_gateway_rest_api.chatbot: Creation complete after 1s [id=qpoh118wm5]
aws_api_gateway_resource.chat: Creating...
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]: Creating...
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]: Creating...
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]: Creation complete after 1s [id=aggr-qpoh118wm5-DEFAULT_5XX]
aws_api_gateway_resource.chat: Creation complete after 1s [id=rz462g]
aws_api_gateway_method.options["root"]: Creating...
aws_api_gateway_method.options["chat"]: Creating...
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]: Creation complete after 1s [id=aggr-qpoh118wm5-DEFAULT_4XX]
aws_cognito_user_pool.chatbot: Creation complete after 2s [id=us-east-1_0yfnFhc4r]
aws_api_gateway_authorizer.cognito: Creating...
aws_cognito_user.allowed[0]: Creating...
aws_cognito_user_pool_client.chatbot: Creating...
aws_iam_role_policy_attachment.chat_lambda_basic: Creation complete after 1s [id=simplechat-chat-lambda-role/arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole]
aws_api_gateway_method.options["root"]: Creation complete after 0s [id=agm-qpoh118wm5-4uhncl28yc-OPTIONS]
aws_api_gateway_method.options["chat"]: Creation complete after 0s [id=agm-qpoh118wm5-rz462g-OPTIONS]
aws_api_gateway_method_response.options["chat"]: Creating...
aws_api_gateway_integration.options["root"]: Creating...
aws_api_gateway_method_response.options["root"]: Creating...
aws_api_gateway_integration.options["chat"]: Creating...
aws_iam_role_policy.chat_lambda_bedrock: Creation complete after 1s [id=simplechat-chat-lambda-role:bedrock-invoke]
aws_lambda_function.chat: Creating...
aws_cognito_user_pool_client.chatbot: Creation complete after 1s [id=4dhscdh60k41b3qc1fspv9fj83]
aws_api_gateway_method_response.options["chat"]: Creation complete after 1s [id=agmr-qpoh118wm5-rz462g-OPTIONS-204]
aws_api_gateway_authorizer.cognito: Creation complete after 1s [id=mae7v5]
aws_api_gateway_method.chat_post: Creating...
aws_api_gateway_integration.options["root"]: Creation complete after 1s [id=agi-qpoh118wm5-4uhncl28yc-OPTIONS]
aws_api_gateway_integration.options["chat"]: Creation complete after 1s [id=agi-qpoh118wm5-rz462g-OPTIONS]
aws_api_gateway_method.chat_post: Creation complete after 0s [id=agm-qpoh118wm5-rz462g-POST]
aws_api_gateway_method_response.options["root"]: Creation complete after 1s [id=agmr-qpoh118wm5-4uhncl28yc-OPTIONS-204]
aws_api_gateway_integration_response.options["chat"]: Creating...
aws_api_gateway_integration_response.options["root"]: Creating...
aws_cognito_user.allowed[0]: Creation complete after 1s [id=us-east-1_0yfnFhc4r/s.mvemjsun22@gmail.com]
aws_api_gateway_integration_response.options["root"]: Creation complete after 1s [id=agir-qpoh118wm5-4uhncl28yc-OPTIONS-204]
aws_api_gateway_integration_response.options["chat"]: Creation complete after 1s [id=agir-qpoh118wm5-rz462g-OPTIONS-204]
aws_s3_bucket.website: Creation complete after 5s [id=simplechat-web-85fce3317ed1a98ca7c65d56a7]
aws_s3_bucket_public_access_block.website: Creating...
aws_s3_object.index_html: Creating...
aws_s3_bucket_cors_configuration.website: Creating...
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]: Creating...
aws_cloudfront_distribution.website: Creating...
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]: Creating...
aws_s3_bucket_public_access_block.website: Creation complete after 1s [id=simplechat-web-85fce3317ed1a98ca7c65d56a7]
aws_s3_object.index_html: Creation complete after 1s [id=simplechat-web-85fce3317ed1a98ca7c65d56a7/index.html]
aws_s3_bucket_cors_configuration.website: Creation complete after 1s [id=simplechat-web-85fce3317ed1a98ca7c65d56a7]
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]: Creation complete after 3s [id=simplechat-web-85fce3317ed1a98ca7c65d56a7/assets/index-CcxwEGk7.css]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]: Creation complete after 3s [id=simplechat-web-85fce3317ed1a98ca7c65d56a7/assets/index-Y9S7VBKr.js]
aws_lambda_function.chat: Still creating... [00m10s elapsed]
aws_cloudfront_distribution.website: Still creating... [00m10s elapsed]
aws_lambda_function.chat: Creation complete after 18s [id=simplechat-chat]
aws_lambda_permission.api_gateway: Creating...
aws_api_gateway_integration.chat_post: Creating...
aws_api_gateway_integration.chat_post: Creation complete after 0s [id=agi-qpoh118wm5-rz462g-POST]
aws_api_gateway_deployment.chatbot: Creating...
aws_lambda_permission.api_gateway: Creation complete after 0s [id=AllowAPIGatewayInvoke]
aws_api_gateway_deployment.chatbot: Creation complete after 1s [id=wog7q6]
aws_api_gateway_stage.prod: Creating...
aws_api_gateway_stage.prod: Creation complete after 1s [id=ags-qpoh118wm5-prod]
aws_s3_object.config_js: Creating...
aws_s3_object.config_js: Creation complete after 1s [id=simplechat-web-85fce3317ed1a98ca7c65d56a7/config.js]
aws_cloudfront_distribution.website: Still creating... [00m20s elapsed]
aws_cloudfront_distribution.website: Still creating... [00m30s elapsed]
aws_cloudfront_distribution.website: Still creating... [00m40s elapsed]
aws_cloudfront_distribution.website: Still creating... [00m50s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m00s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m10s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m20s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m30s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m40s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m50s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m00s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m10s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m20s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m30s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m40s elapsed]
aws_cloudfront_distribution.website: Creation complete after 2m50s [id=E39EAV3RJFAUNL]
data.aws_iam_policy_document.website_bucket: Reading...
data.aws_iam_policy_document.website_bucket: Read complete after 0s [id=2209657849]
aws_s3_bucket_policy.website: Creating...
aws_s3_bucket_policy.website: Creation complete after 1s [id=simplechat-web-85fce3317ed1a98ca7c65d56a7]
Releasing state lock. This may take a few moments...

Apply complete! Resources: 36 added, 0 changed, 0 destroyed.


- 気づき・疑問：
デプロイについて理解できた！でも、実際に作るとなるとまだ厳しそう。。。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：コスト把握

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
【AWS月額費用の試算】

前提
・利用者数：200人
・利用頻度：1人あたり1日10回
・稼働日数：月30日
・モデル：Amazon Nova Lite（us.amazon.nova-lite-v1:0）
・1回あたり：入力401トークン、出力21トークン
・為替：1ドル＝150円

月間呼び出し回数
200人 × 10回/日 × 30日 ＝ 60,000回/月

Bedrockの月額
60,000回 ×（401 × $0.06 ÷ 1,000,000 ＋ 21 × $0.24 ÷ 1,000,000）
＝ $1.746/月
＝ 約262円/月

- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
