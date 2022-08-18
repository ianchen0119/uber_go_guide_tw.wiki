Context package 是在 Go 1.17 加入的新功能，它主要是用來處理 concurrent programming 會碰到的問題。
以 5G 的 Network Functions 為例，它至少會有一個 network interface，為了提高工作效率，我們可能會將不同的任務交付給不同的 worker（goroutine）。
在這個情況下，我們可能會碰到幾個棘手的問題：
- 確定 worker 的執行順序
- 每個 worker 底下可能還有其他 goroutine，如果服務要將服務關閉，我們需要找到方法一次關閉所有相關聯的 worker

## 使用 Context

```go=
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	ctx, cancel := context.WithCancel(context.Background())

	go func() {
		<-ctx.Done()
		fmt.Println("Worker done.")
	}()

	time.Sleep(2 * time.Second)
	cancel()
	time.Sleep(2 * time.Second)
}

```