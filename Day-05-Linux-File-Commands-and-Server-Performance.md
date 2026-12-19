# DAY 05 – FILE COMMANDS & SERVER PERFORMANCE

## 1. File Commands

| Command | Purpose |
|---|---|
| `mkdir folder1` | Create a directory |
| `touch file1` | Create a file |
| `ls` | List files and directories |
| `cat file1` | Display file content |
| `cat >> file1` | Add content to a file |
| `Ctrl + D` | Finish input and exit |
| `cp file1 file2` | Copy file1 to file2 |
| `mv file1 file2` | Rename or move a file |
| `rm file1` | Remove a file |
| `rm -f file1` | Forcefully remove a file |
| `touch file{1..100}` | Create 100 files |
| `cat file1 >> file2` | Append file1 content to file2 |

## 2. File Content Commands

| Command | Purpose |
|---|---|
| `head file1` | First 10 lines |
| `head -5 file1` | First 5 lines |
| `head -15 file1` | First 15 lines |
| `tail file1` | Last 10 lines |
| `tail -5 file1` | Last 5 lines |
| `tail -15 file1` | Last 15 lines |
| `sed -n '5,15p' file1` | Display lines 5 to 15 |
| `wc file1` | Count lines, words and bytes |

## 3. Server Performance Commands

| Command | Purpose |
|---|---|
| `top` | Check server performance |
| `htop` | Interactive server monitoring |
| `yum install htop -y` | Install htop on supported systems |

## 4. Important Definitions

- **mkdir:** Creates a new directory.
- **File Commands:** Used to create, view, copy, rename and delete files.
- **Server Performance:** Measures CPU, RAM, disk and network usage.
- **top:** Displays real-time system performance.
- **htop:** Provides interactive process monitoring.
- **head:** Displays the beginning of a file.
- **tail:** Displays the end of a file.
- **sed:** Stream Editor, used to filter and transform text.
- **wc:** Word Count, used to count lines, words and bytes.

**End of Day 05**
