# アイテム作成の仕組み

現時点で考えてることをメモ程度に書いとく  

アイテムのデータをスプレッドシートで管理する  
アイテムのデータをspreadsheetAPIで拾ってjsonファイルやmcfunctionを生成する  
生成するコマンドをdiscord botを利用して実行できるようにする  

## アイテム生成の流れ

### 当初の予定

loot tableを用意してgive  

#### 問題点

一つのloottableに全てのデータを入れると後からの編集がだるい  
特にステータスをいじることになった時、spreadsheet書き換えてファイル生成、一部のloreの描き直しっていう操作になるので大量の変更には全く対応できない。  
spread sheetのデータとデータパック内でのデータの整合性が取れなくなる可能性がある  
自動生成できる部分とできない部分が同ファイル内にあるため編集の流れが綺麗じゃない  

### 今後の予定

適当なアイテムを生成する(どのカスタムアイテムでも同じ)  
そのアイテムに対してitem modifierを適用していき、目的のアイテムに書き換える  

#### 例

生成用function  
`item:give/<id>`の形で呼び出すことを想定  

```generate.mcfunction
# 適当な位置のチェストとかに元となるアイテムを突っ込む
item replace block 0 0 0 container.0 dirt

# アイテムを置き換える
item modify block 0 0 0 container.0 item:generate/<id>/setitem

# アイテム名を置き換える
item modify block 0 0 0 container.0 item:generate/<id>/setitemname

# カスタムデータを書き換える
item modify block 0 0 0 container.0 item:generate/<id>/setcustomdata

# アイテムコストのloreを追加
item modify block 0 0 0 container.0 item:generate/<id>/addlore_itemcost

# ステータスのloreを追加
item modify block 0 0 0 container.0 item:generate/<id>/setlore_stats_mainhand
# 部位ごとにステータスがある場合はその分だけ適用
item modify block 0 0 0 container.0 item:generate/<id>/setlore_stats_offhand

# スキルのloreとカスタムデータを追加
item modify block 0 0 0 container.0 item:generate/add_skills/<skillid_1>/addlore
item modify block 0 0 0 container.0 item:generate/add_skills/<skillid_2>/addcustomdata
# こちらも複数ある場合は順次追加
item modify block 0 0 0 container.0 item:generate/add_skills/<skillid_1>/addlore
item modify block 0 0 0 container.0 item:generate/add_skills/<skillid_2>/addcustomdata

# 他のmodifierを書き換える場合はここも追加
item modify block 0 0 0 container.0 item:generate/<id>/set_others

# フレーバーテキスト
item modify block 0 0 0 container.0 item:generate/<id>/set_flavor


```

#### 利点

人の手で編集するべき部分と自動生成された部分が明確になる  
ファイルごとに何を設定しているかが明確になる
customdataなどの値については全て自動生成なのでデータの整合性が取れなくなる可能性が少ない  

#### 欠点

処理としては少し重め  
chestからアイテムを出す場合には少し面倒なシステムが必要になる  
