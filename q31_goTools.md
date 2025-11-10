Perfect 👏 — this is your **31st OSS Practical**, and it’s all about **demonstrating Go Tools** — one of Go’s biggest strengths!

Unlike most programming languages that rely on external tools or IDEs, Go ships with a **rich set of built-in developer tools** for building, testing, analyzing, formatting, and documenting code — all directly accessible through the `go` command-line toolchain.

You only need to **choose one** of the tools to demonstrate.
Let’s go with **`go test`** (unit testing and benchmarking), since it’s widely used in real-world Go projects and clearly demonstrates Go’s *built-in testing framework*.

---

# 🧩 PRACTICAL AIM

✅ To demonstrate the **Go tool `go test`**, which is used for **unit testing and benchmarking** Go programs.
✅ To understand how Go provides **integrated testing tools** without external frameworks.

---

# 🧠 THEORY

### 🔹 What is `go test`?

The **`go test`** command automates testing of Go packages.

It:

* Compiles test files ending with `_test.go`
* Executes all functions with the signature `func TestXxx(*testing.T)`
* Reports success or failure
* Optionally performs **benchmarks** and **example tests**

✅ No extra libraries or frameworks — everything is built-in.

---

# ⚙️ SETUP

You can run this demo in:

* Local terminal (Linux/Windows)
* VS Code Go extension
* Online Go Playground (for basic version)

Check Go installation:

```bash
go version
```

---

# 🧩 PROGRAM: Demonstrate `go test`

### Step 1: Create a new module

```bash
mkdir gotest-demo && cd gotest-demo
go mod init gotest-demo
```

---

### Step 2: Create a file — `mathutils.go`

```go
package mathutils

// Add returns the sum of two integers
func Add(a, b int) int {
	return a + b
}

// Multiply returns the product of two integers
func Multiply(a, b int) int {
	return a * b
}
```

---

### Step 3: Create a test file — `mathutils_test.go`

```go
package mathutils

import "testing"

// Unit test for Add function
func TestAdd(t *testing.T) {
	result := Add(2, 3)
	expected := 5
	if result != expected {
		t.Errorf("Expected %d, got %d", expected, result)
	}
}

// Unit test for Multiply function
func TestMultiply(t *testing.T) {
	result := Multiply(4, 5)
	expected := 20
	if result != expected {
		t.Errorf("Expected %d, got %d", expected, result)
	}
}
```

---

### Step 4: Run Tests

```bash
go test
```

✅ Output:

```
ok  	gotest-demo/mathutils	0.001s
```

---

### Step 5: Verbose Output

```bash
go test -v
```

Output:

```
=== RUN   TestAdd
--- PASS: TestAdd (0.00s)
=== RUN   TestMultiply
--- PASS: TestMultiply (0.00s)
PASS
ok  	gotest-demo/mathutils	0.002s
```

✅ Both tests passed successfully.

---

### Step 6: Introduce a Bug (Optional Demo)

Change one function in `mathutils.go`:

```go
func Multiply(a, b int) int {
	return a + b // Bug: using + instead of *
}
```

Run again:

```bash
go test -v
```

Output:

```
=== RUN   TestAdd
--- PASS: TestAdd (0.00s)
=== RUN   TestMultiply
    mathutils_test.go:14: Expected 20, got 9
--- FAIL: TestMultiply (0.00s)
FAIL
exit status 1
FAIL	gotest-demo/mathutils	0.003s
```

✅ The test catches the bug — proof that Go’s test system works.

---

# 🧩 STEP 7: Add a Benchmark Test (Optional)

Append to `mathutils_test.go`:

```go
func BenchmarkAdd(b *testing.B) {
	for i := 0; i < b.N; i++ {
		Add(10, 20)
	}
}
```

Run benchmark:

```bash
go test -bench=.
```

Output:

```
goos: linux
goarch: amd64
pkg: gotest-demo/mathutils
BenchmarkAdd-8   	1000000000	         0.30 ns/op
PASS
ok  	gotest-demo/mathutils	0.304s
```

✅ Benchmark results show how many operations per second the function can execute.

---

# 🧩 WHAT YOU DEMONSTRATED

| Feature                 | Description                           |
| ----------------------- | ------------------------------------- |
| **Unit Testing**        | Automated verification of functions   |
| **Benchmarking**        | Performance measurement per iteration |
| **Automation**          | No extra tools or frameworks needed   |
| **Bug Detection**       | Catch logic errors early              |
| **Standardized Naming** | `_test.go` files auto-detected by Go  |

