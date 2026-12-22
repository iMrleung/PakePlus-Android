离线中文语音素材说明

网页会从以下相对路径读取 MP3：

audio/voice/next-round.mp3       内容：下一轮盲注即将开始
 audio/voice/small-blind.mp3     内容：小盲
 audio/voice/big-blind.mp3       内容：大盲

数字素材放在 audio/voice/numbers/：
 0.mp3=零  1.mp3=一  2.mp3=二  3.mp3=三  4.mp3=四
 5.mp3=五  6.mp3=六  7.mp3=七  8.mp3=八  9.mp3=九
 shi.mp3=十  bai.mp3=百  qian.mp3=千  wan.mp3=万  yi.mp3=亿

共需要 18 个 MP3 文件。文件名必须保持一致。所有语音素材应提前放在本地，运行时不会访问在线 TTS。

触发规则：当前级别剩余时间第一次进入 30 秒及以内时，播报下一条非休息级别的盲注；
遇到 BREAK 会跳过，寻找后续真正的盲注级别。手动切换级别或重置计时后，会重新允许播报。

建议用中文普通话 TTS 分别生成上述短语/单字，导出 MP3。可使用同一个音色、相同语速和音量。
