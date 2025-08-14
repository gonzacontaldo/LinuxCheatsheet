# 🐧 Linux Commands Cheatsheet

## 📂 File Permissions & Ownership
| Command | Description | Common Options |
|---------|-------------|----------------|
| **chmod** | Change file permissions | `u+x` add execute, `755` numeric, `g-w` remove group write |
| **chown** | Change owner/group | `user:group` change both, `-R` recursive |
| **chgrp** | Change group ownership | `group file`, `-R` recursive |

---

## 📄 Viewing & Editing Files
| Command | Description | Common Options |
|---------|-------------|----------------|
| **echo** | Print text | `-n` no newline |
| **cat** | View/concatenate files | `-n` number lines |
| **more / less** | View with paging | `/` search inside |
| **head** | Show first lines | `-n N` number of lines |
| **tail** | Show last lines | `-n N`, `-f` follow |
| **touch** | Create empty file / update timestamp | — |

---

## 📂 Navigation & Directories
| Command | Description | Common Options |
|---------|-------------|----------------|
| **cd** | Change directory | `..` up one, `~` home |
| **pwd** | Show working directory | `-P` physical path |
| **ls** | List files | `-l` long, `-a` all, `-h` human-readable, `-R` recursive, `-S` size sort, `-t` time sort, `-r` reverse |
| **mkdir** | Make directory | `-p` create parents |

---

## 📦 File Management
| Command | Description | Common Options |
|---------|-------------|----------------|
| **cp** | Copy files/directories | `-v` verbose, `-i` confirm overwrite, `-n` no overwrite, `-r` recursive |
| **mv** | Move/rename files | `-v` verbose, `-i` confirm, `-n` no overwrite |
| **rm** | Remove files/directories | `-r` recursive, `-f` force |

---

## 📦 Compression & Archiving
| Command | Description | Common Options |
|---------|-------------|----------------|
| **gzip / gunzip** | Compress/decompress | `-l` list info, `-d` decompress |
| **bzip2 / bunzip2** | Compress/decompress | `-d` decompress |
| **xz / unxz** | Compress/decompress | `-d` decompress |
| **zip / unzip** | Zip archive | `-r` recursive, `-l` list contents |
| **tar** | Archive files | `-c` create, `-x` extract, `-t` list, `-v` verbose, `-f` file, `-z` gzip, `-j` bzip |

---

## 🔍 Searching & Finding
| Command | Description | Common Options |
|---------|-------------|----------------|
| **grep** | Search text | `-c` count, `-n` line numbers, `-v` invert match, `-i` ignore case, `-w` whole word, `-E` extended regex |
| **whereis** | Locate command | — |
| **locate** | Find files | `-c` count, `-b` filename only |
| **find** | Search in directories | `-name` by name, `-type` type |

---

## 🖥 System Info
| Command | Description | Common Options |
|---------|-------------|----------------|
| **arch / lscpu** | CPU architecture/info | — |
| **free** | Memory info | `-m` MB, `-g` GB |
| **lspci** | PCI devices | — |
| **lsusb** | USB devices | — |

---

## 🛠 Disk & Partitions
| Command | Description | Common Options |
|---------|-------------|----------------|
| **fdisk** | MBR partition tool | `-l` list partitions |
| **gdisk** | GPT partition tool | — |
| **gparted** | GUI partition tool | — |

---

## 📡 Networking
| Command | Description | Common Options |
|---------|-------------|----------------|
| **ifconfig / ip addr** | Show network config | — |
| **ping** | Test connectivity | `-c N` number of packets |
| **netstat** | Network statistics | `-i` interfaces, `-r` routes, `-tln` TCP listen |
| **ss** | Socket statistics | `-s` summary |
| **dig** | DNS lookup | — |
| **host** | Host/DNS info | `-t CNAME` |
| **ssh** | Remote login | — |

---

## 👥 Users & Groups
| Command | Description | Common Options |
|---------|-------------|----------------|
| **useradd** | Add user | `-m` home dir, `-s` shell, `-g` group, `-G` supp groups, `-d` home path, `-e` expire date |
| **passwd** | Change password | — |
| **usermod** | Modify user | `-c` comment, `-d` home, `-e` expire, `-g` group, `-G` supp groups, `-a` append, `-l` rename, `-L` lock, `-U` unlock, `-s` shell |
| **userdel** | Delete user | `-r` remove home dir |
| **groupadd** | Add group | `-g` GID, `-r` system group |
| **groupmod** | Modify group | `-n` rename, `-g` change ID |
| **groupdel** | Delete group | — |
| **id** | Show UID/GID info | — |
| **who** | Show logged users | `-b` boot time, `-r` runlevel |

---

## 📜 Processes
| Command | Description | Common Options |
|---------|-------------|----------------|
| **ps** | Show processes | `-aux` all, `--forest` tree, `-ef` full format |
| **pstree** | Tree view of processes | — |
| **top / htop** | Process monitor | — |

---

## 🗂 Miscellaneous
| Command | Description | Common Options |
|---------|-------------|----------------|
| **mount / umount** | Mount/unmount filesystem | — |
| **dmesg** | Kernel messages | — |
| **history** | Show command history | `!N` execute Nth command |
| **cal** | Calendar | — |
| **env** | Show environment variables | — |
| **export** | Set env variable | `export VAR=value` |
| **unset** | Remove env variable | — |
| **type** | Show command type | — |
| **alias** | Create shortcut | `alias name='command'` |
| **read** | Read user input | — |
