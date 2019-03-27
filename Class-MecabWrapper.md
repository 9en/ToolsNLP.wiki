# MecabWrapper()
Mecabのインスタンスを生成する
## parameter
* dicttype
    * 参照する辞書のタイプを指定
    * ipadic(defalt) or neologd
* userdict
    * ユーザ辞書ファイルのファイル名を指定
    * サンプルユーザ辞書ファイル
        * `オオカミくんには騙されない,0,0,0,名詞,固有名詞,一般,*,*,*,オオカミくんには騙されない,オオカミクンニハダマサレナイ,オオカミクンニハダマサレナイ`
    * ※最終行に改行があるとエラーになるので注意
* stopword
    * ストップワードのファイル名を指定
    * 1行1単語で改行してファイルを作成する
* noundict
    * センチメント分析用の名詞辞書ファイルのファイル名を指定
    * サンプルファイル(p:ポジティブ,n:ネガティブ,e:ニュートラル)

        醵金,p<br>
        隘路,n
* wagodict
    * センチメント分析用の用言辞書ファイルのファイル名を指定
    * サンプルファイル(ポジ:ポジティブ,ネガ:ネガティブ)

        あがく,ネガ<br>
        颯爽 の,ポジ
* negation
    * センチメント分析用の打消し語の指定
    * 例：['ず','ない']
    * デフォルト：['ない', 'ず', 'ぬ']

## サンプル
```
>>> import ToolsNLP
>>> text = '稲垣吾郎さん、草彅剛さん、香取慎吾さんの3人によるレギュラー番組 『7.2 新しい別の窓』や『オオカミくんには騙されない』'
>>>
>>> m = ToolsNLP.MecabWrapper()
>>> m.tokenize(sentence=text)
'稲垣 吾郎 さん 、 草 彅剛 さん 、 香取 慎吾 さん の 3 人 による レギュラー 番組 『 7 . 2 新しい 別 の 窓 』 や 『 オオカミ くん に は 騙す れる ない 』'
>>>
>>> m = ToolsNLP.MecabWrapper(dicttype='neologd')
>>> m.tokenize(sentence=text)
'稲垣吾郎 さん 、 草彅剛 さん 、 香取慎吾 さん の 3人 による レギュラー番組 『 7 . 2 新しい別の窓 』 や 『 オオカミ くん に は 騙す れる ない 』'
>>>
>>> m = ToolsNLP.MecabWrapper(dicttype='neologd', userdict='userdict.dict')
>>> m.tokenize(sentence=text)
'稲垣吾郎 さん 、 草彅剛 さん 、 香取慎吾 さん の 3人 による レギュラー番組 『 7 . 2 新しい別の窓 』 や 『 オオカミくんには騙されない 』'
>>>
>>> m = ToolsNLP.MecabWrapper(dicttype='neologd', userdict='userdict.dict', stopword='stopword.txt')
>>> m.tokenize(sentence=text)
'稲垣吾郎 、 草彅剛 、 香取慎吾 の による レギュラー番組 『 7 . 2 新しい別の窓 』 や 『 オオカミくんには騙されない 』'
```
# tokenizer()
形態素解析をする

## parameter
* sentence
    * 入力テキスト
* pos_filter
    * 品詞フィルタ（3階層まで指定する）
    * 複数ある場合は配列で追加する
    * サンプル
        * `[['名詞', '一般', '*']]`
        * `[['名詞', '一般', '*'], ['名詞', '固有名詞', '一般']]`
    * 参考URL：http://www.unixuser.org/~euske/doc/postag/
        * ※IPA品詞体系
* is_normalized
    * 入力テキストを正規化するかどうか
    * neologd推奨の方法にて正規化：https://github.com/neologd/mecab-ipadic-neologd/wiki/Regexp.ja
    * デフォルトがTrue（正規化する）
* is_org
    * 形態素解析後、標準系（原形）に変換するかどうか
    * 名詞でもカタカナ英語を英語に変換してくれたりするので名詞だけでもTrueにするのを推奨
    * デフォルトがTrue（標準系に変換する）
* is_pos
    * 出力結果に品詞体系を追加するかどうか
    * デフォルトがFalse（品詞体系を追加しない）
* is_list
    * 出力結果を配列にするか文字列にするかどうか
    * デフォルトがFalse（文字列出力）


## サンプル
```
>>> import ToolsNLP
>>> text = '稲垣吾郎さん、草彅剛さん、香取慎吾さんの3人によるレギュラー番組 『7.2 新しい別の窓』や『オオカミくんには騙されない』'
>>> m = ToolsNLP.MecabWrapper(dicttype='neologd', userdict='userdict.dict', stopword='stopword.txt')
>>> m.tokenize(sentence=text)
'稲垣吾郎 、 草彅剛 、 香取慎吾 の による レギュラー番組 『 7 . 2 新しい別の窓 』 や 『 オオカミくんには騙されない 』'
>>>
>>> m.tokenize(sentence=text, pos_filter=[['名詞', '固有名詞', '一般']])
'草彅剛 レギュラー番組 新しい別の窓 オオカミくんには騙されない'
>>>
>>> m.tokenize(sentence=text, pos_filter=[['名詞', '固有名詞', '一般']], is_pos=True)
'草彅剛:名詞-固有名詞-一般 レギュラー番組:名詞-固有名詞-一般 新しい別の窓:名詞-固有名詞-一般 オオカミくんには騙されない:名詞-固有名詞-一般'
>>>
>>> m.tokenize(sentence=text, pos_filter=[['名詞', '固有名詞', '一般']], is_list=True)
['草彅剛', 'レギュラー番組', '新しい別の窓', 'オオカミくんには騙されない']
>>>
>>> m.tokenize(sentence=text, pos_filter=[['名詞', '固有名詞', '一般'], ['名詞', '固有名詞', '人名']])
'稲垣吾郎 草彅剛 香取慎吾 3人 レギュラー番組 新しい別の窓'
```

# tokenize_sentiment()
* ポジネガ分析をする
* [東北大学 乾・岡崎研究室の日本語評価極性辞書を利用する](http://www.cl.ecei.tohoku.ac.jp/index.php?Open%20Resources%2FJapanese%20Sentiment%20Polarity%20Dictionary)
* ルールベースの適用
    * 「ない」、「ぬ」、「ず」はスコアを逆転させる
* スコアの計算
    * 文章に区切り、ポジ（1）ネガ(-1)ニュートラル（0）の合計数を文章内の辞書出現単語数で割った値

## parameter
* text
    * 入力テキスト
* is_term
    * ポジネガ単語別の評価値を表示するかどうか
    * デフォルトがFalse（ポジネガ単語を表示しないで集計結果のみ）

## サンプル
```
>>> import ToolsNLP
>>> text = 'この2人のやりとりはやっぱり面白い！観てて飽きない！'
>>> m = ToolsNLP.MecabWrapper(dicttype='neologd')
>>> m.tokenize_sentiment(text=text)
[1.0, 1.0]
>>>
>>> m.tokenize_sentiment(text=text, is_term=True)
[{'score': 1.0, 'cnt': 1, 'polarities': [['面白い', 1]]}, {'score': 1.0, 'cnt': 1, 'polarities': [['飽きる-ない', 1]]}]
>>>
```
