Perfect 👍 — this is your **30th OSS practical**, and it’s focused on **demonstrating a feature of the Go language (Golang)** — one of the most popular open-source languages designed for **concurrent programming, simplicity, and performance**.

You can choose **any one** of the features listed.
Let’s go with the **most interesting and demonstrative one — “Multithreading and Concurrency”** using **Goroutines and Channels**, since it’s unique to Go and very easy to visualize in practical exams.

---

# 🧩 PRACTICAL AIM

✅ To write a Go program demonstrating **multithreading and concurrency** using **goroutines** and **channels** — a key feature of the Go language.

---

# 🧠 THEORY

### 🔹 Concurrency in Go

Go provides **concurrency** through **goroutines** (lightweight threads) and **channels** (for communication between goroutines).

Unlike traditional threads, **goroutines** are managed by the Go runtime, not the OS — making them:

* Lightweight
* Fast to start
* Efficient for I/O and network applications

---

### 🔹 Key Concepts

| Concept          | Description                                                         |
| ---------------- | ------------------------------------------------------------------- |
| **Goroutine**    | A lightweight function running independently (like a thread)        |
| **Channel**      | Used to send/receive data between goroutines safely                 |
| **go keyword**   | Used to start a new goroutine                                       |
| **sync package** | Provides synchronization primitives like `WaitGroup`, `Mutex`, etc. |

---

# ⚙️ SETUP (for demonstration)

You can run this Go program on:

