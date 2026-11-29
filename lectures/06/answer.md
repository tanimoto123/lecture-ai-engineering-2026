# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

-- STEP 1 のツールの名前：
  - `app.agent`：`search_materials`
  - `app.mcp_agent`：`glossary_search_glossary`
- STEP 2 の [tool call]：
  ```
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```
- STEP 3 の [tool call]：
  ```
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  [tool call]   glossary_search_glossary({'query': 'MCP'})
  ```
- STEP 4 の [tool call]：
  ```
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 Versioning overview', 'topics': ['general']})
  ```
- 気づき・疑問：
  - 気づき：設定ファイルに `fetch` と `aws` を追加するだけで、使えるツールが1個から2個、さらに7個に増えた。
  - 疑問：STEP 3では、Webページを取得したあとに用語集も調べていた。モデルへの指示やツールの説明文は、ツールを選ぶ順番にどのくらい影響するのだろうか。
## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：演習で使った用語集の MCP サーバーに、ツールをもう 1 つ公開します（
- 結果：$ uv run python -m app.mcp_agent --trace "第2回の講義の要約を教えてください。"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回の講義の要約は以下の通りです。

### 第2回 ファインチューニングとLoRA

#### この回のねらい
- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルをLoRAで学習させる

#### 要点
1. **事前学習とファインチューニング**：事前学習で汎用的な言語能力を身につけたモデルを、目的に合うデータで追加学習させるのがファインチューニング。
2. **向く場面・向かない場面**：出力形式や口調、特定タスクの振る舞いを身につけさせるのに向く。新しい事実や頻繁に変わる情報は、ツールや外部データで参照させるほうが向くことが多い。
3. **SFT**：入力と望ましい出力のペアで学習させる。データの質と形式が結果を大きく左右する。
4. **PEFTとLoRA**：全パラメータを更新せず、小さな低ランク行列だけを学習する。必要なGPUメモリと保存容量を大きく減らせる。主なハイパーパラメータはランク r、学習率、エポック数。
5. **QLoRAとの関係**：QLoRAはベースモデルの重みを4bitに量子化して保持し、その上でLoRAのアダプタだけを学習する方法。重みのメモリが減る一方、学習は速くならず、量子化の誤差で出力が変わることがある。演習ではモデルがT4に載るためLoRAで学習し、4bitで読み込んだときの違いは発展で確かめる。
6. **過学習に注意**：学習に使わない検証データで性能を確かめる。

#### 演習で体験すること
- Colab上で小さなモデル（Qwen3.5-0.8B）を架空FAQのデータでLoRA学習させ、JSON形式の遵守率と内容正解率を学習前後で比べる
- 形式は学習で身につくが、FAQにない質問への判断（確認を求めるか断定するか）までは保証されないことを確かめる

#### 関連用語
事前学習 / ファインチューニング / SFT / PEFT / LoRA / ランク / QLoRA / 量子化 / 学習率 / エポック / 過学習 / ハルシネーション

---
関係する回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,948 tokens / 出力 551 tokens / モデル応答 2 回
- 気づき・疑問：
