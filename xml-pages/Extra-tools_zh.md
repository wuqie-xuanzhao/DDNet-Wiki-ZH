# Extra tools/zh

*来源: DDNet Wiki*
*原始标题: Extra tools/zh*

---

**额外工具**用于执行玩家游玩行为之外的其他任务，例如地图作者对地图进行优化，或是开发者进行测试和故障排除。不管是先添加它们的路径到PATH变量还是直接输入路径，这些工具都必须通过命令行（例如Windows的cmd界面或是Linux的Terminal终端）运行。

##  获取额外工具 

这些工具**不**会在DDNet游戏内或[游戏下载页](https://ddnet.org/downloads/)中出现。制图相关工具可以在下载页面的Graphics Tools子页面找到不同平台的版本。

这些额外工具可以在[DDNet源码](https://github.com/ddnet/ddnet)下的[src/tools](https://github.com/ddnet/ddnet/tree/master/src/tools)路径内找到。

##  额外工具列表 

下面是这些工具的详细说明。

## = config_retrieve =

 示例：config_retrieve *map_file*

检索DDNet地图文件*map_file*内置的参数，然后写入保存到与地图名字相同的一个配置文件。例如对地图文件Kobra 4.map使用会将它的参数写入到Kobra 4.cfg。

- 自DDNet 9.0版本后可用

## = config_store =

 示例：config_store *map_file*

从配置文件将参数写入保存到地图文件*map_file*，如果配置文件和地图文件名字不同或者不在同一路径下将会操作失败。

如果两个文件的参数原本就一致，则不会执行操作并显示`configs coincide, not updating map`。

- 自DDNet 9.0版本后可用

## = crapnet =

 示例：crapnet

用于测试客户端和服务器的本地连接和传送请求（ping）。掉包会显示`dropped packet`，而成功则显示`cfg = *number*`，其中*number*取值为0到2。

## = dilate =

 示例：dilate *image_file1* [... ](*image_file2*)

这个图形工具对地图作者比较友好。它可以为游戏内图片描边和锐化，防止混淆不同地图结构。更多信息请查阅[Edge padding](http://wiki.polycount.com/wiki/Edge_padding)。

注意：这只对RGBA格式的图片生效。例如PNG文件可用而JPEG文件不可用。

## = dummy_map =

  示例：dummy_map

创建一个空的分身小地图来启动服务器。更多信息请参阅[github](https://github.com/ddnet/ddnet/blob/a66379918832e5ad93332bbe0475394b156b5c24/src/engine/shared/network_server.cpp#L371)。

## = fake_server =

 示例：fake_server

为测试创建一个临时的虚拟服务器。

## = map_convert_07 =

 示例：map_convert_07 *src_map_file* *dest_map_file*

对于那些只能兼容Teeworlds的6.x版本的地图文件`*src_map_file*` ，使用这一命令可以将文件转变为兼容7.x版本并保存为`*dest_map_file*` 。这一命令在不同情况下执行失败则会有不同回显：

- 如果提供的参数不正确会显示用法示例；
- 如果在打开源文件`*src_map_file*` 时出错则会显示`failed to open source map` ；
- 如果在打开目标文件`*dest_map_file*` 时出错则会显示`failed to open destination map` ；
- 如果磁盘空间不足或有其他存储问题则会显示`error loading storage` ；
- 如果在打开PNG图片时出错则会显示`failed to open image file` ；
- 如果图片格式错误则会显示`invalid image format` 。

- 自DDNet 12.9版本后可用

## = map_diff =

 示例：map_diff *map_file1* *map_file2*

对比两个地图文件并根据对比结果输出报告：
- 地图相同则不显示任何消息 ；
- 如果两个地图的图层数不一样则显示`different layer numbers` ；
- 如果层数一致但是层的类型不完全一样则显示`different tile layers` ；
- 如果层的数量和类型都一致，则输出具体差异，例如指标和旗帜位置的不同。

当地图之间没有差异时返回0，否则返回1。

## = map_extract =

 示例：map_extract *map_file* [*directory*]

提取地图文件*map_file* 中的目录到路径参数*directory*，如果没有设置参数*directory* 则会提取到当前路径。

## = map_optimize =

 示例：map_optimize *source_map_filepath* [*dest_map_filepath*]

优化地图文件`*source_map_filepath*` （参见[工作原理（how it works）](https://github.com/ddnet/ddnet/pull/3201)），然后将输出保存到`*dest_map_filepath*` 。如果没有设置参数`*dest_map_filepath*` 则将默认输出保存到路径文件`out/*source_map_filename*.map` 。

注意优化后地图中嵌入的图片文件名会从`*originalname*` 改为`*originalname*_cut_*newSHA256*` （此处`*newSHA256*` 是嵌入地图的图片优化时采用的sha256算法）。这一重命名旨在提醒使用者：地图文件中使用的mapres **会**在优化时被更改。

如果打开源文件或者目标文件出错将返回-1。

- 自DDNet 15.5.4版本后可用

## = map_replace_image =

 示例：map_replace_image *map_file1* *map_file2* *imagename* *image_file*

使用图片路径*image_file* 下的文件替换当前存在于地图文件*map_file1* 中的图片*imagename* ，然后另存为地图文件*map_file2.map* 。

注意：
- 两个地图文件都必须在使用者的默认DDNet文件夹目录下；
- 新的图片路径可以是绝对路径也可以是当前目录下的相对路径。

## = map_resave =

 示例：map_resave *map_file* *image_file*

用指定的图片文件*image_file* 更新地图文件*map_file.map* 。

当出现下列情况将会返回错误代码 255：
- 提供了两个以上的参数；
- *map_file.map* 不是有效的地图文件；
- *image_file* 不是有效的图片文件（例如文本文件）。
其他情况则返回0。

## = packetgen =

 示例：packetgen

生成并发送网络包到端口127.0.0.1:8303（默认的本地服务器端口），用以测试和本地服务器的联络。

## = unicode_confusables =

 示例：unicode_confusables *string1* *string2*

对比两串字符串*string1* 和*string2* 并报告它们是否容易混淆。例如：如果字母本身相同而差异在于变音符号或者各种角标，例如*aa* 和*aá* 中的*a* 有可能与*á* 混淆。

如果容易混淆则会返回`not_confusable=0` ，否则返回`not_confusable=1` 。

- 自DDNet 10.3.5版本后可用

DDNet 12.9版本后更新内容：获得了Unicode 12.0支持，并且工具名称*confusables* 改为*unicode_confusables* 。

## = uuid =

 示例：uuid *name*

显示指定的*name* 的uuid。

唯一编号识别系统（uuid）旨在独立作者之间无冲突地创作内容，例如说两个作者制作了同名的文件，则系统会通过赋予文件相互不同的编号（id）将它们区分开，这样在提及文件时不会将它们混淆，明显比旧系统中混乱的事物命名要方便合理。此系统可以在引擎、游戏信息、快照和大事件上运作。

如果没有设置参数*name* 则会返回错误代码255。

- 自DDNet 10.6.1版本后可用