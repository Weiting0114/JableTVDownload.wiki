# 使用FFmpeg轉檔優化 : 參數能自己調(Use FFmpeg encode) 
```
$ cd path/to/DownloadVideos  
$ ffmpeg -i ipx-486.mp4(original video name) -c:v libx264 -b:v 3M -threads 5 -preset superfast f_ipx-486.mp4(fixed video name)
```  
### 轉檔完成(Finish encode)
  ![image](https://github.com/hcjohn463/JableDownload/blob/main/img/different.PNG)

[FFmpeg]:<https://www.ffmpeg.org/>
***

# Consoles mode
* 查看相關指令 `$ python main.py -h`

  ![](https://i.imgur.com/qgyS5sf.png)

* 直接下載隨機熱門影片 `$ python main.py --random True`

  ![](https://i.imgur.com/dSsdB7Y.png)

* 直接在 cmd line 指定 url `$ python main.py --url https://jable.tv/videos/ssis-158/`。
