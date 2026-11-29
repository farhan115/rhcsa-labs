# RHCSA Lab — Filter Lines with grep

## Practice question

Find every line in `/etc/testfile` containing the literal text `abcde`. Write the full matching lines to `/tmp/testfile` in their original order.

## 1. Check the input file

```bash
ls -l /etc/testfile
```

If the file exists, skip to Step 3. If it is missing, continue to Step 2. Both paths in this lab are absolute, so you can run the commands from your current directory.

## 2. Create sample input if needed

The first attempt returned `grep: /etc/testfile: No such file or directory`. Changing directories did not help because the source path starts at `/`. On the practice VM, the missing input was created with the following command. Run this block only if `/etc/testfile` is missing.

```bash
sudo tee /etc/testfile > /dev/null <<'EOF_INPUT'
first abcde match
skip this line
second match: abcde
ABCDE is uppercase
EOF_INPUT
```

### How the setup command works

| Part | What it does and why |
|---|---|
| `sudo tee /etc/testfile` | Runs `tee` with elevated privileges so it can write under `/etc`. It creates the file if missing and overwrites its contents if it already exists. It also sends a copy to standard output. |
| `> /dev/null` | Discards the standard-output copy so the terminal stays quiet. The file still gets written. |
| `<<'EOF_INPUT'` | Starts a Bash here-document. Bash supplies the following lines to `tee` as standard input until it reaches the closing marker. Quoting the opening marker keeps the body literal. For example, `$HOME` stays as typed. |
| Closing `EOF_INPUT` | Ends the input. Type it alone on a line without quotes or leading spaces. Bash leaves the marker out of the file. |

If Bash displays a `>` prompt after the first line, it is waiting for the input and closing marker. Press **Enter** after typing the closing marker to run the command.

## 3. Filter and save the matching lines

```bash
grep -F 'abcde' /etc/testfile > /tmp/testfile
```

| Part | What it does and why |
|---|---|
| `grep` | Scans the source in order and prints each matching line in full. Repeated matching lines are kept. |
| `-F 'abcde'` | Treats the search term as literal text. It can appear anywhere on the line, and matching is case-sensitive by default. |
| `/etc/testfile` | Specifies the input file. The leading slash makes this an absolute path, so the current directory does not affect the search. |
| `> /tmp/testfile` | Tells the shell to create or truncate the destination and send matching output there. |

## 4. Verify the saved result

```bash
cat /tmp/testfile
```

The final terminal output showed these two lines in the same order as the source:

```text
first abcde match
second match: abcde
```

The unrelated line and the uppercase `ABCDE` line were excluded.

## Practice Q&A

**Why can I use one command without a loop?**  
`grep` reads the file and prints whole matching lines in source order. A loop is unnecessary for this task.

**Why use `>` instead of `>>`?**  
`>` rebuilds the destination on each run. `>>` appends, so rerunning the command can duplicate results.

**Could the output file exist even if the source was missing?**  
Yes. The shell opens the output file before `grep` starts, so a failed search can leave an empty destination.

**How would I match uppercase and lowercase variants?**  
Add `-i`. This exercise uses case-sensitive matching and therefore skips `ABCDE`.

**What does the grep exit status mean?**  
`0` means at least one match, `1` means no matches, and `2` indicates an error.
