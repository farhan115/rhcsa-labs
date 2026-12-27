# RHCSA Lab 38 - Search and Extract Strings Using grep

## Overview

This hands-on lab demonstrates Linux text
processing, string searching, pattern matching,
output redirection, and file content verification
on Red Hat Enterprise Linux.

## Objectives

- Search for the string seismic.
- Extract all matching lines.
- Preserve original line order.
- Preserve original file content.
- Save results to /root/lines.txt.
- Verify output accuracy.

## Environment

- Operating System: RHEL 9/10
- Source File: /usr/share/dict/words
- Search String: seismic
- Destination: /root/lines.txt

## Step 1 - Obtain Root Access

```bash
sudo -i
```

## Step 2 - Verify Source File

```bash
ls -l /usr/share/dict/words
```

If the dictionary file is unavailable, try:

```bash
dnf install -y words
```

## Step 3 - Search for Matching Lines

```bash
grep seismic /usr/share/dict/words
```

## Step 4 - Save Matching Lines

```bash
grep seismic /usr/share/dict/words > /root/lines.txt
```

## Step 5 - Verify Results

```bash
cat /root/lines.txt
ls -l /root/lines.txt
wc -l /root/lines.txt
grep -c seismic /usr/share/dict/words
```

## Step 6 - Check for Blank Lines

```bash
grep -n '^$' /root/lines.txt
```

Expected result: no output.

## Step 7 - Verify Content Accuracy

```bash
grep seismic /usr/share/dict/words | diff - /root/lines.txt
echo $?
```

Expected exit status: 0.

## Command Explanations

- grep: Searches text for matching patterns.
- seismic: String to search for.
- >: Redirects and overwrites output.
- cat: Displays file contents.
- wc -l: Counts lines.
- grep -c: Counts matching lines.
- diff: Compares file contents.
- echo $?: Displays the previous exit status.

## Expected Results

- All matching lines are extracted.
- Original line order is preserved.
- Original content remains unchanged.
- No blank lines are introduced.
- Output is saved to /root/lines.txt.

## Real-World Applications

- Linux log analysis
- Security event investigations
- Authentication log filtering
- Configuration file auditing
- System troubleshooting
- Text processing automation

## Skills Practiced

- Linux command-line administration
- String searching
- Regular expressions
- Standard output redirection
- File content verification
- RHCSA EX200 preparation

## Author

Farhan Muntasir
