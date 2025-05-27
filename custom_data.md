# cpvp

 ## regularitem  
通常アイテムタグ
 ## stats 
 ### 部位(mainhand,offhand,perk,helmet,chestplate,leggings,boots)
  #### maxhp  
  #### maxmp  
数値  
  #### mr
マナ回復+%  
  #### normaldef  
物理防御  
  #### magicdef  
魔法防御  
  #### meleedef  
近接防御  
  #### rangedef  
遠距離防御  
  #### speed  
移動速度+%  
  #### vit  
回復力+%  
  #### normaldmg  
物理火力  
  #### magicdmg  
魔法火力  
  #### meleedmg  
近接火力  
  #### rangedmg  
遠距離火力  
  #### cc  
critical chance% ダメージ二倍  
  #### agi  
回避率% ダメージ無効  
  #### maxeng  
最大充電 これ使って発動するabilityとかあるんじゃね  

全部数値分?bで指定どうぞ

 ## id  
  ### weapon  
  ### magic  
  ### armor  
  ### food  
  ### item  
  ### offhand  
  ### perk  
?bで指定してください。127までしか使えないよ。starからのitemはマイナス側でやってね  

 ## classitem  
class選択時に消したりする時用。  
 ## staritem  
starからのitemを終了時に消すためのtag。だからどのstarでもこれでいいはず
 ## cost  
そのitemのcostを?bで入れる  

 ## mainhanditem:1b  
 ## offhanditem:1b  
 ## perkitem:1b  
 ## helmet:1b  
 ## chestplate:1b  
 ## leggings:1b  
 ## boots:1b  
それぞれどこに付けたら効果(statsboost)があるかを入れる  

 ## Criticalstar  
Critical Starだけに付いてる。多分他のstarも作られる