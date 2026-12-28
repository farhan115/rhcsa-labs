# RHCSA Lab 94 - Grep Pattern Matching and Output Redirection

## Lab Overview

This lab demonstrates how to download a file from a remote
FTP server, search for lines containing specific characters
using grep, and redirect the matching results into a file
while preserving the original line order.

## Lab Requirements

- Download testfile from the remote FTP server.
- Find all lines containing any character from [abcde].
- Redirect matching lines to /mnt/answer.
- Preserve the original order of matching lines.
- Verify the output file.

## Environment

- Operating System: RHEL 9/10
- Tools: wget, grep, tee
- Protocol: FTP
- Source File: /tmp/testfile
- Destination File: /mnt/answer
- Pattern: [abcde]

## Step 1: Install wget

```bash
sudo dnf install -y wget
```

The wget utility downloads files from remote servers
using protocols such as HTTP, HTTPS, and FTP.

## Step 2: Download the Source File

```bash
wget ftp://instructor.example.com/pub/testfile \
-O /tmp/testfile
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| wget | Downloads a remote file |
| ftp:// | Uses the FTP protocol |
| -O | Specifies the output filename |
| /tmp/testfile | Local destination file |

## Step 3: Create a Practice File (Optional)

If the instructor server is unavailable, create a sample
file for practicing the grep command.

```bash
cat > /tmp/testfile <<'EOF'
apple
Linux
banana
ROOT
cloud
12345
dog
XYZ
enterprise
network
SYSTEM
EOF
```

This creates a sample file containing matching and
non-matching lines.

## Step 4: Verify the Source File

```bash
ls -l /tmp/testfile
cat /tmp/testfile
```

The cat command displays the original file content.

## Step 5: Understand the Regular Expression

The pattern [abcde] is a regular expression character class.

It matches any one of the following characters:

- a
- b
- c
- d
- e

A line containing at least one of these lowercase
characters will be selected.

The pattern does not require all five characters to
appear together.

## Step 6: Search for Matching Lines

```bash
grep '[abcde]' /tmp/testfile
```

Expected output for the sample file:

```text
apple
banana
cloud
dog
enterprise
network
```

Grep preserves the original order of matching lines.

No sort command is required.

## Step 7: Redirect Output to the Answer File

```bash
sudo mkdir -p /mnt

grep '[abcde]' /tmp/testfile | sudo tee /mnt/answer
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| grep | Searches for matching patterns |
| '[abcde]' | Matches any specified character |
| /tmp/testfile | Source file |
| Pipe | Passes output to another command |
| sudo tee | Writes output with root privileges |
| /mnt/answer | Destination file |

Alternatively, when logged in as root:

```bash
grep '[abcde]' /tmp/testfile > /mnt/answer
```

The > operator redirects standard output into a file
and overwrites its previous contents.

## Step 8: Verify the Answer File

```bash
cat /mnt/answer
ls -l /mnt/answer
wc -l /mnt/answer
```

Expected line count for the sample file:

```text
6 /mnt/answer
```

## Step 9: Verify Matching Lines and Original Order

```bash
grep -n '[abcde]' /tmp/testfile
```

Expected output:

```text
1:apple
3:banana
5:cloud
7:dog
9:enterprise
10:network
```

The -n option displays original line numbers.

Verify that the answer file exactly matches the expected
filtered output:

```bash
grep '[abcde]' /tmp/testfile | diff - /mnt/answer
echo $?
```

Expected exit code:

```text
0
```

An exit code of 0 indicates that the compared contents
are identical.

## Important Grep Commands

| Command | Purpose |
|---------|---------|
| grep '[abcde]' file | Match any specified character |
| grep 'abcde' file | Match the sequence abcde |
| grep -F '[abcde]' file | Match the literal text [abcde] |
| grep -i '[abcde]' file | Case-insensitive matching |
| grep -v '[abcde]' file | Display non-matching lines |
| grep -n '[abcde]' file | Display original line numbers |
| grep -c '[abcde]' file | Count matching lines |
| grep -w 'apple' file | Match a complete word |

## Output Redirection

| Operator | Purpose |
|----------|---------|
| > | Overwrite a destination file |
| >> | Append output to a file |
| Pipe | Pass output to another command |
| 2> | Redirect standard error |
| tee | Display and write output |
| tee -a | Display and append output |

## Troubleshooting

### Check whether wget is installed

```bash
rpm -q wget
```

### Check DNS resolution

```bash
getent hosts instructor.example.com
```

### Check whether the source file exists

```bash
ls -l /tmp/testfile
```

### Check destination permissions

```bash
ls -ld /mnt
ls -l /mnt/answer
```

### Check matching line count

```bash
grep -c '[abcde]' /tmp/testfile
```

## RHCSA Exam Quick Answer

```bash
wget ftp://instructor.example.com/pub/testfile \
-O /tmp/testfile

sudo mkdir -p /mnt

grep '[abcde]' /tmp/testfile | sudo tee /mnt/answer

cat /mnt/answer
```

## Interview Questions and Answers

### Q1. What is grep?

Grep is a Linux command-line utility used to search
files and command output for matching text patterns.

### Q2. What does [abcde] mean?

It is a regular expression character class that matches
any single character from a, b, c, d, or e.

### Q3. Why should the grep pattern be quoted?

Quoting prevents the shell from interpreting the
brackets as a filename expansion pattern.

### Q4. What is the difference between > and >>?

The > operator overwrites a file, while >> appends
output to an existing file.

### Q5. Does grep change the original line order?

No. Grep normally displays matching lines in their
original input order.

### Q6. How do you perform a case-insensitive search?

```bash
grep -i '[abcde]' /tmp/testfile
```

### Q7. How do you count matching lines?

```bash
grep -c '[abcde]' /tmp/testfile
```

### Q8. How do you display non-matching lines?

```bash
grep -v '[abcde]' /tmp/testfile
```

### Q9. Why use sudo tee instead of sudo grep with >?

Shell redirection is performed by the current shell.
Using sudo grep does not elevate the shell's redirection
permissions. Using sudo tee allows writing to a
root-owned destination.

### Q10. What are the grep exit codes?

- 0: At least one matching line was found.
- 1: No matching lines were found.
- 2: An error occurred in GNU grep.

## Skills Demonstrated

- Linux command-line administration
- FTP file downloading
- Regular expressions
- Character class pattern matching
- Text processing
- Standard output redirection
- Linux file permissions
- Command pipelines
- File content verification

## Resume Bullet Point

- Implemented Linux text-processing workflows across
  9 configuration and validation steps using grep,
  regular expressions, FTP file retrieval, command
  pipelines, and output redirection while preserving
  original data ordering.

## Conclusion

This lab provides practical experience in Linux text
processing, regular expressions, remote file retrieval,
and command-line automation for system administration.

## Author

Farhan Muntasir
