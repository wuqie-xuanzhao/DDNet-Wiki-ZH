# Pseudofly/zh

*来源: DDNet Wiki*
*原始标题: Pseudofly/zh*

---

**伪高速飞行**（英语：Pseudofly，简称伪速飞）是一项[锤击飞行](Special:MyLanguage/hammerfly)中的进阶技巧。伪高速飞行与[高速飞行](Special:MyLanguage/Speedfly)的相同点在于两名玩家在飞行过程中不会发生碰撞；而不同点在于，伪高速飞行可以在空中更加灵活及精确地[移动](Special:MyLanguage/movement)。

熟练掌握伪高速飞行后，玩家可以用这项技巧来与其他玩家或与自己的[分身](Special:MyLanguage/dummy)随意地向着几乎任何方向飞行。

通常来说，玩家与自己的[分身](Special:MyLanguage/dummy)进行配合会更容易完成伪高速飞行，当然也可以双人配合完成伪高速飞行，但是需要两名玩家要有极大的默契程度。
 

不過，調試控制對於新手而言並不簡單，而且以分身入門需要同時操作錘鈎，故新手往往要卡一段時間才能學會。最好能跟已經會偽速飛的玩家學習，從做錘手開始先掌握大致節奏，繼而學習駕駛或者分身掌控。

##  使用案例 

