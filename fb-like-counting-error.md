# Kpopn 文章 FB like 數異常探討

問題
-----

在 [Kpopn](//kpopn.com) 站上的單一一篇文章，同時存在兩組 FB like 計數，且統計數量不同。以 [神話 5/16 台北演唱會座位圖](http://kpopn.com/2015/04/15/270867/) 此文章為例，共有以下兩組 FB like：

1. http://kpopn.com/2015/04/15/270867/ ![](http://drop.wake.gs/1g86G+)
2. http://kpopn.com/?p=270867 ![](http://drop.wake.gs/jcAe+)

此情況導致了「實際上被 Like 數量很多，但文章上顯示出來的數字很少」這一問題

![](http://drop.wake.gs/15HOi+)

FB 面向的追蹤和觀察
--------------------------

我們先透過 FB 的 [Open Graph Object Debugger](https://developers.facebook.com/tools/debug/og/object/) / [Graph API Explorer](https://developers.facebook.com/tools/explorer) 兩套工具來對兩組網址做檢查：

- Debugger with 正確網址 - [連結](https://developers.facebook.com/tools/debug/og/object/?q=http://kpopn.com/2015/04/15/270867/)
- Dubugger with 短網址（?p=）- [連結](https://developers.facebook.com/tools/debug/og/object/?q=http%3A%2F%2Fkpopn.com%2F%3Fp%3D270867)
- Explorer with 正確網址 - [連結](https://developers.facebook.com/tools/explorer/145634995501895/?method=GET&path=973711015994925&version=v2.3&) 進一步觀察 likes [連結](https://developers.facebook.com/tools/explorer/145634995501895/?method=GET&path=973711015994925%2Flikes&version=v2.3&)
- Explorer with 短網址（?p=） - [連結](https://developers.facebook.com/tools/explorer/145634995501895/?method=GET&path=966140906759377&version=v2.3&) 進一步觀察 likes [連結](https://developers.facebook.com/tools/explorer/145634995501895/?method=GET&path=966140906759377%2Flikes&version=v2.3&)

從 Debbuger 可以看到，短網址基本上在擷取過程中都被判定為 404（找不到網頁）

![](http://drop.wake.gs/17YUF+)

但是一個不存在的網址實際上還是可以被按 like 和統計的，例如以下

![](http://drop.wake.gs/16N5j+)

而擷取錯誤的短網址在手動重新抓取後，可以獲得正確的指向

![](http://drop.wake.gs/15Yxl+)

所以由此可以獲得一些推測：

1. 當短網址被按下 like 時（怎麼按 / 在哪裡被按下的暫不考慮），FB 向 Kpopn 擷取此文章並沒有成功，可能是發表文章的時間或其他未知原因所導致。
2. 短網址在第一次被擷取時，並沒有「正確達成轉向」（按照目前 kpopn 的系統，短網址應該會被 HTTP 301 指向到正式網址）<br />![](http://drop.wake.gs/12ElM+)

如果再從 Graph API Explorer 來看，正式網址的擷取如下，有找到 og 的 url 和 share_count（包含 like 數）

![](http://drop.wake.gs/1brPH+)

短網址的則是 og 的 url 直接變成了 kpopn.com

![](http://drop.wake.gs/L8Yh+)

不過這是由於 Graph Explorer 以 Edge 為觀測的關係，我們改採 Node 的方式觀測的話，分別會得到以下：

正式網址的 Node 模式

![](http://drop.wake.gs/19Uqr+)

短網址的 Node 模式則是直接報錯

![](http://drop.wake.gs/16AQm+)

如果進一步查看 Likes 的情況（資料太長就不貼圖了）可以發現正式網址的 Graph Explorer 吐出正確的 like 資料，但是短網址卻只顯示約 12 筆 like 數，這和前面由 Debugger 所獲取的資料大相逕庭。

但是這代表短網址由 Debugger 所觀察到的 Likes 數量有問題嗎？但是直接把短網址塞去 FB 用來產生 Like Button 的工具查看，顯示出來的數字卻是正確的

![](http://drop.wake.gs/1byjU+)

到此為止，整個變得很難推敲下去，因為各方工具所查找出的資訊情況並不一致。所以退後一步，我們把聚焦拉遠一點，先把情況粗分為以下：

1. FB 的計算正常，代表正式網址和短網址的 Like 統計都有正常運作；也就是說，網路上一共出現了至少兩個地方，一個地方有人對正式網址按下 Like，另一個地方則是對短網址按下 Like。
2. FB 的計算異常，代表短網址部份因為某些狀況而出現統計異常。

無論是以上哪種，其實背後都共通有著一個狀況 - Kpopn 為什麼會有短網址的出現？短網址有必要嗎？

Kpopn 面向的追蹤
----------------------

如果真的有一組「短網址的 Like Button」被放在網路上，那 Kpopn 上面應該要可以找的到蛛絲馬跡。Bi 已經說過一般文章分享只會出現在 FB / Plurk / Twitter 三處，而三個地方的分享網址我都檢查過，並非是短網址。

返回測試站，對暫存檔、系統自身、資料庫三個方向進行搜尋，最後只有找到兩處：

一是每個頁面的 HTML 內有一個 shortlink 的資訊

![](http://drop.wake.gs/189iV+)

二則是網站的 [RSS feed](http://kpopn.com/feed/) 裡有顯示出這組短網址

![](http://drop.wake.gs/1gSqk+)


結論與處理方式
-------------------

嗯，以目前手邊追到的資訊來看，我想不到積極式（找到病因並搞定）的解決方案。但是防禦式（處理可能的病因並等待是否會再出問題）的解決方案是可以先嘗試的，也就是徹底把短網址從 Kpopn 系統中移除，完全不在任何地方顯示。

至少把造成整個 Like 統計問題的「短網址」先拔掉，看看是不是這樣就能解決問題…
