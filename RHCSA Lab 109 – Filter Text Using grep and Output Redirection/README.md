# RHCSA Lab 109 – Grep Text Filtering and Output Redirection

## Overview

This lab demonstrates Linux text processing using grep, pattern matching, output redirection, and file content verification in a RHEL 9/10 environment.

## Lab Objectives

- Search for lines containing the string `seismic`.
- Extract matching lines from `/usr/share/dict/words`.
- Save the results to `/root/wordlist`.
- Preserve the original line order and content.
- Verify that the output contains no empty lines.

## Environment

- Red Hat Enterprise Linux 9/10
- Bash Shell
- Root or sudo privileges

## Step 1: Verify the Source File

```bash
ls -l /usr/share/dict/words
```

If the file is missing, identify and install the appropriate dictionary package.

```bash
sudo dnf provides /usr/share/dict/words
sudo dnf install -y words
```

## Step 2: Switch to Root

```bash
sudo -i
```

Root privileges are required to write files inside `/root`.

## Step 3: Search for Matching Lines

```bash
grep 'seismic' /usr/share/dict/words
```

The grep command searches for all lines containing the specified string.

## Step 4: Redirect the Output

```bash
grep 'seismic' /usr/share/dict/words > /root/wordlist
```

### Command Explanation

| Component | Description |
|---|---|
| grep | Searches file contents |
| seismic | Search pattern |
| /usr/share/dict/words | Source file |
| > | Redirects and overwrites output |
| /root/wordlist | Destination file |

## Step 5: Verify the Results

```bash
cat /root/wordlist
ls -l /root/wordlist
wc -l /root/wordlist
```

## Step 6: Check for Empty Lines

```bash
grep -n '^$' /root/wordlist
```

Expected result: No output.

## Step 7: Verify Content Integrity

```bash
grep 'seismic' /usr/share/dict/words | diff - /root/wordlist
echo $?
```

Expected exit code: `0`

This confirms that the filtered source and destination contain identical lines in the same order.

## Skills Demonstrated

- Linux system administration
- Text processing
- Pattern matching
- Regular expressions
- Standard output redirection
- File management
- Data integrity verification
- Root privilege management

## Interview Questions and Answers

### 1. What is grep?

A Linux utility used to search text for matching patterns.

### 2. What is the difference between > and >>?

- `>` overwrites the destination file.
- `>>` appends output to the destination file.

### 3. Is grep case-sensitive?

Yes. Use `grep -i` to ignore case.

### 4. Does grep preserve the original line order?

Yes, when processing a single file normally.

### 5. How do you identify empty lines?

```bash
grep -n '^$' filename
```

### 6. How do you count matching lines?

```bash
grep -c 'seismic' /usr/share/dict/words
```

### 7. What is the difference between grep and find?

grep searches file contents, while find locates files and directories based on filesystem attributes.

## Resume Bullet

- Implemented Linux text filtering and output redirection using grep, regular expressions, and diff to validate file content accuracy, original line order, and data integrity.

## Expected Lab Outcome

The destination file `/root/wordlist` contains only lines matching the string `seismic`, preserving their original content and order without empty lines.

## Author

Farhan Muntasir

## Project Category

RHCSA | Linux Administration | Text Processing | RHEL
