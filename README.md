# HALCON 機器視覺入門圖解

給會寫 C# 的人：一套 HALCON 機器視覺檢測站，從接硬體、寫演算法、專案驗收到 AI 深度學習，每一步怎麼做。每節附 C# 範例（HalconDotNet）和 3 題測驗，共 28 節、84 題。

## 線上閱讀

- [1 硬體串接](https://shun-lung.github.io/halcon-intro/)：相機、擷取卡、校正、光源、觸發、PLC 交握、機械手臂、工控電腦與顯卡
- [2 軟體開發](https://shun-lung.github.io/halcon-intro/software.html)：ROI、Blob、瑕疵檢測、形狀比對、量測、讀碼、HDevEngine、結果輸出
- [3 工程師工作](https://shun-lung.github.io/halcon-intro/engineer.html)：取像評估、驗收（過殺／漏殺）、配方、多相機節拍、現場穩定性、部署
- [4 AI 深度學習](https://shun-lung.github.io/halcon-intro/deep-learning.html)：方法選擇、資料集、訓練、C# 推論、評估與 TensorRT、顯卡

### 解析度工具

- [視覺解析度工具](https://shun-lung.github.io/halcon-intro/vision-tool.html)：上班時直接改數字，算視野、需要像素、挑相機、焦距、挑鏡頭、工作距離、校正比例、驗證合格
- [解析度與校正 SOP](https://shun-lung.github.io/halcon-intro/calibration-sop.html)：7 步填數字自動計算（可反推），附圖解教學
- [解析度計算練習](https://shun-lung.github.io/halcon-intro/resolution-practice.html)：12 種題型隨機出題、作業、錯題本
- [PLC 交握對點表](https://shun-lung.github.io/halcon-intro/plc-points-sheet.html)：和 PLC 工程師對點用，可列印

## 說明

- 範例程式要在裝了 HALCON 的 Windows 電腦上執行，NuGet 套件 `MVTec.HalconDotNet` 的版本要和安裝的 HALCON 一致
- IP、COM 埠、Modbus 位址、檔案路徑都是範例值；光源控制器的指令格式是示意，實際以廠牌手冊為準
- HALCON 是 MVTec 的產品；本教材為個人學習整理，與 MVTec 無關
