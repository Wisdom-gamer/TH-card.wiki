注1:value/value_mode/value_new/value_read只能填1个。

注2:所有支持【value】的都支持【value_read】，效果表中不再赘述

# 表达式和API
## 表达式
<self.tags.[tagname]>用于检查标记数量，例如<self.tags.黑暗>可以检查自身黑暗标记数量。

##API

支持函数:

* value_read 读取后在内部进行四则运算，例如"value_read":"2+<self.tags.黑暗>"

特殊js:

* readmapsideType 检查场上拥有特定sidetype的卡牌数量，传参格式为"sidetype;乘法数(在加法之后，取整之前和该数相乘);类型(int向下取整，inth向上取整，floot保留浮点数);是否计入自身(数字，0不计入，1计入)"



# 卡牌和标记的子json格式:
部分是卡牌或标记专用，有标识。

* MP:卡牌的MP消耗，填整数。

* sidetype:卡牌的初始标签，用于其它调用，当前已被模块readmapsideType使用，移动到坟场时，如有temp则改为直接移除，如无temp且有other则移动到另一方的坟场。

* tag:卡牌/标记的tag，用于触发别的卡牌/标记，用;分割，示例:"tag":"havecard;handcarddamage"

##效果

* 【必填，对于需要被动触发的效果】 rule:用于被动触发的效果，用;分割，匹配tag，当rule存在和tag相同的字段时效果被触发。

* siderule:哪方的效果会触发这个效果，self为自身，other为对方，all或不填为任意一方都会。

### 效果/伤害修改
修改传入的伤害值，如果直接攻击应当使用伤害。
* random:填0~1的浮点数，代表触发修改的概率。
* 【必填】value:和这个值进行加法运算，负值为降低伤害，正值为增加伤害。
* value_mode:标记可用，替代value，在mode的规则处理后，伤害和这个值进行加法运算。
* value_readmax 和value_read同时使用，计算后，如果高于则强制设置为次值)
* value_readtype 和value_read同时使用，填入int则向下取整，否则沿用浮点数)
* mode:标记专用，当前只有【onefull】功能，代表将value_mode和标记量进行乘法运算。
* 【必填】type:伤害类型，需要匹配才会修改。

### 效果/标记
#### 效果/标记/[标记名称]
所有标记的修改如果导致标记低于0则视为0，支持多个标记，需要分别在每个标记名称内填效果。
* 【废弃】add:增加这个值。 (废弃，请使用value替代，未来会移除)
* 【废弃】delete:减少这个值。 (废弃，请使用value替代，未来会移除)
* 【必填】value:和这个值进行加法运算，负值减少标记，正值增加标记。
* 【必填】side:self代表己方，other代表对方，all代表双方。

### 效果/伤害

* value:伤害值 <=0则无判定。
* type:伤害类型，配合伤害修改使用，如不填则为无类型伤害，不会触发任何伤害修改效果。

### 效果/抽卡

* value:抽卡数量 // 此处不支持value_read，如有支持的需求请提交请求。

### 效果/获取卡

#### 效果/获取卡/[要获取的卡名称]

* value:获取卡数量 // 此处不支持value_read，如有支持的需求请提交请求。
* sidetype:额外增加的sidetype标签，多个标签用;分割，

### 效果/卡牌选择

* 【必填】mode:被选择的卡处理方式，remove为丢弃到场上，delete为从战斗中移除，get为移动到newcardside指定方的手牌，copy为复制并加入到newcardside指定方的手牌。
* 【必填】pick:如果是random则随机选择，pick则手动选择(敌人永远会随机选择)。
* 【必填】value:选择卡牌的数量。
* 【必填】side:选择哪方的卡牌，other为另一方，self为该效果所属卡牌方。
* sidetypechange:增减卡牌的sidetype标签。
* 【必填，当mode为get或copy时】newcardside:给予哪方新牌。