[class="mw-translate-fuzzy">使用伪高速飞行通过一个三格高的通道。|gif](thumb|right|300x300px|
伪高速飞行常用来通过一些其他飞行方式很难通过，甚至是不可能通过的水平狭窄通道。

同时，伪高速飞行也是速通的常用技巧之一，亦能將大量的速度保留作速飛之用。

使用分身同步或者錘手向同一方向移動，能加很多速，可以提升過關的安全性甚或跳關。

## 伪高速飞行起手式

当打算与其他玩家伪高速飞行时，應當制定好示意方式。作为驾驶员的一方，玩家可以通过锤击对方，或切换至手枪并以较快的频率开火以表提示。
 

和[分身](Special:MyLanguage/dummy)伪高速飞行时不需要溝通，但你需要控制分身的锤击频率。因此，自动锤击飞行功能在伪高速飞行中已经不适用了。你可以在控制台（F1）里输入下列指令来为分身锤击绑定一个按键：

 bind x "+toggle cl_dummy_hammer 1 0"

注意下方所述的錘擊重置需要[深度冻结速飞](Special:MyLanguage/Binds#Deep_Fly)指令

[class="mw-translate-fuzzy">从地面开始与分身进行伪高速飞行|gif](thumb|right|300x310px|
最开始学习伪高速飞行时，最好以地面为起点而不是半空中：
- 两名玩家紧挨着站在一起；
- 让錘手以较快的频率锤击；
- 分身锤击玩家的同时，玩家钩住分身；
- 之后玩家向着錘手的方向移动，并开始伪高速飞行
向着錘手起飛僅是為了簡易上手，熟練者應可以向任何方向起飛。這個起手式優勢在於容易橫向提速以及避免撞到天花，所以通常為分身玩家所用，或者受高度限制而用。

另一種方式則是，同時跳、鈎、錘（可以時機來調整角度），然後錘手在下一拍才開始錘擊。這個起手式能夠提供更高的起始速度以及清晰的開始訊號，故比較常用於雙人飛行。
分身玩家可以用下列指令來減少操作需求：
 bind x "+hammer; bind mouse1 \"bind +toggle cl_dummy_hammer 1 0\""
[class="mw-translate-fuzzy">从半空中以錘擊重置來开始与分身进行伪高速飞行|gif](thumb|right|300x310px|
錘擊重置是最可靠的起手式，即是两名玩家同时向对方挥锤，而駕駛者可以延長第一鈎以提高初速。這可以快速從錘擊飛行（先待碰撞再錘）、混合飛行（Hitfly）甚或從混亂之中強行轉為偽速飛。

##  钩索时机 

伪高速飞行与其他[锤击飞行](Special:MyLanguage/Hammerfly)技巧相比，最明显且重要的区别在于[钩索](Special:MyLanguage/hook)的释放时机。

与常规的“两锤一钩”不同，在伪高速飞行中，驾驶员必须在**每一次[锤击](Special:MyLanguage/hammer)**时重新释放一次钩索，也就是“一锤一钩”。

同时，驾驶员也要格外注意钩索释放的时长。驾驶员要将钩索释放时长把握在驾驶员与动力源之间的距离刚好在锤击判定范围之内，而两者又不发生碰撞的距离。
- 如果钩索释放时长过短，那么可能导致两名玩家之间距离过大，动力源的下一次挥锤无法击中驾驶员；
- 如果钩索释放时长过长，那么两名玩家可能会发生碰撞，导致伪高速飞行中断，被迫切换为常规的锤击飞行。

因此，驾驶员需要集中注意力在两名玩家的距离上，以便随时判断下次锤击后需要释放钩索时长的长短。

当玩家已经适应并熟练掌握了钩索释放时机，那么接下来就可以尝试向各个方向进行伪高速飞行，甚至是悬停在半空中。

## = 下降 =

若想在伪高速飞行中下降高度，驾驶员每次释放钩索的时长还必须要再短一点。除去偶然情况，下降飞行高度的操作与自然掉落基本类似，但驾驶员的释放钩索循环与动力源的锤击循环都不能中断。

当需要再次上升飞行高度时，只需要恢复之前释放钩索的节奏即可。

## = 转变为高速飞行 =

[class="mw-translate-fuzzy">伪高速飞行，并在中途转变为高速飞行|gif](thumb|right|300x310px|
为了从伪高速飞行状态过渡到[高速飞行](Special:MyLanguage/speedfly)状态，在准备过度的过程中，驾驶员必须十分专注每次释放钩索的时机。

当驾驶员感觉已经到了转变为高速飞行的时机时，驾驶员必须将之后释放钩索的时长稍加延长，以增加上升速度。当已经上升到足够的速度时，驾驶员必须像常规的高速飞行一样，将钩索释放循环转变为**每两次锤击**时重新释放一次钩索。

An alternative method to transition to speedfly is to perform a **hammer reset**: both tees hammer each other at the same time, and the driver to quickly move left or right, and then level out again. This is much faster method, although the same principles as above still apply.

##  Hammer timing 

Although pseudofly is mainly controlled by the driver, a good hammerer can complement the driver. If the driver is very competent, control is still feasible while the hammerer is spamming hammer, but it is not very pleasant experience for the driver.

Basically, hammerer should time the hammer before two tees collide and preferably be consistent with hammer timing. Similarly to hook timing, hammer should be more frequent when flying fast, or an acceleration is desired, and vice versa. There are a few ways in judging the hammer timing:

## = By distance =

Hammer's sprite can be a good reference of distance. The tip of the hammer is roughly at the maximum range and hammer at half is idealistic, providing room for adjustment. The hammerer can adjust the distance accordingly. For example, the hammerer can hammer when two tees come very close when they are descending, so a minimal upward momentum is gained.

## = By rhythm =

If the hammerer is familiar with pseudofly, the tee can hammer at a certain frequency, and hammer faster or slower according to movement changes. This is less adaptive to sudden changes and requires higher driving skills, but less tiring than timing every hammer by distance.

## = Path prediction =

The hammerer should judge where and how the driver wants to go, and hammer accordingly. This requires a high level of coordination and a high map reading skill. It usually works well when there is a clear path of flying, but not for random flights over a plane.

A competent hammer should also be able to adjust their hammer timing especially for tight configurations. When going sideways, the hammerer can press movement key to increase speed and height.

##  Variations 

## = Pseudo-threefly =

It is basically threefly but with pseudo, where the hammerer also drags a tee. It can be done by a human centipede or turn on dummy copy. Note that the dummy will cancel hooking when hammer.
 

It is a very advanced skill, requiring hundreds of hours to truly master. Often there are much better option with lower risk. Extremely skilled player can save other tees from very dangerous position or even skip a big chunk of a map. **BUT, DO NOT THREEFLY IF YOU ARE NOT COMPETENT ENOUGH.** It often causes the demise of three tees.

## = Pseudo-deepfly aka Reddyfly =

Deepfly, but the two tees do not touch each other and the deeped/frozen tee/hammer is positioned at inferior front, and of course, a very short hook time every hammer. It requires both tees hammering at the same time, so it is usually performed with dummies or the other tee in freeze. It is a very niche skill, used to pass through freeze with one tile of air.