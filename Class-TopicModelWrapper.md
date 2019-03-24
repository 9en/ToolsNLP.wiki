# TopicModelWrapper()
トピックモデルを実行する `※現状LDAのみ対応`
## parameter
* data
    * 入力データ
    *  `[[entry_id1, sentence1], [entry_id2, sentence2], ]` 形式
* config_mw
    * MecabWrapperのパラメータを設定
    * デフォルト設定
```
       config_mw = {
                    'dicttype':'ipadic'
                    ,'userdict': ''
                    ,'stopword': ''
                    }
```
* config_tn
    * MecabWrapper.tokenizeのパラメータを設定
    * デフォルト設定
```
        config_tn = {
                    'pos_filter': [['名詞', '一般', '*']]
                    ,'is_normalized': True
                    ,'is_org': True
                    ,'is_pos': False
                    }
```
* kwargs
    * トピックモデルの設定
    * デフォルト設定
```
        kwargs = {
                # 基本設定
                ,'stop_term_limitcnt': 3
                ,'topic_doc_threshold': 0.01
                # コーパス設定
                ,'is_1len': True
                ,'is_term_fq': True
                # LDA設定
                ,'num_topics': 100
                ,'iterations': 100
                ,'alpha': 'auto'
                }
```
* kwargs(詳細)
    * 基本設定
        * stop_term_limitcnt: 単語頻度がn以下を除外する
        * topic_doc_threshold: トピックに対して紐づけるドキュメントのスコアの閾値
    * コーパス設定
        * is_1len: 形態素解析後の英数字の文字列が1のものを除外するかどうか
        * is_term_fq: 単語出現頻度のフィルタを実施するかどうか
    * LDA設定
        * num_topics: トピック数
        * iterations: イテレーション回数
        * alpha: アルファの設定

## サンプル
```
>>> import ToolsNLP
>>> data = [i.strip('\n').split('\t') for i in open('data.tsv', 'r')]
>>> # data[:1] output:[['http://news.livedoor.com/article/detail/4778030/', '友人代表のスピーチ、独女はどうこなしている？ ...]]
>>> 
>>> t = ToolsNLP.TopicModelWrapper(data=data, config_mw={'dicttype':'neologd'})
read data ...
documents count => 5,980
tokenize text ...
make corpus ...
all token count => 24,220
topic count => 100
make topic model ...
make output data ...
DONE
>>> 
```

# get_topic2topdoc_list()
トピック別のドキュメントのスコア上位のentry_idのデータフレームを出力する
## parameter
* topic_count
    * 出力するトピック数
    * デフォルト：20
* top_n
    * 出力する記事のスコア上位n
    * デフォルト：10

## サンプル
```
>>> import ToolsNLP
>>> data = [i.strip('\n').split('\t') for i in open('data.tsv', 'r')]
>>> t = ToolsNLP.TopicModelWrapper(data=data, config_mw={'dicttype':'neologd'})
read data ...
documents count => 5,980
tokenize text ...
make corpus ...
all token count => 24,220
topic count => 100
make topic model ...
make output data ...
DONE
>>> 
>>> t.get_topic2topdoc_list().head()
topic                                               url    weight
103      84  http://news.livedoor.com/article/detail/5022412/  0.973764
274      84  http://news.livedoor.com/article/detail/5476676/  0.963469
1149     84  http://news.livedoor.com/article/detail/6468311/  0.955912
1197     84  http://news.livedoor.com/article/detail/6505621/  0.945417
1022     84  http://news.livedoor.com/article/detail/6374433/  0.910676
```


# get_topic2doccnt_plot()
トピック別の記事数の棒グラフが出力
## parameter
* topic_count
    * 出力するトピック数
    * デフォルト：50

## サンプル
```
>>> import ToolsNLP
>>> data = [i.strip('\n').split('\t') for i in open('data.tsv', 'r')]
>>> t = ToolsNLP.TopicModelWrapper(data=data, config_mw={'dicttype':'neologd'})
read data ...
documents count => 5,980
tokenize text ...
make corpus ...
all token count => 24,220
topic count => 100
make topic model ...
make output data ...
DONE
>>> 
>>> t.get_topic2doccnt_plot()
```

![c9618080-08f9-11e9-967e-46dd32813def](https://user-images.githubusercontent.com/23630426/54873575-2d71e300-4e1c-11e9-90d5-d9407bdc2041.png)


# get_topic2term_plot()
トピック別の単語のワードクラウドが出力
## parameter
* topic_count
    * 出力するトピック数
    * デフォルト：20
* term_count
    * トピックに対して紐づくterm数
    * デフォルト：200

## サンプル
```
>>> import ToolsNLP
>>> data = [i.strip('\n').split('\t') for i in open('data.tsv', 'r')]
>>> t = ToolsNLP.TopicModelWrapper(data=data, config_mw={'dicttype':'neologd'})
read data ...
documents count => 5,980
tokenize text ...
make corpus ...
all token count => 24,220
topic count => 100
make topic model ...
make output data ...
DONE
>>> 
>>> t.get_topic2term_plot()
```

![1ba2a180-08fa-11e9-8f21-d3bc7448e319](https://user-images.githubusercontent.com/23630426/54873577-319e0080-4e1c-11e9-93be-5579de1abcaf.png)

![16dded80-08fa-11e9-8fd3-683f4c109e95](https://user-images.githubusercontent.com/23630426/54873580-3793e180-4e1c-11e9-8232-261f5df73888.png)

![19404780-08fa-11e9-82f9-cef909564d2d](https://user-images.githubusercontent.com/23630426/54873581-3a8ed200-4e1c-11e9-837c-3fd0d76e2414.png)

![e4cc8b80-08f9-11e9-80e4-2d21d9244704](https://user-images.githubusercontent.com/23630426/54873582-3ebaef80-4e1c-11e9-8f44-fbb3a62f36e7.png)

![e72ee580-08f9-11e9-875d-4b2d3b9cf176](https://user-images.githubusercontent.com/23630426/54873584-42e70d00-4e1c-11e9-8580-d3e63516db5d.png)

![ea29d600-08f9-11e9-845a-6beb7a3af498](https://user-images.githubusercontent.com/23630426/54873585-467a9400-4e1c-11e9-9a91-75544cc57c48.png)

![1e04fb80-08fa-11e9-8138-798fbe51e5f9](https://user-images.githubusercontent.com/23630426/54873586-4aa6b180-4e1c-11e9-911d-38d05c3c5800.png)
