# Weather Life 網頁版

## 功能
- 手動選擇多個台灣縣市，城市清單保存在瀏覽器
- 目前天氣、體感溫度、濕度、風速、降雨機率、紫外線
- 未來 7 天預報
- 依天氣提供穿搭、雨具、防曬與補水提醒
- 可加入手機主畫面（部署到 HTTPS 網址後）

## 天氣資料
使用 Open-Meteo Forecast API。此版本不需要 API Key。

## 部署
將此資料夾內的檔案放到 GitHub repository 根目錄，然後到 Settings > Pages，
在 Build and deployment 選 Deploy from a branch，Branch 選 main、資料夾選 /(root)，按 Save。
部署完成後 GitHub Pages 會提供網址。

## 注意
網頁版不保證在瀏覽器關閉或系統限制背景活動時準時推播；目前版本沒有原生 Android 的可靠定時通知。
