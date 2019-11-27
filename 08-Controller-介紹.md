## Controller職責

ASP.NET MVC 的核心在於Controller，負責網站流程相關的工作，當用戶送出請求後，經由APP_Start資料夾中`RouteConfig.cs`對於Route的定義，將路由解析後丟給對應的Controller與Action處理，判斷Action是否需要向Model要資料，處理完後將工作交給對應的View，可以說幾乎所有網站的請求都會經由Controller處理。

## Controller架構

Controller為一個類別，其中包含許多Method，如果Method設為公開則會被認定為Action或Action Method，不設為公開則被當成一般方法。

撰寫Controller的注意事項：

1. 檔案名稱必須用Controller結尾

2. Controller的類別必須設為公開

3. 必須繼承ASP.NET MVC內建的Controller類別，或其他有實作IController介面的類別

4. Action Method必須宣告為`public`

## Controller的執行過程

![](https://drive.google.com/uc?export=view&id=1d6PBFOLgFkViDcKUuiPpj_sYRUa3-4Zg)

## Action選取器

### Action名稱選取器

透過`ActionName(名稱)`來設定，預設會執行Controller中的`Index`Action，但是我們將名稱設為Default，所以在路由的Action參數必須是Default才會執行`Index`Action。

```C#
[ActionName("Default")]
public ActionResult Index()
{
    return View();
}
```

所以當我們網址輸入`https://localhost:44381/GuestBooks/Index`，會顯示找不到資源


![](https://drive.google.com/uc?export=view&id=1kt29uyiXNbd4LHEJLCeOk_Bk2IouULkC)


由於我們套用了名稱選擇器，將Action名稱改為Default，在`return View()`的時候，對應到的是`Default.cshtml`，而不是`Index.cshtml`，所以網址輸入`https://localhost:44381/GuestBooks/Default`也會產生錯誤


![](https://drive.google.com/uc?export=view&id=1wh_gcetkD6ky0jemrpjZ-9S0e_LHzyAj)

### Action方法選擇器

* `NonAction`：在Controller類別中，所有宣告為public的方法都會被視為Action，如果我們想宣告public的方法，卻又不讓方法成為Action，可以使用`NonAction`屬性，也等同於將方法從public改成private

```C#
[NonAction]
public ActionResult ExistContent(int id)
{
    if (Convert.ToBoolean(db.GuestBooks.Find(id))) return Content("true");
    else return Content("false");
}
//等同於：
//private ActionResult ExistContent(int id)
//{
//    if (Convert.ToBoolean(db.GuestBooks.Find(id))) return Content("true");
//    else return Content("false");
//}
```

* `HttpAction`：其中包刮`HttpGet`、`HttpPost`、`HttpDelete`、`HttpPatch`、`HttpPut`、`HttpHead`、`HttpOptions`等屬性，將不同的屬性套用在Action方法上，代表只有Http請求的Method符合屬性時，才會選取到這個Action

```C#
// 只有Http請求為Get時，才會選擇此Action方法
// GET: GuestBooks/Details/5
// Post、Delete、Patch、Put都不會選擇此Action方法
[HttpGet]
public ActionResult Details(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
    GuestBook guestBook = db.GuestBooks.Find(id);
    if (guestBook == null)
    {
        return HttpNotFound();
    }
    return View(guestBook);
}
```

## ActionResult介紹

ActionResult是Action方法回傳的型別，回傳資料時，只會回傳需要的資訊，不包刮執行的結果，ActionResult包含許多衍生型別

