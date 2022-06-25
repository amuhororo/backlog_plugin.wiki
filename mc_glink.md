# glinkログプラグイン

## 機能
- 選択した `glink` のテキストをログに追加します。

## パラメータ

| パラメータ名 | 必須 | 説明 | 初期値 |
| --- | :---: | --- | --- |
| log_name | × | ログのキャラ名相当部分のテキストを指定します。 |  |
| glink_mark | × | キャラ名相当部分とテキストの間の記号を指定できます。`log_name` を指定した場合のみ有効。 | `backlog` の `mark` or ： |

## 追加タグ

### [mc_glink]
選択した `glink` のテキストをログに追加します。  

| パラメータ名 | 必須 | 説明 | 初期値 |
| --- | :---: | --- | --- |
| log_name | × | ログのキャラ名相当部分のテキストを指定します。 | `plugin` で指定した `log_name` |
| mark | × | キャラ名相当部分とテキストの間の記号を指定できます。`log_name` がある場合のみ有効。 | `plugin` で指定した `glink_mark` |

他、公式の `[glink]` タグと同じパラメータを指定できます。

**サンプルコード**
``` ks
[mc_glink text="選択肢１" log_name="選択！" mark="≫"] ※他パラメータは省略
```

**ログのHTMLコード**
``` html
<b class="backlog_chara_name glink" data-mark="≫">選択！</b><span class="backlog_text glink">選択肢１</span>
```
※backlog を使う場合
``` html
<div class="log glink">
    <b class="backlog_chara_name glink" data-mark="≫">選択！</b>
    <p class="log_text">
        <span class="backlog_text glink">選択肢１</span>
    </p>
</div>
```