# 繪文字

配方：℞ **`emoji`**

[Rime](https://rime.im) 繪文字

本方案使用八股文及默認方案所用字型，**默認方案的簡繁轉換可正常使用**。

如與其它 OpenCC 轉換並用，建議將本條 `simplifier` 置於 `filters` 首位（`emoji_suggestion.yaml` 已如此設計）。

如使用自定詞典，且詞典內所用字型與八股文不同者，請自行調整本方案轉換表用字。

## 自動裝配到輸入方案

使用 [東風破 /plum/](https://github.com/rime/plum) 自動裝配。

例如，在「朙月拼音」方案中啓用繪文字，須傳入參數 `schema=luna_pinyin`：

```sh
rime install emoji:customize schema=luna_pinyin --deploy --frontend auto
```

更多用法，請參閱 [東風破](https://github.com/rime/plum)、[配方文檔](https://github.com/rime/home/wiki/Recipes)。更多配方見 [rime.im/recipes](https://rime.im/recipes/)。

## 自助安裝

1. 下載`opencc`檔案夾內容，將完整檔案夾放入 Rime 用戶檔案夾內

2. 將 [`emoji_suggestion.yaml`](emoji_suggestion.yaml) 內的配置內容加入方案的 .custom 檔

## 授權條款

見 [LICENSE](LICENSE)
