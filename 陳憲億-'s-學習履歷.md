# 第一步驟 : 下載 nand2tetris 

## 課程重點 : 使用 Nand 創造其他閘(ex:not,or...等)


     .\HardwareSimulator.sh 使用終端機打開此檔案 (window版)

     ./HardwareSimulator.sh (Mac版)

  * chmod 777 HardwareSimulator.sh 將執行權限打開

  * hdl晶片檔，只能輸入指令，然後跑出結果。

  * tst測試檔，用於測試，可跑出整個過程。

```
(在晶片檔做更改，然後用Hardware Simulator用測試檔做測試)

(Hardware Simulator 打開 file 選取 Load Script 執行測試檔)
```

### 第一次實作

  將nand轉換成not

a.NOT GATE		1個NATE GATE可當反向用


  參考觀念 : https://market.cloud.edu.tw/content/vocation/control/tp_nh/logic/ch6/p3.htm


#### github 指令
```
git add -A 只要修改都重新加入

git commit -m "finish Not.hdl" 將更新差異記住，記住後放在自己的硬碟裡面

git push origin master 將檔案上傳到github做更新

histery 將剛執行的動作全數列出
```




