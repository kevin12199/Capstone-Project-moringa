# Getting Started with Go (Golang) – A Beginner's Toolkit

> **Capstone Project | Moringa School | Generative AI-Assisted Learning**

---

## 1. Title & Objective

**Technology Chosen:** Go (Golang)

**Why Go?**
Go is a modern, statically typed, compiled language built by Google. It is known for being fast, simple, and excellent for building web servers, CLI tools, and distributed systems. Unlike Python or JavaScript, Go forces you to think about types and structure early — which builds strong programming habits.

**End Goal:**
By the end of this guide, you will have:
- Installed Go on your machine
- Written and run a "Hello, World!" program
- Built a small HTTP web server that responds to requests in the browser
- Understood the basics of Go's project structure

---

## 2. Quick Summary of Go

**What is it?**
Go (also called Golang) is an open-source programming language designed at Google in 2007 and released publicly in 2009. It compiles to a single native binary, making deployments extremely simple — no runtime or interpreter needed.

**Where is it used?**
- Backend web servers and REST APIs
- Command-line tools (CLI)
- Cloud infrastructure (Docker and Kubernetes are written in Go)
- Microservices and distributed systems

**Real-world example:**
Docker — the container platform used by millions of developers worldwide — is written entirely in Go. Its speed and low memory footprint make it ideal for systems-level work.

---

## 3. System Requirements

| Requirement | Details |
|-------------|---------|
| Operating System | Windows 10+, macOS 11+, Ubuntu 20.04+ |
| Disk Space | ~500 MB |
| RAM | 2 GB minimum (4 GB recommended) |
| Code Editor | VS Code (recommended) with the Go extension |
| Terminal | Bash, Zsh, PowerShell, or Command Prompt |

---

## 4. Installation & Setup Instructions

### Step 1 — Download Go

Visit the official Go downloads page: https://go.dev/dl/

Choose the installer for your OS:
- **Windows:** `.msi` installer
- **macOS:** `.pkg` installer
- **Linux:** `.tar.gz` archive

### Step 2 — Install Go

**On macOS/Linux (via terminal):**
```bash
# Download (replace version as needed)
wget https://go.dev/dl/go1.22.0.linux-amd64.tar.gz

# Remove old installation and extract
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.22.0.linux-amd64.tar.gz

# Add Go to your PATH (add this to ~/.bashrc or ~/.zshrc)
export PATH=$PATH:/usr/local/go/bin

# Reload shell config
source ~/.bashrc
```

**On Windows:**
Run the downloaded `.msi` file and follow the installer prompts. Go will be added to your PATH automatically.

### Step 3 — Verify Installation

Open a new terminal and run:
```bash
go version
```

**Expected output:**
```
go version go1.22.0 linux/amd64
```

### Step 4 — Install VS Code Go Extension (Optional but Recommended)

1. Open VS Code
2. Press `Ctrl+Shift+X` to open Extensions
3. Search for **"Go"** by the Go Team at Google
4. Click **Install**

---

## 5. Minimal Working Examples

### Example 1 — Hello, World!

**What it does:** Prints a greeting to the terminal. This is the classic first program in any language.

**Step 1: Create a project folder**
```bash
mkdir hello-go
cd hello-go
go mod init hello-go
```

**Step 2: Create `main.go`**
```go
package main  // Every Go program starts with a package declaration

import "fmt"  // fmt is Go's standard formatting/printing library

func main() {  // main() is the entry point — Go starts here
    fmt.Println("Hello, World! Welcome to Go 🚀")
}
```

**Step 3: Run it**
```bash
go run main.go
```

**Expected output:**
```
Hello, World! Welcome to Go 🚀
```

---

### Example 2 — Simple HTTP Web Server

**What it does:** Starts a web server on port 8080. When you open `http://localhost:8080` in your browser, you see a greeting.

**Create `server.go`:**
```go
package main

import (
    "fmt"
    "net/http"  // Go's built-in HTTP library — no extra packages needed
)

// handler is a function that processes each incoming HTTP request
func handler(w http.ResponseWriter, r *http.Request) {
    // r.URL.Path is the URL path the user visited (e.g. "/" or "/about")
    fmt.Fprintf(w, "Hello from Go! You visited: %s", r.URL.Path)
}

func main() {
    // Register "/" to be handled by our handler function
    http.HandleFunc("/", handler)

    fmt.Println("Server running at http://localhost:8080 ...")

    // Start the server and listen on port 8080
    // log.Fatal will print an error and exit if the server fails to start
    http.ListenAndServe(":8080", nil)
}
```

