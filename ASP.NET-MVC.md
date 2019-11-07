# 介紹

ASP.NET MVC是微軟以ASP.NET為基礎，提出的一個Web開發框架，其餘的有WebForm、WebPages等不同的Web開發框架。ASP.NET MVC以物件導向為基礎，搭配MVC架構的概念進行Web的開發。

# MVC專案文件架構

### App_Data
包含應用程式的數據文件，包刮`LocalDB`、`*.mdf文件`、`xml文件`和其他與數據相關的文件
### App_Start
包含應用程式啟動時執行的文件，通常是配置文件，包刮`BundleConfig.cs`、`FilterConfig.cs`和`RouteConfig.cs`
### Content
包含靜態文件，例如css文件、圖片、icon，默認文件有`bootstrap.css`、`bootstrap.min.css`和`Site.css`等文件
### Controllers
MVC架構中的C，所有的Controller都必須放在這個資料夾中，檔案名稱為`XxxController.cs`必須以"Controller"為結為
### fonts
包含應用程式中所有自定義的文字字體文件
### Models
MVC架構中的M，定義所有應用程式的Class，用來保存及操作所有的應用程式資料
### Scripts
包含應用程式中使用的Javascript文件、默認文件有`bootstrap.js`和`jquery-3.3.1.js`等
### Views
MVC架構中的V，通常檔案副檔名為`*.cshtml`，在建立Controller的時候，會自動在Views資料夾中建立相對應的資料夾，當中的cshtml檔案對應到Controller中的`ActionResult`

# 學習ASP.NET MVC 之前必須的準備工作

* 建立C#物件導向程式設計概念

* 建立ORM(Object-Relational Mapping)的概念，ex: LinQ、Entity Framework、ADO.NET

* 資料庫相關概念(SQL等關聯式資料庫)


***
### 參考資料

維基百科：https://zh.wikipedia.org/wiki/ASP.NET_MVC_Framework

ASP.NET MVC Tutorial: https://www.tutorialsteacher.com/mvc/asp.net-mvc-tutorials

書籍：ASP.NET MVC 4 開發實戰