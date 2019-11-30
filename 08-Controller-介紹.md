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

![](https://drive.google.com/uc?export=view&id=1-rwTFBhTVq2mvSJY0ZDZNUIgEUu9mk_M)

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

ActionResult是Action方法回傳的型別，回傳資料時，只會回傳需要的資訊，不包刮執行的結果，ActionResult包含許多衍生型別，以下逐一做介紹。

1. `ContentResult`： 可以用來回傳文字內容，可以定義文字內容、內容類型與編碼

```C#
//回傳純文字內容
public ContentResult Hello()
{
    return Content("Hello World!");
}
//另外的寫法1：
public ActionResult Hello()
{
    return Content("Hello World!");
}
//另外的寫法2：
public string Hello()
{
    return "Hello World!";
}
//回傳Html
//Content(Content, Content-Type, Encoding)
public ContentResult H1Content()
{
    return Content("<h1>Hello</h1>", "text/html", System.Text.Encoding.UTF8);
}
```

2. `EmptyResult`：當Action方法沒有要回傳的資訊時，可以使用EmptyResult作為方法的型別

```C#
public EmptyResult Count()
{
    return null;
}
//另外的寫法1：
public ActionResult Count()
{
    return new EmptyResult();
}
//另外的寫法2：
public void Count()
{
    return;
}
```

3. `RedirectResult`：作用是重新導向連結，等同於`Response.Redirect`，可以進行同專案下的頁面跳轉，也可以跳轉到不同專案或外部網站，使用`Redirect`方法是採用Http 302暫時轉向，如果要採用Http 301永久轉向可以使用``

```C#
// Http 302暫時轉向
public RedirectResult GoToHello()
{
    return Redirect("/GuestBooks/Hello");
}
// Http 301永久轉向
public RedirectResult GoToPermanent()
{
    return RedirectPermanent("/GuestBooks/Hello");
}
// 轉向外部網站
public RedirectResult GoToHello()
{
    return Redirect("https://www.youtube.com/");
}
```

4. `RedirectToRouteResult`：作用也是重新導向連結，不過僅限於同專案下的轉向，有Http 302暫時轉向的`RedirectToAction`與`RedirectToRoute`方法，以及Http 302永久轉向的`RedirectToActionPermanent`與`RedirectToRoutePermanent`方法

```C#
// RedirectToAction
public RedirectToRouteResult GoToHello ()
{
    return RedirectToAction("Hello", "GuestBooks");
}
// RedirectToActionPermanent
public RedirectToRouteResult GoToPermanent()
{
    return RedirectToActionPermanent("Hello", "GuestBooks");
}
// RedirectToRoute
public RedirectToRouteResult Route()
{
    return RedirectToRoute(new { controller = "GuestBooks", action = "Hello" });
}
// RedirectToRoutePermanent
public RedirectToRouteResult RoutePermanent()
{
    return RedirectToRoutePermanent(new { controller = "GuestBooks", action = "Hello" });
}
```

5. `ViewResult`：回傳指定的View頁面

```C#
// 套用Show.schtml
public ViewResult Show()
{
    return View();
}
// 設定套用得主板頁面名稱
// View(檢視頁面, 主板頁面)
public ViewResult Show()
{
    return View("Show", "_Layout2");
}
```

6. `PartViewResult`：回傳指定的View頁面，但不會套用主板頁面，可以透過AJAX將當前頁面的某些區塊做更換

```C#
public PartialViewResult ShowPartial()
{
    return PartialView();
}
```

7. `HttpUnauthorizeResult`：回傳一個拒絕存取的錯誤，等於發送一個Http 401的錯誤狀態

```C#
public HttpUnauthorizedResult Error()
{
    return new HttpUnauthorizedResult();
}
```

![](https://drive.google.com/uc?export=view&id=1D_5h7YdAlU3oeszyVzS4MilYxF-UKRwm)

8. `HttpNotFoundResult`：回傳一個Http 404的錯誤狀態

```C#
public HttpNotFoundResult NotFound()
{
    return HttpNotFound("Page Not Exist!");
}
```

![](https://drive.google.com/uc?export=view&id=1xWa5JOZ9f6WIcjWeQsC_ZVrrtG7u3Ic-)

若要使用其他的Http狀態碼，可以使用`HttpStatusCodeResult`
```C#
public HttpStatusCodeResult StatusCode()
{
    return new HttpStatusCodeResult(201, "測試成功!");
}
```

9. `JavaScriptResult`： 跟ContentResult一樣回傳文字內容，只是回傳的是JavaScript程式碼，Conttent-Type為`application/x-javascript`

```C#
public JavaScriptResult AlertBox()
{
    string js = @"document.getElementById('test').innerText = '測試成功!'";
    return JavaScript(js);
}
```

10. `JsonResult`： 回傳一個JSON物件

```C#
public JsonResult Json()
{
    var result = new
    {
        id = 1,
        name = "jack"
    };
    return Json(result, JsonRequestBehavior.AllowGet);
}
```

11. `FilePathResult`：繼承自FileResult，會根據檔案路徑回傳一個檔案內容

```C#
public FilePathResult FilePath()
{
    var path = Server.MapPath("~/Images/ASP9.png");
    return File(path, "image/png");
}
```

12. `FileContentResult`：繼承自FileResult，會用二進位資料的方式傳回一個檔案內容，可以透過File方法進行檔案的下載

```C#
public FileContentResult FileContent()
{
    byte[] data = System.Text.Encoding.UTF8.GetBytes("範例");
    // File方法的第三個參數，產生可以下載的檔案
    return File(data, "text/plain", "example.txt");
}
```

13. `FileStreamResult`：繼承自FileResult，會用stream的方式傳回一個檔案內容

```C#
public FileStreamResult FileStream()
{
    var path = Server.MapPath("~/Images/ASP9.png");
    var filestream = new System.IO.FileStream(path, System.IO.FileMode.Open);
    return File(filestream, "image/png", "範例.png");
}
```

上面的所有Result型別，都是ActionReault的衍生型別，所以在宣告Action方法的時候，宣告為ActionResult型別，可以利用各種不同的Result進行處理，不會侷限在同一個Result型別下

## ViewData、ViewBag、TempData

* `ViewData`：為字典型別，資料只存在一次Http請求中，也就是只能對一個Action起作用，導向頁面後`ViewData`中的資料就會清空。此外，`ViewData`有Model屬性，可以將Controller取得的Model資料傳給View，在View先用`@model`宣告頁面用的資料模型型別，在用`@Model`取得需要的屬性

Controller：
```C#
// 普通用法：
ViewData["Message"] = "ViewData test!";
// ViewData.Model：
var data = db.GetMessages();
ViewData.Model = data;
return View();
```
View：
```HTML
// 普通用法：
<h1>@ViewData["Message"]</h1>
// ViewData.Model：
@model MessageBoard.Models.Message
<h3>@Model.Title</h3>
```

* `ViewBag`：與`ViewData`類似，型別為動態型別，使用時不需進行型別轉換

Controller：

```C#
ViewBag.Message = "Hello";
```

View：

```HTML
<h1>@ViewBag.Message</h1>
```

注意：若是`ViewData`與`ViewBag`同時使用，必須注意命名，若使用相同名稱，後面的資料會覆蓋掉前面的資料

Controller：
```C#
// 將ViewData與ViewBag都設為Message：
ViewData["Message"] = "ViewData test!";
ViewBag.Message = "Hello";
```

View：

```HTML
<h1>@ViewData["Message"]</h1>
<h1>@ViewBag.Message</h1>
<h1>@ViewData["Message"]</h1>
```

結果：因為`ViewBag.Message`設為`Hello`，一併影響到`ViewData["Message"]`的值，所以顯示出來都是`Hello`

![](https://drive.google.com/uc?export=view&id=18TVLCosq--uaYcO9cFAZJjmbvnzl9xlm)

* `TempData`：與`ViewData`一樣都是字典型別，為`TempDataDictionary`型別，資料暫存在Session中，所以不僅限於同個Action的傳送，可以做到跨Action的資料傳送，一樣只能維持一個Http請求

Controller：

```C#
public ActionResult Index()
{
    ViewData["Message"] = TempData["Message"];
    var data = db.GetMessages();
    ViewData.Model = data;
    return View();
}

public ActionResult TempTest()
{
    TempData["Message"] = "Temp Test!";
    return RedirectToAction("Index");
}
```

View：

```HTML
<h1>@ViewData["Message"]</h1>
@Html.ActionLink("TempTest", "TempTest")
```

結果： 第一次進入頁面因為沒有設定`TempData`所以不會顯示字串，按下連結經過`RedirectToAction`之後，就可以看到字串了

第一次進入：

![](https://drive.google.com/uc?export=view&id=1qfv-8WUSFc9i250_qY0qThXuV47sxOVP)

第二次進入：

![](https://drive.google.com/uc?export=view&id=18BGdBaKLy0_Jj03rZlwRC-DApiMDWG0u)

## 模型繫結

不同於傳統ASP.NET採用`Resquest.Form()`取得資料，在ASP.NET MVC中會使用模型繫結(Model Binding)來取得資料，大部分的資料型態都能處理，如果有特殊需求，也可以自己實作繼承`IModelBinger`介面的類別

###　簡單的模型繫結 — 表單範例

Controller： 宣告一個參數，將它放入`ViewBag.Content`中

```C#
public ActionResult ModelBind(string content)
{
    ViewBag.Content = content;
    return View();
}
```

View：表單送出後，name為content的輸入框的值，會做為Controller的Action的參數

```HTML
<form action="/GuestBooks/ModelBind" method="post">
    <div>
        輸入內容：<input type="text" name="content" />
    </div>
    <div>
        <input type="submit" value="送出" />
    </div>
</form>
<div>
    <p>你的輸入為：@ViewBag.Content</p>
</div>
```

結果：

![](https://drive.google.com/uc?export=view&id=1q3onc2EqQ-2hS6-eyZIVXCMYkhHY4HiJ)

送出表單後

![](https://drive.google.com/uc?export=view&id=12YcXwi7EU7olJiiG9VA_JjzhNeQHJk3B)

### 複雜的資料模型繫結 — 表單範例

如果表單的輸入欄位不只一個，除了可以使用多個參數外，也可以自己定義一個類別，用來當作表單資料的接收