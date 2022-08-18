Context package 是在 Go 1.17 加入的新功能，它主要是用來處理 concurrent programming 會碰到的問題。
以 5G 的 Network Functions 為例，它至少會有一個 network interface，為了提高工作效率，我們可能會將不同的任務交付給不同的 worker（goroutine）。
在這個情況下，我們可能會碰到幾個棘手的問題：
- 確定 worker 的執行順序
- 每個 worker 底下可能還有其他 goroutine，如果服務要將服務關閉，我們需要找到方法一次關閉所有相關聯的 worker

## Context 使用方式

為了控制 worker，我們可以在 `main()` 建立 context，再將這份 context 傳入 goroutine：
```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	ctx, cancel := context.WithCancel(context.Background())

	go func(ctx context.Context) {
		<-ctx.Done()
		fmt.Println("Worker done.")
	}(ctx)

	time.Sleep(2 * time.Second)
	cancel()
	time.Sleep(2 * time.Second)
}
```

觀察上面的程式碼，我們可以發現在建立 context 時使用了 `context.WithCancel(context.Background())`，這段程式碼是上面範例中最重要的部分：
- `context.Background()` 用於建立一個空的 context，因此它會回傳一個內容為 nil 的 `context.Context` type 資料
- `WithCancel()` 可以幫助我們派生出新的 context，在上面的程式碼中，我們將衍生的 context 傳入 goroutine 之中，而這個 context 會回傳一個 CancelFun 給呼叫者（也就是 cancel 變數）

以上面的程式碼來看，`main()` 建立 goroutine 後會等候兩秒鐘，再呼叫 `cancel()` 告知 goroutine 需要結束運作。
而 goroutine 從被建立開始就在等待 channel 的另一頭送來訊息，等 goroutine 收到 `<-ctx.Done()`，它就會印出 `Worker done.` 訊息。

### 小實驗 1：由 worker 呼叫 cancel function 會發生什麼事？
