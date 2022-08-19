
![image](https://user-images.githubusercontent.com/42661015/185561868-d3cd276c-2243-44df-be5f-c7881b51520f.png)


Goroutine 比起一般的 Process 更輕量化（更小的 Stack size 帶來更高的 Context-Switching performance），我想剛開始接觸 Goroutine 會是 Golang 的開發者都會對於這樣的設計感到驚艷，因為使用 Goroutine 搭配 Go channel 或是使用 Sync.Mutex、Sync.WaitGroup 做 Concurrency Programming 真的比在 C 語言使用 POSIX Thread 或是傳統的 fork() 系統呼叫要方便太多了。

這樣方便的設計也容易讓開發者養成壞習慣：設計 Non-blocking I/O 或是 Asynchronous I/O 時會濫用 Goroutine。引用 GopherCon 2019 的議程：[[GopherCon 2019: Optimization for Number of goroutines Using Feedback Control](https://blog.monochromegane.com/blog/2019/07/25/gophercon_2019_kaburaya/)](https://blog.monochromegane.com/blog/2019/07/25/gophercon_2019_kaburaya/) 當中的研究結果，我們可以發現當 Goroutine 的數量到達一個門檻時會導致程式便的不穩定：

![image](https://user-images.githubusercontent.com/42661015/185561892-9d433d16-6a4a-4844-a8f5-9ce7414cf9c9.png)


看到這張圖表時我的第一個想法就是：那或許我們應該將 Goroutine 的數量控制在效能相對好的區間，以上圖來看就是 NumberOfCPU*2 個 Goroutines。這也代表一般的 Goroutine 使用方法已經不能被採用，而是需要去設計一個類似 Thread Pool 的機制了。

讓人意外的是，我在 Google 上搜尋 Goroutine pool 後馬上就找到了相關的技術文章：https://medium.com/17live-tech/%E9%82%A3%E4%BA%9B%E5%B9%B4%E6%88%91%E5%80%91%E8%BF%BD%E7%9A%84-goroutine-pool-e8d211757ee 

17Live 的開發團隊為了串流平台的效能最佳化開發了 https://github.com/viney-shih/goroutines 套件，透過簡單的 APIs 就可以做到 goroutine 的數量控制：

```
taskN := 7
rets := make(chan int, taskN)

// allocate a pool with 5 goroutines to deal with those tasks
p := goroutines.NewPool(5)
// don't forget to release the pool in the end
defer p.Release()

// assign tasks to asynchronous goroutine pool
for i := 0; i < taskN; i++ {
	idx := i
	p.Schedule(func() {
		// sleep and return the index
		time.Sleep(20 * time.Millisecond)
		rets <- idx
	})
}

// wait until all tasks done
for i := 0; i < taskN; i++ {
	fmt.Println("index:", <-rets)
}
```

上面的範例程式碼是 Blocking Mode Scheduler 的使用方法，Assign 多個 Task 給 Goroutine pool 的 Go routine 或是 main thread 會被 Blocked，直到所有的任務完成為止。

Goroutine pool 這個套件也有提供 Non-Blocking Mode 的相關 API，使用方式可以參考 GitHub Repo 首頁。