# 3-Hour Go Learning Sprint: Word Frequency Analyzer

## 🎯 Goal
Build a working German word frequency analyzer CLI that:
- Parses subtitle files (.srt)
- Counts word frequencies
- Displays top 20 most common German words
- Is fully debuggable and testable

---

## 📋 Task Checklist

### Hour 1: Setup & Go Fundamentals (0:00-1:00)

#### Environment Setup (0-20 min)
- [ ] Install Go 1.21+
  ```bash
  # Mac: brew install go
  # Linux: sudo apt install golang-go
  # Windows: Download from golang.org
  ```
- [ ] Verify installation: `go version`
- [ ] Create project directory
  ```bash
  mkdir vocabflow-mini
  cd vocabflow-mini
  go mod init github.com/yourusername/vocabflow-mini
  ```
- [ ] Set up IDE/Editor (VSCode with Go extension recommended)

#### Tour of Go Speed-run (20-50 min)
- [ ] Complete: Basics (variables, types, functions) - [tour.golang.org](https://tour.golang.org)
- [ ] Complete: Structs and methods
- [ ] Complete: **Maps** (CRITICAL for word counting)
- [ ] Complete: **Slices** (for storing results)
- [ ] Skip for now: pointers, interfaces, concurrency

#### Project Structure (50-60 min)
- [ ] Create `main.go`
- [ ] Create `parser.go`
- [ ] Create `analyzer.go`
- [ ] Create `analyzer_test.go`

```
vocabflow-mini/
├── main.go           # Entry point & CLI
├── parser.go         # SRT parsing logic
├── analyzer.go       # Word frequency logic
└── analyzer_test.go  # Unit tests
```

---

### Hour 2: Core Functionality (1:00-2:00)

#### Build SRT Parser (0-25 min)
- [ ] Implement `ParseSRT(filename string) ([]string, error)` in `parser.go`
  - Read file content
  - Split by subtitle blocks (separated by blank lines)
  - Extract dialogue lines (skip timestamps and numbers)
  - Return slice of dialogue strings

**Code Template:**
```go
package main

import (
    "os"
    "strings"
)

func ParseSRT(filename string) ([]string, error) {
    data, err := os.ReadFile(filename)
    if err != nil {
        return nil, err
    }

    text := string(data)
    lines := strings.Split(text, "\n")

    var dialogue []string
    // TODO: Extract only dialogue lines (skip timestamps)

    return dialogue, nil
}
```

#### Word Frequency Counter (25-50 min)
- [ ] Define `WordFreq` struct in `analyzer.go`
- [ ] Implement `AnalyzeWords(text []string) []WordFreq`
  - Create `map[string]int` for counting
  - Tokenize words (split by spaces, convert to lowercase)
  - Count occurrences in map
  - Convert map to sorted slice
  - Return top N results

**Code Template:**
```go
package main

import (
    "sort"
    "strings"
)

type WordFreq struct {
    Word  string
    Count int
}

func AnalyzeWords(text []string) []WordFreq {
    wordMap := make(map[string]int)

    // Count words
    for _, line := range text {
        words := tokenize(line)
        for _, word := range words {
            wordMap[word]++
        }
    }

    // Convert to slice and sort
    var results []WordFreq
    for word, count := range wordMap {
        results = append(results, WordFreq{word, count})
    }

    sort.Slice(results, func(i, j int) bool {
        return results[i].Count > results[j].Count
    })

    return results
}

func tokenize(text string) []string {
    // TODO: Implement tokenization
    return []string{}
}
```

#### Handle German Characters (50-60 min)
- [ ] Implement `tokenize(text string) []string` function
  - Handle German special characters: ä, ö, ü, ß
  - Convert to lowercase
  - Remove punctuation
  - Split on whitespace

**Code Template:**
```go
func tokenize(text string) []string {
    text = strings.ToLower(text)

    // Remove common punctuation
    replacer := strings.NewReplacer(
        ".", "",
        ",", "",
        "!", "",
        "?", "",
        ":", "",
        ";", "",
        "-", " ",
    )
    text = replacer.Replace(text)

    words := strings.Fields(text) // Split on whitespace

    // Filter out empty strings and very short words
    var filtered []string
    for _, word := range words {
        if len(word) > 1 {
            filtered = append(filtered, word)
        }
    }

    return filtered
}
```

---

### Hour 3: CLI, Testing & Debugging (2:00-3:00)

#### Build CLI (0-20 min)
- [ ] Implement `main()` function in `main.go`
  - Parse command-line arguments
  - Call parser and analyzer
  - Display top 20 words

**Code Template:**
```go
package main

import (
    "fmt"
    "os"
)

func main() {
    if len(os.Args) < 2 {
        fmt.Println("Usage: go run . <subtitle.srt>")
        fmt.Println("Example: go run . friends_german.srt")
        os.Exit(1)
    }

    filename := os.Args[1]

    // Parse SRT file
    lines, err := ParseSRT(filename)
    if err != nil {
        fmt.Printf("Error parsing file: %v\n", err)
        os.Exit(1)
    }

    fmt.Printf("Parsed %d lines of dialogue\n\n", len(lines))

    // Analyze words
    words := AnalyzeWords(lines)

    // Display top 20
    fmt.Println("Top 20 Most Frequent German Words:")
    fmt.Println("===================================")

    limit := 20
    if len(words) < limit {
        limit = len(words)
    }

    for i := 0; i < limit; i++ {
        fmt.Printf("%2d. %-15s (%d occurrences)\n",
            i+1, words[i].Word, words[i].Count)
    }
}
```

#### Write Unit Tests (20-40 min)
- [ ] Test tokenization function
- [ ] Test word frequency counting
- [ ] Test sorting logic

**Code Template:**
```go
package main

import (
    "testing"
)

func TestTokenize(t *testing.T) {
    input := "Das ist sehr gut! Wie geht's?"
    result := tokenize(input)

    expected := []string{"das", "ist", "sehr", "gut", "wie", "gehts"}

    if len(result) != len(expected) {
        t.Errorf("Expected %d words, got %d", len(expected), len(result))
    }
}

func TestAnalyzeWords(t *testing.T) {
    input := []string{
        "das ist gut",
        "das ist sehr gut",
        "das Haus",
    }

    result := AnalyzeWords(input)

    // Check that "das" is most frequent
    if result[0].Word != "das" {
        t.Errorf("Expected 'das' to be most frequent, got '%s'", result[0].Word)
    }

    if result[0].Count != 3 {
        t.Errorf("Expected 'das' count to be 3, got %d", result[0].Count)
    }
}

func TestAnalyzeWordsEmpty(t *testing.T) {
    input := []string{}
    result := AnalyzeWords(input)

    if len(result) != 0 {
        t.Errorf("Expected empty result for empty input")
    }
}
```

- [ ] Run tests: `go test -v`
- [ ] Fix any failing tests
- [ ] Aim for all tests passing

#### Test with Real Data & Debug (40-60 min)
- [ ] Download a German subtitle file from [opensubtitles.org](https://www.opensubtitles.org)
  - Recommended: "Dark", "Friends (German dub)", "Better Call Saul (German)"
- [ ] Run your program: `go run . subtitle_file.srt`
- [ ] Debug common issues:
  - [ ] Encoding problems (UTF-8 vs Latin-1)
  - [ ] Timestamp lines appearing in output
  - [ ] Numbers appearing as words
  - [ ] Empty results
- [ ] Verify output makes sense (common German words like: der, die, das, ist, nicht, etc.)
- [ ] Test with multiple files if time permits

---

## 🎓 Skills You'll Master

✅ Go basics (syntax, types, functions)
✅ File I/O in Go (`os.ReadFile`)
✅ **Maps** for counting (core Go pattern)
✅ Sorting slices with custom comparators
✅ Unicode/German text handling (`strings` package)
✅ CLI argument parsing (`os.Args`)
✅ **Unit testing in Go** (`testing` package)
✅ Debugging real-world text processing issues

---

## 📦 Expected Output

After 3 hours, you should be able to run:

```bash
$ go run . dark_s01e01_german.srt

Parsed 342 lines of dialogue

Top 20 Most Frequent German Words:
===================================
 1. der             (145 occurrences)
 2. die             (132 occurrences)
 3. das             (98 occurrences)
 4. ist             (87 occurrences)
 5. nicht           (76 occurrences)
 6. ich             (65 occurrences)
 7. und             (58 occurrences)
 8. wir             (45 occurrences)
 9. sie             (43 occurrences)
10. ein             (38 occurrences)
...
```

---

## 🚀 Next Steps (After 3 Hours)

Once you have the basic version working, you can extend it week by week:

- **Week 2**: Add PostgreSQL database to store words
- **Week 3**: Integrate German dictionary API for definitions
- **Week 4**: Implement spaced repetition algorithm (SM-2)
- **Week 5**: Add WhatsApp notifications
- **Week 6**: Build CLI with Cobra framework

### Challenges faced:


### Solutions discovered:


### Next improvements to make:


---

**Start Time**: ___________
**End Time**: ___________
**Total Time**: ___________

**Status**: 🟡 In Progress | 🟢 Completed | 🔴 Blocked

---

Good luck! Remember: The goal is a **working, debuggable prototype** - not perfection! 🚀
