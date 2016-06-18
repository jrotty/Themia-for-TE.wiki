Welcome to the Themia-for-TE wiki!
**功能介绍**
编辑器内打出“[你 好|ni hao]”←即可实现拼音注释功能如→{你 好|ni hao}
【请将引号中的中括号换成大括号，即“[]”换成“{}”】

**文章自定义字段**
字段名（n），字段值(v)，效果说明（e），为了方便打字下文用括号中的字母表示文字。

**模板版本3.6.4以上支持(含)**
n:m
v:不填即可。
e:使用该字段后，文章会支持more语法截取缩略内容(带文章格式)，但会关闭右侧的缩略图。

**模板版本3.6.4以上支持(含)**
n:li
v:不填即可
e:友情链接页面li标签多列效果。

**模板版本2.4以上支持(含)**
n:d
v:博客首页显示的文章缩略内容。
e:文章默认首页显示文章的前140个字符，启用该字段，可自行设置文章现实的缩略内容。

n:st
v:不填即可
e:使文章缩略图位置由默认的文章右侧，调至文章上方，并且不会裁剪图片。

**模板版本2.2以上支持(含)**
n:l(这是小写的L，不是数字1)
v:http://qqdie.com（类似的超链接地址）
e:使特定文章成为链接型日志，只有缩略部分的文章，没有正文，点击日志会跳转到指定链接。

**模板版本2.1以上支持(含)**
n:x
v:不填即可
e:输入该字段的文章，在首页不会显示文章缩略图。

**模板版本2.0以上支持(含)**
n:fm
v:http://qqdie.com/1.png(图片的完整地址即可)
e:实现文章页面的封面效果，演示：[点击打开演示文章][7]

n:ys
v:1(可以填写数字1,2,3,4)
e:对文章单独定义风格，[风格2演示][8][风格3演示][9]

>  1.在大屏幕显示宽的SideBar，在中屏幕显示窄的SideBar，在小屏幕显示抽屉SideBar（宽）
>  2.在大屏幕和中屏幕显示窄的SideBar，在小屏幕显示抽屉SideBar（窄）
>  3.在所有屏幕显示抽屉SideBar（宽）
>  4.在所有屏幕显示抽屉SideBar（窄）

**图片效果【模板版本3.6.5以上支持(含)】**
默认图片是不具有灯箱效果的，如果想要加入灯箱。
在编辑器图片后面加入减号“+”,可启用灯箱效果。
如默认编辑器：`![36369251.jpg][1]+`

**相册功能与效果【模板版本3.6.5以上支持(含)】**
说明：uc手机浏览器兼容差评，相册效果演示文章：[点击打开演示][10]

**如:**
```
[t:Gallery : 10 images]
![866615.jpg][1]上
![21325306.jpg][2]左
![34680032.jpg][3]右
![36369251.jpg][4].
![38220063.jpg][5].
![51520054.jpg][6].
![53724607.jpg][7].
![55325547.jpg][8].
![71242180.jpg][9].
![96528600.jpg][10]-
```
效果如[点击此处进入演示][22]
详细解释，[t:这里是标题]，上下右则是前三张图片的位置，后面的图片，需要在图片后面加入"."，如上边的4-9图片，最后一张图片需要在图片后面加"-"号代表结束。

**模板后台**
说明：模板后台可以设置，网站的整体风格，有4中方案可选，同时文章的缩略图功能可以在后台关闭显示（<=2.1版支持），后台还可以设置一些基本信息，头像，背景图，建站时间，底部版权声明，等个性化设置。

**模板问题汇总**
1，安装了模板，发现有些图标没有显示，缩略图位置错位？
答：大概是你刚玩typecho，所以不太了解。解决方法：进入后台设置，有个设置网址，用那个网址进行访问应该就没问题，如果想用其他网址进行访问可以选择301到设置的地址。


  [7]: http://qqdie.com/archives/summary-of-the-list-of-the-animation-you-have-seen/
  [8]: http://qqdie.com/archives/ever-try-writing-a-network-novel-written-chapter-eunuch/
  [9]: http://qqdie.com/archives/typecho-responsive-theme-themia/
  [10]: http://qqdie.com/archives/after-five-years-of-kantoku-%E3%81%AE-school-series-of-the-latest-album-colorful/
  [19]: http://qqdie.com/archives/summary-of-the-list-of-the-animation-you-have-seen/
  [20]: http://qqdie.com/archives/ever-try-writing-a-network-novel-written-chapter-eunuch/
  [21]: http://qqdie.com/archives/typecho-responsive-theme-themia/
  [22]: https://qqdie.com/archives/after-five-years-of-kantoku-%E3%81%AE-school-series-of-the-latest-album-colorful/