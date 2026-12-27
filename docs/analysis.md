# 分析: city-score

- 更新日: 2026-12-27
- 対象: `21f7790`
- 結論: 良い点は、点数計算がテスト付きで分かれていること。弱点は、実データの取得と画面の主観スコアが、コード上は働かないこと。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コード・テスト・画面は動かしておらず、e-Stat と気象庁にも接続していません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- README の「1,741 市区町村を順位づけ」を、今の動作として扱わない。同梱の指標と市区町村の表は、どちらも 53 件で、指標は合成の値(`src/city_score/data/`)。実データでの順位は確かめられていない。
- データ取得を直すときは、テストが通ることだけで完了にしない。`tests/test_estat_collector_fix17.py` は変換の関数を単独で確かめている。取得の入口 `EstatCollector.fetch_all` を、`STAT_TABLES` の変換の種類を含むスタブで通して確かめる。
- 表の ID と指標の作り方は、正しいと仮定しない。`estat_collector.py` の冒頭の説明と `STAT_TABLES` の ID は食い違う。`processors/normalize.py` の `migrant_openness` は、転入超過の「数」と外国人の指標をそのまま平均する作りで、`docs/indicator-spec-v2.md` の「転入超過率」とは合わない。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 正しく動くか | 悪い | 実データの取得は、人口が要る変換で例外になる作り(R1)。画面の主観スコアは、渡すデータの形がエンジンと合わず反映されない(R2)。どちらもコードを読んで判断し、実行はしていない |
| テストと CI | 注意 | `def test` は 122 個(README の記述は 33)。CI はカバレッジ 60% 以上を条件にし、直近 25 件の実行はすべて成功。一方、`ci.yml` は `run-lint: false`。`tests/` に画面(Streamlit)のテストは無い |
| 進み方 | 注意 | コミットは 44 件。機能に関わる修正は 2026-09-12 の `262a921` が最後とみられ、その後は CI・文書・整形が中心。open の Issue は #41・#57、open の PR は #51・#52(どちらも 2026-11 に作成) |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: 点数計算(`scoring/`)、CLI、画面がそろい、合成データでの利用を想定した作りになっている。CI は成功が続いている。
- まとめる材料: まとめ先の候補は、このリポの中からは分からない(未確認)。
- archive の材料: 実データで使うには R1 が要る。README の「次にやること」は #57(配布名の変更)だけ。
- 決めるのに要る事実: 実データで順位を出して使うつもりがあるか、ライブラリとして配布するつもりがあるか。
- 片づけの候補: #41 が求める reusable workflow は、`.github/workflows/ci.yml` にすでに入っている。

## 改善点

### R1 実データの取得が最後まで通るようにする

- 優先: 高
- 観点: 正しく動くか
- 状態: 未着手
- 根拠: `src/city_score/collectors/estat_collector.py` の `STAT_TABLES` には `per1000` と `per10k` の表がある。`_parse_response` が作る表は `code`・`year`・`_raw` だけで、`_apply_transform` は `population` 列が無いと `NotImplementedError` を出す。この呼び出しは `fetch_table` の `try` の外にある。そのため、この 2 表に値が返ると `scripts/fetch_indicators.py` は止まる
- 直し方: 同じファイルで、変換の前に市区町村コードごとの人口を結合する。人口の取得元は、全市区町村を対象にできるもの(`data/municipalities.py` の `build_municipalities_from_estat` が候補。同梱の 53 件では足りない)にする。人口が無い行は、生の数を入れずに欠損にする
- 完了条件: `per1000` と `per10k` の表にスタブの値を返して `fetch_all` を呼ぶテストが通り、出力が人口あたりの値になっている
- Issue: なし

### R2 画面の主観スコアが点数に効くようにする

- 優先: 高
- 観点: 正しく動くか
- 状態: 未着手
- 根拠: `src/ui/streamlit_app.py` の `page_recommend` は `{市区町村コード: 点}` を渡す。`scoring/engine.py` の `score` は `{指標名: {コード: 点}}` を前提にし、指標名に無いキーを読み飛ばす。画面で点と α を変えても、順位は変わらない作りになっている。README は主観スコアのブレンドを特徴に挙げている
- 直し方: 画面の側で、入力した点をどの指標に当てるかを決めて、エンジンの形で渡す(全指標に同じ点を当てるのが今の画面の入力に一番近い)。辞書を組み立てる部分は関数に分けてテストする
- 完了条件: 画面が組み立てた辞書を `ScoringEngine.score` に渡すと、対象の市区町村の点が、主観なしの場合から変わることをテストで確かめられる
- Issue: なし

### R3 インストールした状態でも重みの設定を読めるようにする

- 優先: 中
- 観点: 正しく動くか
- 状態: 未着手
- 根拠: `src/city_score/scoring/profiles.py` の `DEFAULT_CONFIG` は、リポ直下の `config/weights.sample.yaml` を相対位置で指す。`pyproject.toml` の `package-data` は `city_score.data` の CSV だけ。README はリリース種別を `library` としているが、editable でないインストールでは既定の設定が見つからない作り(ビルドは未確認)
- 直し方: 既定の重み設定をパッケージの中に置き、`package-data` に加えて `importlib.resources` で読む。`config/` を参照する文書も合わせる。#57 の配布名の変更より前か、同時に行う
- 完了条件: `python -m build` で作った wheel を新しい venv に入れ、リポの外で `city-score ranking --life-stage single_active` が終了コード 0 になる
- Issue: なし