---

# ⚖️ COMPARISON: `go test` vs Other Tools

| Language   | Tool                  | Extra Setup          | Benchmarking    | Integration      |
| ---------- | --------------------- | -------------------- | --------------- | ---------------- |
| **Go**     | `go test`             | Built-in             | ✅ Yes           | CLI & IDE        |
| **Python** | `unittest` / `pytest` | Requires install     | ⚠️ Manual       | Limited          |
| **Java**   | JUnit                 | External lib         | ⚠️ Via profiler | IDE dependent    |
| **C/C++**  | GoogleTest            | External build setup | ⚠️ Manual       | Manual makefiles |

✅ **Go’s built-in test tool** is simpler and standardized across all projects.

---

# 📘 MARKDOWN REPORT FILE (`go_test_tool_demo.md`)

````markdown
# 🧩 Demonstration: Go Tool – `go test`

## 🎯 Aim
To demonstrate the use of **`go test`**, the built-in Go tool for unit testing and benchmarking code.

---

## 🧠 Theory
The `go test` command automatically detects and runs test functions defined in `_test.go` files.  
Each test function follows the naming convention `func TestXxx(*testing.T)`.

It ensures:
- Code correctness  
- Automated testing during development  
- Integrated performance benchmarks  

---

## ⚙️ Steps Performed

### 1️⃣ Create Module
```bash
go mod init gotest-demo
````

### 2️⃣ Write Source File (`mathutils.go`)

```go
package mathutils
func Add(a, b int) int { return a + b }
func Multiply(a, b int) int { return a * b }
```

### 3️⃣ Write Test File (`mathutils_test.go`)

```go
package mathutils
import "testing"

func TestAdd(t *testing.T) {
	if Add(2, 3) != 5 {
		t.Errorf("Add failed")
	}
}
func TestMultiply(t *testing.T) {
	if Multiply(4, 5) != 20 {
		t.Errorf("Multiply failed")
	}
}
```

### 4️⃣ Run Tests

```bash
go test -v
```

**Output:**

```
=== RUN   TestAdd
--- PASS: TestAdd (0.00s)
=== RUN   TestMultiply
--- PASS: TestMultiply (0.00s)
PASS
ok  	gotest-demo/mathutils	0.002s
```

---

### 5️⃣ Optional: Benchmark Test

```go
func BenchmarkAdd(b *testing.B) {
	for i := 0; i < b.N; i++ {
		Add(10, 20)
	}
}
```

Run:

```bash
go test -bench=.
```

---

## 🧩 Observations

* Tests run automatically by name convention `_test.go`
* Clear PASS/FAIL output
* No separate Makefiles or test frameworks needed

---

## ⚖️ Comparison

| Tool      | Purpose               | Needs External Lib | Benchmark Support |
| --------- | --------------------- | ------------------ | ----------------- |
| `go test` | Built-in testing tool | ❌ No               | ✅ Yes             |
| `pytest`  | Python unit testing   | ✅ Yes              | ⚠️ Limited        |
| `JUnit`   | Java testing          | ✅ Yes              | ⚠️ Manual         |

---

## ✅ Conclusion

The **`go test`** tool demonstrates Go’s philosophy of simplicity and standardization.
It provides **built-in testing and benchmarking** support, making Go ideal for **robust, maintainable, and production-grade software**.

---

## 📚 References

* [Go Testing Package Docs](https://pkg.go.dev/testing)
* [Go Command Documentation](https://go.dev/doc/cmd)
* [Tour of Go](https://tour.golang.org/)

```

---

# 💡 VIVA / EXAM QUICK RECAP

| Question | Answer |
|-----------|---------|
| What does `go test` do? | Runs all test functions from `_test.go` files. |
| How is a test function defined? | `func TestXxx(t *testing.T)` |
| Does Go need external libraries for testing? | No, it’s built-in. |
| What flag runs in verbose mode? | `-v` |
| What’s a benchmark function? | `func BenchmarkXxx(b *testing.B)` |
| Can `go test` detect logic bugs? | Yes, via assertions. |
| Does `go test` create binaries? | Yes, temporary ones during run. |
| How does it improve quality? | Enforces testing as part of build workflow. |

---

Would you like me to prepare another variant for a **different Go tool** (e.g., `go fmt` or `go vet`) — so you can keep one as a backup demonstration in case your examiner picks a different tool?
```
