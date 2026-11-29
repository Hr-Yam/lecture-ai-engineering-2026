# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：app.agent
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：外部サーバがシームレスに利用できることは非常に有益だが、情報の共有など注意しての利用が必須だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py を開き、TODO の行の下に、右の最
後の 1 行を書き足した。
- 結果：追加したツールが呼び出されている事を確認できた。
- 気づき・疑問：エージェント側を変更せずに、ツール呼び出しが使えることはとても便利で良い。