**Run it:**
```bash
go run server.go
```

**Open your browser and visit:** `http://localhost:8080`

**Expected output in browser:**
```
Hello from Go! You visited: /
```

**Stop the server:** Press `Ctrl+C` in the terminal.

---

## 6. AI Prompt Journal

Below are the prompts used when learning Go with the help of generative AI at [ai.moringaschool.com](https://ai.moringaschool.com).

---

**Prompt 1:**
> *"I'm a beginner developer. Give me a step-by-step guide to install Go on Ubuntu Linux and verify the installation."*

**AI Response Summary:**
The AI provided a clean set of terminal commands including `wget`, `tar`, and `export PATH` instructions. It also explained why each command was needed — which helped me understand what was happening, not just copy-paste blindly.

**Helpfulness Evaluation:**
Very helpful. It saved about 30 minutes of searching through the official docs and Stack Overflow. The PATH configuration step in particular was explained clearly.

---

**Prompt 2:**
> *"Explain Go's `package main` and `func main()` to a beginner. Why are they required?"*

**AI Response Summary:**
The AI explained that `package main` tells the Go compiler this file is an executable (not a library), and `func main()` is the program's entry point. It gave an analogy to a book's table of contents — the package groups related code, and `main` is where reading starts.

**Helpfulness Evaluation:**
Excellent. The analogy made it click instantly. Understanding this removed the "magic" feeling around Go's syntax.

---

**Prompt 3:**
> *"Write a simple HTTP web server in Go that responds with a custom message. Add comments explaining each line."*

**AI Response Summary:**
The AI generated the `net/http` server code with inline comments. It also explained the difference between `http.HandleFunc` and `http.Handle`, and pointed out that Go's standard library has HTTP support built-in — no Express.js equivalent needed.

**Helpfulness Evaluation:**
Highly helpful. The explanation of why no third-party library is needed was an important "aha moment." It highlighted one of Go's biggest strengths.

---

**Prompt 4:**
> *"What are common errors beginners make when running their first Go program, and how do I fix them?"*

**AI Response Summary:**
The AI listed: unused imports causing compile errors, forgetting `go mod init`, and `PATH` not being set correctly after installation. For each, it gave the exact error message and fix.

**Helpfulness Evaluation:**
Very useful as pre-emptive troubleshooting. Two of the listed errors are documented in Section 7 below — they occurred during this project.

---

## 7. Common Issues & Fixes

### Issue 1 — `go: command not found`

**Cause:** Go's binary path was not added to your terminal's PATH.

**Fix:**
```bash
# Add this line to your ~/.bashrc or ~/.zshrc
export PATH=$PATH:/usr/local/go/bin

# Reload
source ~/.bashrc

# Verify
go version
```

**Reference:** https://go.dev/doc/install

---

### Issue 2 — `imported and not used: "fmt"` (compile error)

**Cause:** Go does not allow unused imports. This is enforced at compile time.

**Error message:**
```
./main.go:3:8: "fmt" imported and not used
```

**Fix:** Remove any import you are not actively using in your code.

```go
// BAD — causes error if fmt is never called
import "fmt"

// GOOD — only import what you use
import "net/http"
```

---

### Issue 3 — Port Already in Use

**Error message:**
```
listen tcp :8080: bind: address already in use
```

**Cause:** Another process is already using port 8080.

**Fix:**
```bash
# Find the process using the port
sudo lsof -i :8080

# Kill it (replace PID with the actual process ID)
kill -9 <PID>

# Or simply use a different port in your code
http.ListenAndServe(":9090", nil)
```

---

### Issue 4 — `go mod init` Not Run

**Error message:**
```
go: go.mod file not found in current directory or any parent directory
```

**Fix:**
```bash
# Always initialise a module before running code
go mod init your-project-name
go run main.go
```

**Reference:** https://go.dev/ref/mod

---

## 8. References

| Resource | Link |
|----------|------|
| Official Go Documentation | https://go.dev/doc/ |
| Go Tour (Interactive) | https://go.dev/tour/ |
| Go Standard Library Reference | https://pkg.go.dev/std |
| Go by Example | https://gobyexample.com/ |
| Installing Go | https://go.dev/doc/install |
| Go Modules Guide | https://go.dev/ref/mod |
| YouTube: Go in 100 Seconds (Fireship) | https://www.youtube.com/watch?v=446E-r0rXHI |
| Stack Overflow — Go Tag | https://stackoverflow.com/questions/tagged/go |

---

*Prepared using Generative AI assistance via ai.moringaschool.com · Moringa School Capstone Project*
