# Switch layer/zh

*来源: DDNet Wiki*
*原始标题: Switch layer/zh*

---

{{Stub}}
[thumb|开关层包含的所有实体和区域](File:Switch.svg)

利用开关层中的内容，地图将被允许设置可由机关激活的实体或区域，绝大部分情况下都会作用在[传送区域](Special:MyLanguage/teleporter)， [激光门](Special:MyLanguage/Door)和[光索](Special:MyLanguage/Dragger)上。同时开关层中的内容也允许修改[冻结区域](Special:MyLanguage/Freeze)默认的3秒冻结时间。

##  工作原理 

在开关层中，开关共分为四种<ref>https://ddnet.org/explain/switch/</ref>：

- {{Tile|switch|22}} **计时激活开关**：触发开关后，一段时间之后会触发激活效果；（时间可通过修改Delay值进行设置）
- {{Tile|switch|23}} **计时失效开关**: 触发开关后，一段时间之后会触发失效效果；（时间可通过修改Delay值进行设置）
- {{Tile|switch|24}} **激活开关**: 触发开关后，触发激活效果；
- {{Tile|switch|25}} **失效开关**: 触发开关后，触发失效效果；

开关触发后只会激活或失效与该开关**编号**相同的实体或区域。

某些开关层中的区域改变延迟参数（Delay）后会产生特定作用，例如可改变传送接受类型的[传送枪传送区域](Special:MyLanguage/Telegun)和可改变冻结时间的{{Tile|switch|9}}冻结区域。

##  参考资料 

<references />
[Category:Game-Mechanic{{#translation:}}](Category:Game-Mechanic{{#translation:}})
[Category:Mapping{{#translation:}}](Category:Mapping{{#translation:}})