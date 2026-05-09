# Laravel 13 將應用程式的請求生命週期轉化為互動式圖表視覺化呈現

引入 laramint 的 laravel-brain 套件來擴增將應用程式的請求生命週期轉化為互動式圖表視覺化呈現，從路由到控制器、服務、模型，甚至是工作、事件、Artisan 指令列和 Filament 面板，它能完整追蹤所有關聯路徑，讓您一眼看透應用程式全貌，不再需要埋頭苦讀程式碼。

## 使用方式
- 把整個專案複製一份到你的電腦裡，這裡指的「內容」不是只有檔案，而是指所有整個專案的歷史紀錄、分支、標籤等內容都會複製一份下來。
```sh
$ git clone
```
- 將 __.env.example__ 檔案重新命名成 __.env__，如果應用程式金鑰沒有被設定的話，你的使用者 sessions 和其他加密的資料都是不安全的！
- 當你的專案中已經有 composer.lock，可以直接執行指令以讓 Composer 安裝 composer.lock 中指定的套件及版本。
```sh
$ composer install
```
- 產生 Laravel 要使用的一組 32 字元長度的隨機字串 APP_KEY 並存在 .env 內。
```sh
$ php artisan key:generate
```
- 執行 __Artisan__ 指令的 __migrate__ 來執行所有未完成的遷移。
```sh
$ php artisan migrate
```
- 執行 __Artisan__ 指令的 __brain:scan__ 來執行分析完整程式碼基底分析，並將圖表數據寫入 `storage/app/laravel-brain/`。
```sh
$ php artisan brain:scan
```
- 在瀏覽器中輸入已定義的路由 URL 來訪問，例如：http://127.0.0.1:8000。
- 你可以經由 `/_laravel-brain` 來進行互動式圖表數據瀏覽。

----

## 畫面截圖
![](https://i.imgur.com/49VLnIJ.png)
> 掃描專案內容

![](https://i.imgur.com/n87ney0.png)
> 瀏覽互動式圖表數據
