## Model職責

Model是實作資料邏輯的部分，在ASP.NET MVC專案中有關「資料」的部分都交由Model負責，其餘像是網站流程、頁面顯示等與資料不相關的工作都不該在Model中撰寫，以達到MVC強調的職責分離原則。Model在專案中的獨立性很高，不會受到Controller與View的影響，所以可以獨立寫成一個專案，讓多個ASP.NET MVC專案存取。

## Model開發

在ASP.NET MVC中的Model開發會採用ORM技術，像是LINQ to SQL、Entity Framework等等，可以加速Model的開發，將重心放在物件的操作、資料的驗證與商業邏輯撰寫上，而不是專注在撰寫資料庫語法的部分。當Model越來越複雜後，會造成檔案的程式碼太過冗長，所以會將商業邏輯的部分獨立到Services資料夾中，讓Model專注在資料庫存取跟格式驗證上。

## Code First 範例

1. 建立專案

![](https://drive.google.com/uc?export=view&id=1G_ygbpY36iT-EoiwDF_fwd-RHPkjMlD_)


![](https://drive.google.com/uc?export=view&id=1iGy4-x5OZTOrdxSyfrFXMczsu02yQYVV)


![](https://drive.google.com/uc?export=view&id=1_scWS4aXUGeLag2rC3AqC0v62fqDrtx7)


2. 新增類別

在Models資料夾按右鍵→加入→選擇「類別」


![](https://drive.google.com/uc?export=view&id=1YcXTC67A6d-v-jPOa9D5lCdiqx2wlpnR)


點選「類別」→名稱設為GuestBook.cs→按下「新增」


![](https://drive.google.com/uc?export=view&id=18sUOT_DdtJhJ2YxYeAsVUu8u9ylszVFI)


建立GuestBook物件
```C#
public class GuestBook
{
    public int id { get; set; }
    public string name { get; set; }
    public string content { get; set; }
}
```
按下「建置」→「建置方案」

3. 新增Controller

在Controllers資料夾按右鍵→加入→選擇「控制器」


![](https://drive.google.com/uc?export=view&id=19AkLFggqlVvjBSA90ivD0vECAYAD4vF1)

選擇「具有檢視、使用Entity Framework的MVC5控制器」


![](https://drive.google.com/uc?export=view&id=19A591n4X5Ca9UwmVw-e1iYsFsi_Qv451)


設定資料內容類別


![](https://drive.google.com/uc?export=view&id=1rWf2ZyBUUjQLwFcI9KtM0uq9sJS3gbeB)


設定完成後，按「加入」按鈕，會自動產生Controller與View

![](https://drive.google.com/uc?export=view&id=1aR9QIV_I6NfNuuzhkyu7XGxehgsQ06Ty)


4. 測試成果

輸入`https://localhost:44381/GuestBooks`進入頁面

![](https://drive.google.com/uc?export=view&id=1F1bZQ4NhFir6oJZfLsnMirRkUNM2ZCnz)

新增一筆資料

![](https://drive.google.com/uc?export=view&id=1TPWzujiP7bwPXN_ChPiC9KxvucsTg9Cx)

觀看新增成功的結果

![](https://drive.google.com/uc?export=view&id=1e9Je_tOkn-pHKloWMIeJebM89FkMG5vH)

5. 自動產生的資料表定義

![](https://drive.google.com/uc?export=view&id=1Fd9ii490MBECEKM1QSJXzTKR_2BNJn2W)

## Code First 資料模型屬性

