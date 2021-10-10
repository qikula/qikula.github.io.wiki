## sj使用处
两个qq，google邮箱

## qq机器人酷Q 教学
https://blog.csdn.net/valada/article/details/79909242 \
https://blog.csdn.net/qq_33591903/article/details/94742200 \
https://www.zhihu.com/question/55241147 \
https://cqp.cc/forum.php

## .htaccess 教学 
https://cloud.ten防屏蔽cent.com/developer/article/1348412
## 图片处理
https://www.cnblogs.com/toumingbai/p/8298289.html  //带哥尝试ffmpeg压缩图片 \
https://tinypng.com/    //压缩图片网站 \
https://www.gaitubao.com/  //国内的 --不知道能挺多久 


##  CDN格式：
https://cdn.jsdelivr.net/gh/prince3661/age23@9/style.css
##  带圈的数字：
①②③④⑤⑥⑦⑧⑨
##  ShadowsocksR账号 配置信息：

 I  P       : 108.61.158.178\
 端口       : 6666\
 密码       : wa****01\
 加密       : rc4-md5\
 协议       : auth_sha1_v4_compatible\
 混淆       : plain


## 刷新DNS缓存
ipconfig/flushdns

## 文件批量更名
dir /b>rename.xls\
="ren "&A1&" "&B1\
=RIGHT(A2,LEN(A2)-FIND("A",A2))
## potplayer设置 4K播放
https://www.cnblogs.com/sky-heaven/p/8904317.html
## 下载油管视频
https://www.gihosoft.com/free-youtube-downloader.html   下载油管

## 找壁纸
http://alpha.wallhaven.cc/ \
http://wallpaperscraft.com/catalog/anime/2560x1080/page11

## 找图片 (需全局翻墙)
https://www.pinterest.com/

## 几个注册码
slmgr /ipk NPPR9-FWDCX-D2C8J-H872K-2YT43
slmgr /skms kms.xspace.in
slmgr /ato

slmgr /ipk TX9XD-98N7V-6WMQ6-BX7FG-H8Q99
slmgr /skms kms.xspace.in
slmgr /ato
<br/>
<br/>
QJNXR-YD97Q-K7WH4-RYWQ8-6MT6Y     本机

## FFmpeg常用命令 

ffmpeg -i a.mkv -c:v copy -c:a copy b.mp4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//简单格式转换

ffmpeg -i input.avi -s 640x480 output.avi&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//更改视频分辨率，也可以输入原分辨率压视频

ffmpeg -i input.mp4 -c:v libx265 -c:a copy output.mp4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//x264转x265高压\
ffmpeg -i a.mkv -c:v libx265 -c:a copy b.mkv

ffmpeg -y -i a.mkv -vf "ass=zimu.ass" b.mp4

-vf subtitles=glw.srt&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;加载字幕参数

ffmpeg -i output.mkv -an -vn -scodec copy sub3.ass 提取字幕文件
  
ffmpeg -i src01.avi %3d.jpg&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//视频转帧

ffmpeg -i a.mp4 -s 320X180 pic1\\%03d.jpg

ffmpeg -i a.mp4 -s 448*252 -r 15 output.gif&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;视频转gif

ffmpeg -ss 00:02:01 -t 89 -i a.mkv  -c:v libx264 -c:a aac -strict experimental -b:a 98k a.mkv&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;两个剪辑代码

ffmpeg -ss 10 -t 15 -accurate_seek -i test.mp4 -codec copy cut.mp4

拼接需要建立 list.txt : 格式如下\
file ./split.mp4\
file ./split1.mp4\
命令：\
ffmpeg -f concat -i list.txt -c copy concat.mkv

ffmpeg -i "a.m3u8" -c copy -f mpegts "b.ts"&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;下载m3u8

ffmpeg -y -i "b.ts" -c:v libx264 -c:a copy -bsf:a aac_adtstoasc "c.mp4" &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TS格式转mp4

ffmpeg -i birthday.mp4 -f mp3 -acodec libmp3lame -y wav2mp3.mp3  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;提取音轨

  

## 谷歌视频策略
https://www.javascriptcn.com/read-32094.html   谷歌浏览器视频策略\
youku、斗鱼这种属于信任网站