* Linux / Windows with Go installed
* Online Go playground: [https://go.dev/play/](https://go.dev/play/)

Install Go (if needed):

```bash
sudo apt install golang -y
```

Check version:

```bash
go version
```

---

# 🧩 PROGRAM 1 — **Multithreading and Concurrency using Goroutines and Channels**

Create a file named `concurrency_demo.go`

```go
package main

import (
	"fmt"
	"time"
)

// Function to simulate task
func printNumbers(name string, delay time.Duration) {
	for i := 1; i <= 5; i++ {
		time.Sleep(delay)
		fmt.Printf("[%s] Count: %d\n", name, i)
	}
}

func main() {
	fmt.Println("🔹 Go Concurrency Demonstration 🔹")
	fmt.Println("Main program started...\n")

	// Launch two goroutines (lightweight threads)
	go printNumbers("Goroutine-1", 500*time.Millisecond)
	go printNumbers("Goroutine-2", 700*time.Millisecond)

	// Wait for goroutines to finish
	time.Sleep(4 * time.Second)
	fmt.Println("\nMain program completed.")
}
```

---

### 🧠 OUTPUT

```
🔹 Go Concurrency Demonstration 🔹
Main program started...

[Goroutine-1] Count: 1
[Goroutine-2] Count: 1
[Goroutine-1] Count: 2
[Goroutine-2] Count: 2
[Goroutine-1] Count: 3
[Goroutine-1] Count: 4
[Goroutine-2] Count: 3
[Goroutine-1] Count: 5
[Goroutine-2] Count: 4
[Goroutine-2] Count: 5

Main program completed.
```

✅ Both goroutines execute **concurrently**, demonstrating Go’s multithreading capability.

---

# 🧩 PROGRAM 2 — **Using Channels for Synchronization**

Modify to include channels for communication:

```go
package main

import (
	"fmt"
	"time"
)

// Worker simulates a background task
func worker(id int, ch chan string) {
	for i := 1; i <= 3; i++ {
		time.Sleep(time.Duration(id) * 400 * time.Millisecond)
		ch <- fmt.Sprintf("Worker %d completed task %d", id, i)
	}
}

func main() {
	ch := make(chan string)

	// Start two workers concurrently
	go worker(1, ch)
	go worker(2, ch)

	// Collect results from channel
	for i := 1; i <= 6; i++ {
		msg := <-ch
		fmt.Println(msg)
	}

	fmt.Println("✅ All workers finished.")
}
```

### 🧠 OUTPUT

```
Worker 1 completed task 1
Worker 2 completed task 1
Worker 1 completed task 2
Worker 2 completed task 2
Worker 1 completed task 3
Worker 2 completed task 3
✅ All workers finished.
```

✅ Channels ensure **synchronized communication** between concurrent goroutines.

---

# 🧩 PROGRAM 3 — **Access Hardware Core Information**

To show Go’s awareness of **hardware concurrency**, you can use the `runtime` package.

```go
package main

import (
	"fmt"
	"runtime"
)

func main() {
	fmt.Println("🔹 Go Runtime Hardware Information 🔹")
	fmt.Printf("Number of CPUs available: %d\n", runtime.NumCPU())
	fmt.Printf("Number of Goroutines running: %d\n", runtime.NumGoroutine())
}
```

### Output:

```
🔹 Go Runtime Hardware Information 🔹
Number of CPUs available: 8
Number of Goroutines running: 1
```

✅ Demonstrates Go’s built-in ability to access hardware concurrency info.

---

# 🧱 HOW TO RUN

```bash
go run concurrency_demo.go
```

Or build and execute:

```bash
go build concurrency_demo.go
./concurrency_demo
```

---

# 🧠 FEATURES DEMONSTRATED

| Feature                | Description                                      |
| ---------------------- | ------------------------------------------------ |
| **Goroutines**         | Demonstrate Go’s lightweight concurrency threads |
| **Channels**           | Show inter-goroutine communication               |
| **Runtime Control**    | Detect CPU cores for parallelism                 |
| **Automatic GC**       | Go automatically manages memory cleanup          |
| **Simplicity**         | Minimal syntax; no class or inheritance needed   |
| **Static Compilation** | Produces a standalone binary (`.exe` or ELF)     |

---

# ⚖️ COMPARISON (Go vs Traditional Threads)

| Feature           | **Go (Goroutines)**            | **C/C++ Threads**        |
| ----------------- | ------------------------------ | ------------------------ |
| Thread type       | User-space lightweight threads | OS-level threads         |
| Creation overhead | Very low (~2KB stack)          | High (~1MB stack)        |
| Communication     | Channels                       | Shared memory or mutexes |
| Scheduler         | Go runtime scheduler           | OS scheduler             |
| Simplicity        | `go func()` syntax             | Complex pthread APIs     |
| Memory safety     | Garbage-collected              | Manual memory management |

✅ **Result:** Go makes concurrent programming simple, efficient, and safe.

---

# 🧩 MARKDOWN REPORT FILE (`go_concurrency_demo.md`)

````markdown
# 🧩 Demonstration: Concurrency in Go Language

## 🎯 Aim
To demonstrate the feature of **multithreading and concurrency** in the Go language using goroutines and channels.

---

## 🧰 Tools Used
- Go Language (1.21 or later)
- Terminal or VS Code IDE
- Linux/Windows/Mac or Go Playground

---

## 🧩 Theory
Go provides concurrency using **goroutines** (lightweight threads) and **channels** for communication.  
It differs from OS threads by being **lightweight, efficient, and managed by Go runtime**.

---

## ⚙️ Program 1: Goroutines
```go
package main

import (
	"fmt"
	"time"
)

func printNumbers(name string, delay time.Duration) {
	for i := 1; i <= 5; i++ {
		time.Sleep(delay)
		fmt.Printf("[%s] Count: %d\n", name, i)
	}
}

func main() {
	fmt.Println("🔹 Go Concurrency Demonstration 🔹")
	go printNumbers("Goroutine-1", 500*time.Millisecond)
	go printNumbers("Goroutine-2", 700*time.Millisecond)
	time.Sleep(4 * time.Second)
	fmt.Println("Main completed.")
}
````

### Output:

```
[Goroutine-1] Count: 1
[Goroutine-2] Count: 1
...
Main completed.
```

---

## ⚙️ Program 2: Channels (Synchronization)

```go
package main

import (
	"fmt"
	"time"
)

func worker(id int, ch chan string) {
	for i := 1; i <= 3; i++ {
		time.Sleep(time.Duration(id) * 400 * time.Millisecond)
		ch <- fmt.Sprintf("Worker %d completed task %d", id, i)
	}
}

func main() {
	ch := make(chan string)
	go worker(1, ch)
	go worker(2, ch)
	for i := 0; i < 6; i++ {
		fmt.Println(<-ch)
	}
}
```

---

## ✅ Observations

* Multiple goroutines run **concurrently**
* Channels provide **synchronized communication**
* No manual thread management needed

---

## ⚖️ Advantages of Go Concurrency

| Feature                 | Benefit                          |
| ----------------------- | -------------------------------- |
| Lightweight             | Thousands of goroutines possible |
| Simpler Syntax          | `go func()` starts a thread      |
| Safe Communication      | Channels prevent race conditions |
| Auto Garbage Collection | Memory handled automatically     |
| Multi-core Utilization  | Go runtime uses all CPUs         |

---

## ✅ Conclusion

Go’s **goroutines and channels** make concurrent programming simple and efficient.
They eliminate complex thread management found in traditional languages, demonstrating Go’s **clean syntax, concurrency power, and runtime intelligence**.

---

## 📚 References

* [Go Official Docs](https://go.dev/doc/)
* [Tour of Go](https://tour.golang.org/)
* [Effective Go](https://go.dev/doc/effective_go)

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| What is a goroutine? | A lightweight thread managed by Go runtime. |
| What is a channel? | A Go feature for safe communication between goroutines. |
| What package is used for concurrency? | `sync` and `time`. |
| How is Go different from traditional threads? | Lightweight, faster, simpler. |
| What does `go func()` do? | Launches a new concurrent goroutine. |
| Does Go support automatic garbage collection? | Yes. |
| Can Go use multiple cores? | Yes, using the Go runtime scheduler. |
| Is Go statically compiled? | Yes — produces standalone executables. |

---

Would you like me to prepare **one more Go example** for “Web Technology (HTTP server + client)” — so you can pick either concurrency *or* web tech version in the exam (both are allowed under that question)?
```
