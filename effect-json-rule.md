注1:value/value_js/value_new/value_read只能填1个，否则会出BUG。

注2:所有支持【value】的都支持【value_read】和【value_js】，效果表中不再赘述

# 表达式和API
## 表达式
<self.tags.[tagname]>用于检查标记数量，例如<self.tags.黑暗>可以检查自身黑暗标记数量。

## API

特殊规则:

* tag

ID为moreturn的标记会在结束回合时提供额外回合并自减。
名称为"noability"的标记会禁用技能。

支持函数:

value扩展:

* value_read 读取后在内部进行四则运算，例如"value_read":"2+<self.tags.黑暗>" 得到2+使用者黑暗标记的值。
* value_js 调用指定的特殊js，需要配合input使用，参见下方示例。

特殊js:

在效果内使用，rule_js返回true/false value_js返回数字。

参数使用input，用;分割，留空不传参数。

* advvalueread
计算表达式，返回数字。

参数1:value_read的等价传参。

参数2:取整方式，int向下取整，inth向上取整，留空保留小数。

参数3:上限，结果不会高于该值，留空无上限。

示例调用:

    "value_js":"advvalueread",

    "input":"<other.tags.冻结>/10;int;1"

* readmapsideType 
检查场上拥有特定sidetype的卡牌数量，传参格式为"sidetype;乘法数(在加法之后，取整之前和该数相乘);类型(int向下取整，inth向上取整，floot保留浮点数);是否计入自身(数字，0不计入，1计入)"

* checkmp
检查卡牌MP消耗，返回布尔值。

参数1:数字，和这个数字检查。

参数2:符号，> = <，进行数学运算。

参数3:类型，use为实际MP消耗，base为基础MP消耗。

示例调用:

    "rule_js":"checkmp",

    "input":"0;=;use",

* checksidetype

检查触发效果的卡牌是否有特定sidetype，返回布尔值。

参数1:sidetype名称。

参数2:in为包含，out为不包含。

示例调用:

    "rule_js":"checksidetype",

    "input":"typeNormal;in",

# 卡牌和标记的子json格式:
部分是卡牌或标记专用，有标识。

* MP:卡牌的MP消耗，填整数。

* 【必填】类型:分为基本卡 道具卡 反制卡 装备卡。

* startonadd:装备卡专用，填1可在装备时触发效果，否则只能等待rule触发(填1不阻止rule触发)。

* 【必填】sidetype:卡牌的初始标签，用于其它调用，当前已被模块readmapsideType使用，移动到坟场时，如有temp则改为直接移除，如无temp且有other则移动到另一方的坟场。

示例调用:"sidetype":"typeNormal" 卡牌属性为普通。

* tag:卡牌/标记的tag，用于触发别的卡牌/标记，用;分割，示例:"tag":"havecard;handcarddamage"

##效果
[rule;siderule;rule_js;input]支持在效果组内写，如果写在效果组内，则覆盖效果的通用触发规则。

效果_2 效果_3 等可以添加序列判定的效果，缺号则终止。

* 【必填，对于需要被动触发的效果】 rule:用于被动触发的效果，用;分割，匹配tag，当rule存在和tag相同的字段时效果被触发。

* rule_js:如果rule匹配，调用js进行高级检查，被调用的js必须返回布尔值。
* input:配合rule_js使用，传入值。

* siderule:哪方的效果会触发这个效果，self为自身，other为对方，all或不填为任意一方都会。

### 效果/伤害修改
修改传入的伤害值，如果直接攻击应当使用伤害。
* random:填0~1的浮点数，代表触发效果的概率。
* loop:填整数，重复次数，每次独立random。
* 【必填】value:和这个值进行加法运算，负值为降低伤害，正值为增加伤害。
* value_new:用这个值覆盖原值。
* 【已移除】value_mode:标记可用，替代value，在mode的规则处理后，伤害和这个值进行加法运算。
* 【已移除】value_readmax 和value_read同时使用，计算后，如果高于则强制设置为次值)
* 【已移除】value_readtype 和value_read同时使用，填入int则向下取整，否则沿用浮点数)
* 【已移除】mode:标记专用，当前只有【onefull】功能，代表将value_mode和标记量进行乘法运算。
* 【必填】type:伤害类型，用;分割，需要匹配才会修改，填入unconstrained匹配任意伤害类型。

### 效果/标记
* random:填0~1的浮点数，代表触发效果的概率，1必定触发。
* loop:填整数，重复次数，每次独立random。
#### 效果/标记/[标记名称]
所有标记的修改如果导致标记低于0则视为0(清楚标记)，支持多个标记，需要分别在每个标记名称内填效果。

#####效果/标记/[标记名称]/[side]
side的意思是触发后给哪方，可以填self(持有方) other(另一方) all(双方)，单个标记同时支持3个参数，重复填写。

* 【必填】value:和这个值进行加法运算，负值减少标记，正值增加标记。
* 【顺手实现的，不推荐用】value_new:将标记赋值为这个值。
* 【必填】side:self代表己方，other代表对方，all代表双方。

### 效果/伤害

* random:填0~1的浮点数，代表触发效果的概率。
* loop:填整数，重复次数，每次独立random。
* value:伤害值 <=0则无判定。
* type:伤害类型，配合伤害修改使用，如不填则为无类型伤害，不会触发任何伤害修改效果(带有unconstrained的伤害修改例外)。

### 效果/抽卡

* random:填0~1的浮点数，代表触发效果的概率。
* loop:填整数，重复次数，每次独立random。
* value:抽卡数量 牌库为空不抽。

### 效果/获取卡

#### 效果/获取卡/[要获取的卡名称]

* value:获取卡数量
* sidetype:sidetype标签的修改，用+|和-|作为增减标识符多个标签用;分割，示例调用:
"sidetype":"-|typeIce;+|typeFire" 移除冰属性，添加火属性。

### 效果/数值修改

* random:填0~1的浮点数，代表触发效果的概率。
* loop:填整数，重复次数，每次独立random。

#### 效果/数值修改/[路径]
示例调用:
    "数值修改":{
      "fight.<selfside>.MAXMP":{ /* 为自己增加 */
      "value":1
      }

* [路径]格式为fight.player.字段或fight.enemy.字段，可用字段为HP、MAXHP、MP、MAXMP，可用<selfside>和<otherside>代替player或enemy，代表效果触发方和另一方。
* value:和当前数值进行加法运算。
* value_new:用该值进行覆盖。


### 效果/卡牌选择

* random:填0~1的浮点数，代表触发效果的概率。
* loop:填整数，重复次数，每次独立random。
* 【必填】mode:被选择的卡处理方式，remove为丢弃到场上，delete为从战斗中移除，get为移动到newcardside指定方的手牌，copy为复制并加入到newcardside指定方的手牌。
* 【必填】pick:如果是random则随机选择，pick则手动选择(敌人永远会随机选择)。
* 【必填】value:选择卡牌的数量。
* 【必填】side:选择哪方的卡牌，other为另一方，self为该效果所属卡牌方。
* sidetypechange:增减卡牌的sidetype标签。
* 【必填，当mode为get或copy时】newcardside:给予哪方新牌。