
| Left column | Right column |
|-------------|--------------|
| pwd | Mostrar en qué directorio estás |
| ls -lah | Ver archivos y carpetas, incluidos los ocultos. |
|mkdir carpeta |Crear carpeta      |
|rmdir carpeta | Eliminar carpeta vacía |
|rm -r carpeta         |       Eliminar carpeta                        |
|  find / -name archivo       |                 Buscar archivo              |
|         |                               |
|         |                               |
|         |                               |
|         |                               |
|         |                               |



# 🐧 Ubuntu Server – File & Directory Management

> A practical Linux command-line guide for managing files and directories in Ubuntu Server.
>
> **Level:** Beginner → Intermediate  
> **OS:** Ubuntu Server / Linux  
> **Shell:** Bash

---

## 📑 Table of Contents

1. [Understanding Linux Paths](#1-understanding-linux-paths)
2. [Navigating Directories](#2-navigating-directories)
3. [Listing Files and Directories](#3-listing-files-and-directories)
4. [Creating Directories](#4-creating-directories)
5. [Creating Files](#5-creating-files)
6. [Copying Files and Directories](#6-copying-files-and-directories)
7. [Moving and Renaming Files](#7-moving-and-renaming-files)
8. [Deleting Files and Directories](#8-deleting-files-and-directories)
9. [Reading and Editing Files](#9-reading-and-editing-files)
10. [Finding Files and Directories](#10-finding-files-and-directories)
11. [Wildcards and Multiple Files](#11-wildcards-and-multiple-files)
12. [Practical Exercises](#12-practical-exercises)

---

## 1. Understanding Linux Paths

Linux uses two types of paths:

### Absolute Path

An absolute path starts from the root directory `/`.

Example:

```bash
/home/abdul/Documents/notes.txt
```

This means:

- `/` → Root directory.
- `home` → Home directory.
- `abdul` → User directory.
- `Documents` → Documents folder.
- `notes.txt` → File name.

### Relative Path

A relative path starts from your current directory.

Example:

```bash
Documents/notes.txt
```

If your current directory is `/home/abdul`, this refers to:

```bash
/home/abdul/Documents/notes.txt
```

### Important Path Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `~` | Current user's home directory |
| `.` | Current directory |
| `..` | Parent directory |

---

## 2. Navigating Directories

### `pwd` – Print Working Directory

Shows your current location.

```bash
pwd
```

Example output:

```text
/home/abdul
```

### `cd` – Change Directory

Enter a directory:

```bash
cd /home/abdul/Documents
```

Go back one directory:

```bash
cd ..
```

Go to your home directory:

```bash
cd ~
```

Go directly to root:

```bash
cd /
```

Return to the previous directory:

```bash
cd -
```

---

## 3. Listing Files and Directories

### `ls` – List Directory Contents

List files:

```bash
ls
```

Show detailed information:

```bash
ls -l
```

Show hidden files:

```bash
ls -a
```

Show file sizes in a readable format:

```bash
ls -lh
```

Combine all options:

```bash
ls -lah
```

List the contents of a specific directory:

```bash
ls -lah /home/abdul/Documents
```

List directories recursively:

```bash
ls -R /home/abdul
```

---

## 4. Creating Directories

### `mkdir` – Make Directory

Create a directory:

```bash
mkdir /home/abdul/Documents/projects
```

Create multiple directories:

```bash
mkdir /home/abdul/Documents /home/abdul/Downloads
```

Create nested directories:

```bash
mkdir -p /home/abdul/projects/web/html/css
```

The `-p` option creates parent directories automatically.

---

## 5. Creating Files

### `touch` – Create an Empty File

```bash
touch /home/abdul/Documents/notes.txt
```

Create multiple files:

```bash
touch /home/abdul/Documents/file1.txt \
      /home/abdul/Documents/file2.txt \
      /home/abdul/Documents/file3.txt
```

Create a file inside your current directory:

```bash
touch example.txt
```

---

## 6. Copying Files and Directories

### `cp` – Copy Files

The syntax is:

```bash
cp SOURCE DESTINATION
```

### Example 1: Copy a file to another directory

```bash
cp /home/abdul/notes.txt /home/abdul/Documents/
```

This copies `notes.txt` into the Documents folder.

### Example 2: Copy and rename a file

```bash
cp /home/abdul/notes.txt /home/abdul/Documents/backup_notes.txt
```

The original file remains unchanged.

### Example 3: Copy a file using relative paths

If you are inside `/home/abdul`:

```bash
cp notes.txt Documents/
```

### Example 4: Copy an entire directory

```bash
cp -r /home/abdul/Documents /home/abdul/Documents_backup
```

The `-r` option copies directories recursively, including their contents.

### Example 5: Preserve permissions and timestamps

```bash
cp -a /home/abdul/Documents /home/abdul/backup/
```

The `-a` option preserves file attributes as much as possible.

### Example 6: Ask before overwriting files

```bash
cp -i notes.txt /home/abdul/Documents/
```

The `-i` option asks for confirmation before overwriting an existing file.

---

## 7. Moving and Renaming Files

### `mv` – Move Files and Directories

The syntax is:

```bash
mv SOURCE DESTINATION
```

### Example 1: Move a file to Documents

```bash
mv /home/abdul/notes.txt /home/abdul/Documents/
```

The file is moved, not copied.

### Example 2: Move and rename a file

```bash
mv /home/abdul/notes.txt /home/abdul/Documents/server_notes.txt
```

The file is moved and renamed simultaneously.

### Example 3: Rename a file in the same directory

```bash
mv /home/abdul/old_name.txt /home/abdul/new_name.txt
```

### Example 4: Move a directory

```bash
mv /home/abdul/projects /home/abdul/Documents/
```

### Example 5: Move multiple files

```bash
mv /home/abdul/file1.txt \
   /home/abdul/file2.txt \
   /home/abdul/file3.txt \
   /home/abdul/Documents/
```

### Example 6: Prevent accidental overwriting

```bash
mv -i file.txt /home/abdul/Documents/
```

The `-i` option asks before overwriting an existing destination file.

---

## 8. Deleting Files and Directories

### `rm` – Remove Files

Delete a file:

```bash
rm /home/abdul/notes.txt
```

Delete multiple files:

```bash
rm file1.txt file2.txt file3.txt
```

Ask before deleting:

```bash
rm -i notes.txt
```

### Delete Directories

Delete an empty directory:

```bash
rmdir /home/abdul/empty_folder
```

Delete a directory and all its contents:

```bash
rm -r /home/abdul/Documents/old_projects
```

**⚠️ WARNING:** Be extremely careful with `rm -rf`. It can permanently delete files and directories without asking for confirmation.

Always check the path before executing deletion commands.

---

## 9. Reading and Editing Files

### `cat` – Display File Contents

```bash
cat /home/abdul/Documents/notes.txt
```

### `less` – Read Large Files

```bash
less /var/log/syslog
```

Useful keys:

- `Space` → Next page.
- `b` → Previous page.
- `/text` → Search for text.
- `q` → Exit.

### `head` – Show First Lines

```bash
head /home/abdul/Documents/notes.txt
```

Show the first 20 lines:

```bash
head -n 20 notes.txt
```

### `tail` – Show Last Lines

```bash
tail -n 20 notes.txt
```

Monitor a log file in real time:

```bash
tail -f /var/log/syslog
```

### `nano` – Edit Files

```bash
nano /home/abdul/Documents/notes.txt
```

Useful shortcuts:

| Shortcut | Action |
|---|---|
| `Ctrl + O` | Save |
| `Ctrl + X` | Exit |
| `Ctrl + W` | Search |
| `Ctrl + K` | Cut line |
| `Ctrl + U` | Paste line |

### Write Text Directly into a File

Overwrite existing content:

```bash
echo "Hello Ubuntu Server" > notes.txt
```

Append new content:

```bash
echo "Learning Linux commands" >> notes.txt
```

**Important:**

- `>` overwrites the existing content.
- `>>` adds content to the end of the file.

---

## 10. Finding Files and Directories

### `find` – Search by Name

Find a specific file:

```bash
find /home/abdul -name "notes.txt"
```

Find all `.txt` files:

```bash
find /home/abdul -name "*.txt"
```

Find directories:

```bash
find /home/abdul -type d -name "Documents"
```

Find files larger than 100 MB:

```bash
find /home/abdul -type f -size +100M
```

Find files modified in the last 24 hours:

```bash
find /home/abdul -type f -mtime -1
```

Ignore case when searching:

```bash
find /home/abdul -iname "NOTES.TXT"
```

---

## 11. Wildcards and Multiple Files

Wildcards allow you to work with multiple files at once.

| Wildcard | Meaning |
|---|---|
| `*` | Matches any number of characters |
| `?` | Matches exactly one character |
| `[abc]` | Matches one of the listed characters |

### Examples

List all text files:

```bash
ls *.txt
```

Copy all PDF files:

```bash
cp *.pdf /home/abdul/Documents/
```

Move all JPG images:

```bash
mv *.jpg /home/abdul/Pictures/
```

Delete all temporary files ending in `.tmp`:

```bash
rm *.tmp
```

Find files beginning with `server`:

```bash
find /home/abdul -name "server*"
```

---

## 12. Practical Exercises

### Exercise 1: Create a Directory Structure

Create this structure:

```text
/home/abdul/
│
├── Documents/
│   ├── notes.txt
│   └── projects/
│
├── Backups/
│
└── Downloads/
```

Commands:

```bash
mkdir -p /home/abdul/Documents/projects
mkdir -p /home/abdul/Backups
mkdir -p /home/abdul/Downloads

touch /home/abdul/Documents/notes.txt
```

### Exercise 2: Copy Files

Copy `notes.txt` into the Backups directory:

```bash
cp /home/abdul/Documents/notes.txt /home/abdul/Backups/
```

### Exercise 3: Rename Files

Rename `notes.txt` to `linux_notes.txt`:

```bash
mv /home/abdul/Documents/notes.txt \
   /home/abdul/Documents/linux_notes.txt
```

### Exercise 4: Move Files

Move `linux_notes.txt` into Downloads:

```bash
mv /home/abdul/Documents/linux_notes.txt \
   /home/abdul/Downloads/
```

### Exercise 5: Verify the Structure

```bash
ls -lahR /home/abdul
```

---

## 📌 Quick Command Reference

| Command | Description |
|---|---|
| `pwd` | Show current directory |
| `ls -lah` | List all files with details |
| `cd` | Change directory |
| `mkdir -p` | Create nested directories |
| `touch` | Create empty files |
| `cp` | Copy files |
| `cp -r` | Copy directories recursively |
| `cp -a` | Copy while preserving attributes |
| `mv` | Move or rename files |
| `rm` | Delete files |
| `rm -r` | Delete directories recursively |
| `rmdir` | Delete empty directories |
| `cat` | Display file contents |
| `less` | Read files page by page |
| `nano` | Edit text files |
| `head` | Display first lines |
| `tail` | Display last lines |
| `find` | Search files and directories |

---

## 💡 Useful Tips

1. Use absolute paths when working with important server files.
2. Use `ls -lah` before moving or deleting files.
3. Use `cp -a` when creating backups of directories.
4. Use `mv -i` and `cp -i` to prevent accidental overwrites.
5. Be careful when using `sudo`, especially with file deletion.
6. Remember that Linux is case-sensitive: `Documents` and `documents` are different directories.

---

**Author:** Abdul  
**Topic:** Ubuntu Server / Linux Administration  
**Category:** File System Management

Examples
1. Force delete a folder:
rm -rf /home/abdul/Documents/old_folder


2. Force delete a file:
rm -f /home/abdul/notes.txt


3. Delete multiple folders:
rm -rf folder1 folder2 folder3


4. Delete everything inside a folder but keep the folder:
rm -rf /home/abdul/Documents/*


5. Delete hidden and regular contents too:
rm -rf /home/abdul/Documents/{*,.[!.]*,..?*}





