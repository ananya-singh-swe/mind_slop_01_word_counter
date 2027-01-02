# Word Counter
Table of contents:
- [Brain-Slop word-counter]
- [Application Version 1 — Basic word counter] 

## What am I actually building here?
Well, a word counter ofc. How else will I check if I am overexplaining... AGAIN??
So I want the program to be able to:
- Take a file as input
- Count number of words in the file, now what constitutes a word? Surrounded by whitespaces: space/newlines/tabs, or punctuation marks, starting word of a file will only have that after word ends.
Output total word count.
- As always handle invalid input like uninvited comments of your aunt who claims to be just looking out for you like she would for her own child. So handle invalid aunts... i mean files.

## Being problematic :)
Role-playing the problematic client who finds problems for every solution, because I love being a problem, for once nothing to fix from my side, am I right?
"Ananya, you mentioned punctuation marks, what happens with Don't, well-known, 3.14, how many words is each of those?"
I don't know ughh. Don't looks like 1 word but is 2- do not. well known has to be 2 come on, are numbers words? I would count it as 1 but the computer is stupid. So what are the rules really? I remember shell cmd wc, I will look at its rules in terminal for guidance.

## "man" of the hour: wc
So it chose the simple route: word is sequence of chars delimited by whitespace or beginning of input or end of the input.
I want a more complicated, a better wc than the one designed in shell to satisfy my godly ego but let me first implement the basic wc. Don't worry ego satisfaction will always stay a priority in my life, we'll try do that in version 2, might fail idk yet.

## Application Version 1 — Basic word counter
- Match the behaviour of wc -w.
- Handle file input and errors.
- Test against the actual Linux command.
### Thought Process
1. It needs a function that can read file from input char by char in a loop until EOF
2. We keep a counter. Each word is defined as set of non-whitespace chars. We keep 2 boolean flag prevCharIsWS, currCharIsWS. Whenever prevCharIsWS = true && currCharIsWS is false, we increase counter by 1. For all other states, the counter remains same. ! Need to take care of first word, I will intialize prevCharIsWS = true by default to prevent that, and currCharIsWS = false (although this doesn't matter).
3. Output the counter

### Answering algorithm and design choice questions
#### Q1. Explain what have I designed in 1 sentence?
A state-based algorithm to count words based on prev and curr char.

#### Q2. What strategies we have for implementing the word counter?
Jump to: [What strategies we have?]

##### Resources:
[Go by Example: Reading Files](https://gobyexample.com/reading-files)

##### Studying options to read file: 
1. To open a file:
- **os.Open(): (string) -> (*os.File, error)**: opens the file and returns a pointer to a file object.
- **file.Close(): () -> error**: releases the open file resources.
*! Resource leak*: The OS limits how many file descriptors a process can have open. Failing to close files can cause a "too many open files" error even if RAM is available.

2. To read a file:
- **os.ReadFile(): (string) -> ([]byte, error)**: opens the file, reads its entire contents into memory, and closes it.
- **file.Read(): ([]byte) -> (int, error)**: reads bytes into a supplied buffer and returns the number of bytes read.
- **file.Seek(): (int64, int) -> (int64, error)**: changes the current position in the file.
- **bufio.NewReader(): (io.Reader) -> *bufio.Reader**: creates a buffered reader. Reads chunks of data into memory (default buffer size: 4096 B) that can be consumed in smaller portions, reducing underlying read operations and keeping memory consumption limited even for large files.
- **bufio.NewScanner(): (io.Reader) -> *bufio.Scanner**: creates a scanner that reads a buffered input stream and divides it into meaningful chunks called tokens using a tokenization rule, such as ScanWords or ScanLines.

Note: io.Reader is an interface representing a source of readable bytes. An *os.File implements this interface.

##### What strategies we have? 
1. Whole-File Reader: **os.ReadFile()**
    Pros: simple, automatic opening and closing with full access to file contents. (Good for small files, worry free)
    Cons: reads whole file at once, memory consumption grows with file size. (Bad for big files)

2. Manual Reader: **os.Open() + file.Read()**
   Pros: full control over buffer size and reading behaviour. (most freedom)
   Cons: manual buffer management, error detection, word detection, file closing. (space for most errors)

3. Buffered Reader: **os.Open() + bufio.NewReader()**
    Pros: efficient buffer reading, automatic buffer management, flexible character processing. (medium freedom)
    Cons: requires manual words detection and file closing. (medium space for errors)

4. Scanner: **os.Open() + bufio.NewScanner()**
    Pros: simple implementation, build-in tokenization rules, automatic buffer management, supports custom tokenization through SplitFunc. (lowest flexibility)
    Cons: default maximum token size of 64KiB, less control over reading. (low space for errors)

##### Decision for Version 1 - Basic Word Counter

