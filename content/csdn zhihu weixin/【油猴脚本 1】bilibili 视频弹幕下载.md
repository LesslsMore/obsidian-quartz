[Bilibili-Evolved](https://github.com/the1812/Bilibili-Evolved) 是款很好的工具，里面提供的下载合集插件可以下载弹幕。
但是之前看番剧时，发现不能下载需要大会员番剧的弹幕，
并且不知道为什么，也不知道是不是这个插件的原因，用着用着油猴脚本的插件会损坏，需要重新装 tamper monkey，再装 Bilibili-Evolved，再装 下载合集，很是繁琐。

这里写个简洁单纯的只用来下载弹幕的油猴脚本。
这里是脚本地址 [bilibili 视频弹幕下载](https://greasyfork.org/zh-CN/scripts/524107)
### 主要功能
- 下载视频弹幕，支持需要会员的视频
- 下载番剧对应剧集弹幕，支持需要大会员的番剧
### 原理
在 b 站直接右键，查看网页源码，搜索 cid，拼接 url 如下，然后打开就搞定了，开溜 🤗 不是
```js
`https://comment.bilibili.com/${cid}.xml`
```
简单使用其实也还行，但经常用感觉还是很麻烦，还是写个油猴脚本一键下载
### 视频
从 url 提取 bvid 后台请求网页数据，`__INITIAL_STATE__` 结构中有视频各种信息，通过正则提取，转换成 json 对象，提取 cid 和 title，这样下载链接和文件保存名称都有了
```js
const data = await getText(`https://www.bilibili.com/video/${id}/`)
const str = data.match(/window\.__INITIAL_STATE__=(.*);\(function\(\){/)[1]
const json = JSON.parse(str)

cid: json.videoData.cid,
title: json.videoData.title,
```
### 番剧
也是类似，提取 ep682243、ss43149，注意这里有两种格式，从 playurlSSRData 中获取视频信息，
有点差异的是还提取了每一集的小标题。
看了下 Bilibili-Evolved 应该是没有对番剧做特殊处理，所有不能下载。
作为一个前端小白也改不动他们的代码，只能简单写下了。
```js
const data = await getText(`https://www.bilibili.com/bangumi/play/${ep}/`)
const str = data.match(/const playurlSSRData = (\{.*?\}\n)/s)[1]

cid: json.result.play_view_business_info.episode_info.cid,
long_title: json.result.play_view_business_info.episode_info.long_title,
title: json.result.play_view_business_info.episode_info.title,
```
### 最后
下载弹幕有什么用？
因为是能下载会员视频的弹幕，就可以结合有免费视频的地方进行观看，比如番剧可以结合 [动漫弹幕播放](https://greasyfork.org/zh-CN/scripts/485364) 使用，而一些会员视频可以结合油管和 [danmaku-anywhere](https://github.com/Mr-Quin/danmaku-anywhere) 使用。
## 赞赏

如果觉得有价值，赞赏当然最好了，转发分享也不错

![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/%E8%B5%9E%E8%B5%8F.png)
