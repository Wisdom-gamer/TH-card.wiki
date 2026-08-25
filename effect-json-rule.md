注1:value/value_mode/value_new/value_read只能填1个。
注2:所有支持【value】的都支持【value_read】，效果表中不再赘述
# 表达式和API
## 表达式
<self.tags.[tagname]>用于检查标记数量，例如<self.tags.黑暗>可以检查自身黑暗标记数量。

##API
特殊函数:

* value_read 读取后在内部进行四则运算，例如"value_read":"2+<self.tags.黑暗>"

# 效果和标记的子json格式:
部分是卡牌或标记专用，有标识。
##效果
### 伤害修改
修改传入的伤害值，如果直接攻击应当使用伤害。
* 【必填】value:和这个值进行加法运算，负值为降低伤害，正值为增加伤害。
* value_mode:标记可用，替代value，在mode的规则处理后，伤害和这个值进行加法运算。
* value_readmax 和value_read同时使用，计算后，如果高于则强制设置为次值)
* value_readtype 和value_read同时使用，填入int则向下取整，否则沿用浮点数)
* mode:标记专用，当前只有【onefull】功能，代表将value_mode和标记量进行乘法运算。
* 【必填】type:伤害类型，需要匹配才会修改。

### 标记
#### 效果/标记/[标记名称]
所有标记的修改如果导致标记低于0则视为0。
* 【废弃】add:增加这个值。 (废弃，请使用value替代，未来会移除)
* 【废弃】delete:减少这个值。 (废弃，请使用value替代，未来会移除)
* 【必填】value:和这个值进行加法运算，负值减少标记，正值增加标记。
* 【必填】side:self代表己方，other代表对方，all代表双方。

### 伤害

* value:伤害值 <=0则无判定。
* type:伤害类型 

## tag
卡牌/标记的tag，用于触发别的卡牌/标记，示例
"tag":"havecard;handcarddamage"