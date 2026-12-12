# GPT-6.3Astra 实测

## 01　无限之门 · Beyond Infinity

**45 秒 · 4K · 第一人称一镜到底**　｜　闯子勇闯AGI

**[在 X 上看完整视频 · @zaizhi1112](https://x.com/zaizhi1112/status/2131717139270906227)**

[下载 1080p 水印版（127 MB）](https://github.com/zaizhi-1112/GPT-6.3Astra-Test/releases/download/v1.0/Beyond-Infinity-Watermarked-1080p.mp4)　·　[下载 4K 水印版（548 MB）](https://github.com/zaizhi-1112/GPT-6.3Astra-Test/releases/download/v1.0/Beyond-Infinity-Watermarked-4K.mp4)　·　[复制完整提示词](prompts/beyond-infinity.txt)

<a href="https://github.com/zaizhi-1112/GPT-6.3Astra-Test/releases/tag/v1.0"><img src="images/opening-door.gif" width="100%" alt="《无限之门》开场 10 秒，推开房门，云海之上的倒悬城市开始折叠。点击查看完整版"></a>

### 一版出 · 首次交付记录

我先[和 GPT 聊了 3 轮](prompts/origin.md)，定下推门穿越的构思、无限子世界的结尾和声音设计。然后把[最终提示词](prompts/beyond-infinity.txt)一次发给 Codex，选的是 **GPT-6.3 Astra 持续模式**。中途没再补提示词，第一次交付就拿到了 45 秒 4K 成片、1080p 版、配乐和源码。界面显示这次任务用时 **7 小时 42 分 52 秒**。

我用的是 **100 美元的 Pro 会员**。这次制作《无限之门》用掉了 **周额度的 5.29%**。[查看用量截图](images/weekly-usage.png)

这里的「一版出」指我只提交了一次制作要求。任务里，Codex 和三个子 Agent 自行试渲、审看、试听、修改，再重新渲染。后来我另提了一次加水印的要求，画面内容沿用首版。

[查看首次交付原图](images/first-delivery.png)

<details>
<summary>展开查看 Codex 制作留存</summary>

![《无限之门》4K 短片制作任务占周额度的 5.29%](images/weekly-usage.png)

![Codex 首次交付《无限之门》的用时、片尾画面、交付文件与制作记录](images/first-delivery.png)

</details>

### 这扇门是怎么来的

我在微信群里看到群友分享了一段提示词。镜头先靠近电脑屏幕，穿进一个正在绘制的方块游戏，最后一直飞到星空里。从电脑前的房间到漫天星辰，镜头始终连在一起。

于是我做了个二创。把电脑屏幕换成家里的一扇门，再试着让每个世界都藏着下一扇门。推开房门，城市倒悬在头顶。往前走，脚下的玻璃变成海面。直到最后镜头拉远，才看清刚才走过的那些地方，在整个宇宙里只占了多小的一块。

[微信群聊截图](images/wechat.png)　·　[群友分享的提示词](prompts/shared.txt)　·　[我的二创过程和对话截图](prompts/origin.md)

### 这次实测了什么

我想试试，只让 Codex 写代码，不调用生图、生视频或音乐生成模型，能不能把画面、配乐和音效一起做出来。

这版用了代码搭建三维场景，用 Metal 渲染了 1,080 帧。钟表、脚步、鲸鸣和片尾的交响乐声也都用代码合成。试片经过多轮审看、试听和重渲，重点改过镜头穿过水面的瞬间，以及从悬浮大陆拉升时的遮挡。近看推门的手和部分悬浮建筑，还能看出电脑动画的痕迹。

建议戴耳机听，尤其留意玻璃变成海面之前，水声从什么时候开始出现。4K 版还保留了单独的 5.1 环绕音轨。

两份成片都在 [Releases](https://github.com/zaizhi-1112/GPT-6.3Astra-Test/releases/tag/v1.0) 里，全程带「闯子勇闯AGI」水印。

> 由于要睡觉了，开了持续模式跑的，在跑的过程中，可以不断干预，有干预之后越来越好，里面有些细节还是差了些呢。
