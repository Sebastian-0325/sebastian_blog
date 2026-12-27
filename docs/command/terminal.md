---

sidebar_position: 1

---

# 終端機

## 圖片

``` 
find . -maxdepth 1 -name "*.JPG" | head -n 3 | xargs -I {} cp {} ./test1/ 
```
```
 mogrify -resize "700x700>" -define jpeg:extent=150kb *.JPG 
```
壓縮所有JPG成700x700，150kb

```
for f in *.JPG; do [ -f "$f" ] || continue; convert  "$f" -resize "700x700>" -define jpeg:extent=150kb "test1/$f"; done

```

## ranger
### 基本移動(Vim 風格)
 ----     -----
| 按鍵 |	功能|
| ---- |-------|
|`h / ←`|	回上層目錄|
|`l / → / Enter`|	進入目錄或開啟檔案|
|`j / ↓`|	往下|
|`k / ↑`|	往上|
|`gg`|跳到最上面|
|`\G	`|跳到最下面|
|`H / L	`|在瀏覽歷史中後退 / 前進|
|`Ctrl+f / Ctrl+b`|	往下 / 往上翻頁|

### 快速跳轉目錄

按鍵	功能

gh	家目錄 ~

gr	根目錄 /
ge	/etc
gu	/usr
gd	/dev
g/	/
cd 路徑	先按 :,再輸入 cd /path
### 檔案操作
按鍵	功能
yy	複製(yank)
dd	剪下
pp	貼上
po	貼上並覆蓋
dD	刪除(會要求確認)
cw	重新命名
a	在檔名尾端重新命名
I	在檔名開頭重新命名
:mkdir 名稱	建立資料夾
:touch 檔名	建立檔案
### 選取檔案
按鍵	功能
Space	選取 / 取消選取目前項目
v	全選 / 反選
V	進入視覺選取模式
uv	取消所有選取

選取後可搭配 yy、dd、dD 一次操作多個檔案。

### 搜尋與篩選
按鍵	功能
/	搜尋
n / N	下一個 / 上一個結果
zf	即時篩選檔名
zh	顯示 / 隱藏隱藏檔
:find 關鍵字	尋找
### 排序

按 o 加上字母:

os 依大小
ob 依名稱
om 依修改時間
ot 依類型
or 反向排序
分頁(Tabs)
按鍵	功能
Ctrl+n	開新分頁
Ctrl+w	關閉分頁
Tab / Shift+Tab	切換分頁
執行指令
: 進入 ranger 指令模式
! 或 s 執行 shell 指令
S 在目前目錄開啟 shell(輸入 exit 回到 ranger)
r 選擇用哪個程式開啟檔案
離開
q 離開
Q 離開所有分頁
