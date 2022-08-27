# 使用FFmpeg轉檔優化 : 參數能自己調(Use FFmpeg encode) 
```
$ cd ipx-486  
$ ffmpeg -i ipx-486.mp4 -c:v libx264 -b:v 3M -threads 5 -preset superfast f_ipx-486.mp4
```  
  
![image](https://github.com/hcjohn463/JableDownload/blob/main/img/ff.PNG)

### 轉檔完成(Finish encode)
![image](https://github.com/hcjohn463/JableDownload/blob/main/img/different.PNG)

[FFmpeg]:<https://www.ffmpeg.org/>

***
