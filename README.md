# LinuxCheatsheet
# 🐧 Linux Commands Cheatsheet

| Command | Description | Common Options |
|---------|-------------|----------------|
| **chmod** | Change file permissions | `u+x` (add execute), `755` (numeric), `g-w` (remove group write) |
| **chown** | Change file owner/group | `chown user file`, `chown user:group file`, `-R` recursive |
| **chgrp** | Change group ownership | `chgrp group file`, `-R` recursive |
| **echo** | Display text | `-n` (no newline) |
| **cat** | View/concatenate files | `-n` (number lines) |
| **more / less** | View file (scroll) | `/` search inside |
| **head** | Show first lines | `-n N` |
| **tail** | Show last lines | `-n N`, `-f` follow |
| **touch** | Create empty file/update timestamp | — |
| **cd** | Change directory | `cd ~` (home), `cd ..` (up one) |
| **pwd** | Show current dir | `-P` (physical path) |
| **ls** | List files | `-l` long, `-a` all, `-h` human-readable, `-R` recursive, `-S` sort by size, `-t` by time, `-r` reverse |
| **cp** | Copy files | `-v` verbose, `-i` confirm overwrite, `-n` no overwrite, `-r` recursive |
| **mv** | Move/rename | `-v` verbose, `-i` confirm, `-n` no overwrite |
| **rm** | Remove files | `-r` recursive, `-f` force |
| **mkdir** | Make directory | `-p` parents |
| **gzip / gunzip** | Compress/decompress | `-l` list info, `-d` decompress |
| **bzip2 / bunzip2** | Compress/decompress | `-d` decompress |
| **xz / unxz** | Compress/decompress | `-d` decompress |
| **zip / unzip** | Zip archive | `-r` recursive, `-l` list contents |
| **tar** | Archive files | `-c` create, `-x` extract, `-t` list, `-v` verbose, `-f` file, `-z` gzip, `-j` bzip |
| **grep** | Search text | `-c` count, `-n` line numbers, `-v` invert match, `-i` ignore case, `-w` whole word, `-E` extended regex |
| **history** | Command history | `!N` run Nth command |
| **cal** | Calendar | — |
| **env** | Show env variables | — |
| **export** | Set env variable | `export VAR=value` |
| **unset** | Remove env variable | — |
| **type** | Show command type | — |
| **which** | Locate command path | — |
| **alias** | Create shortcut | `alias name='command'` |
| **whereis** | Locate command | — |
| **locate** | Find file | `-c` count, `-b` filename only |
| **info** | Show command info | — |
| **wc** | Word count | `-l` lines, `-w` words |
| **cut** | Extract text columns | `-d` delimiter, `-c` chars, `-f` fields |
| **read** | Get user input | — |
| **arch / lscpu** | CPU info | — |
| **free** | RAM info | `-m` MB, `-g` GB |
| **lspci** | PCI devices | — |
| **lsusb** | USB devices | — |
| **fdisk / gdisk** | Partition tool | — |
| **top / htop** | Process monitor | — |
| **mount / umount** | Mount/Unmount FS | — |
| **pstree** | Process tree | — |
| **ps** | Show processes | `-aux`, `--forest`, `-ef` |
| **dmesg** | Kernel messages | — |
| **ifconfig / ip addr** | Network info | — |
| **ping** | Test connection | `-c N` packets |
| **netstat** | Network stats | `-i` interfaces, `-r` routes, `-tln` TCP listen |
| **ss** | Socket stats | `-s` summary |
| **dig** | DNS lookup | — |
| **host** | DNS/IP info | `-t CNAME` |
| **ssh** | Remote login | — |
| **su** | Switch user | `su -` root |
| **getent** | Query databases | — |
| **id** | User ID info | — |
| **who** | Logged-in users | `-b` boot time, `-r` runlevel |
| **systemctl get-default** | Default target | — |
| **last** | Login history | — |
| **groupadd** | Create group | `-g GID`, `-r` system group |
| **groupmod** | Modify group | `-n` rename, `-g` change ID |
| **groupdel** | Delete group | — |
| **useradd** | Add user | `-m` home dir, `-g` group, `-G` supp groups, `-s` shell, `-d` home path |
| **passwd** | Change password | — |
| **usermod** | Modify user | `-c` comment, `-d` home, `-e` expire, `-g` group, `-G` supp groups, `-a` append, `-l` rename, `-L` lock, `-U` unlock, `-s` shell |
| **userdel** | Delete user | `-r` remove home dir |
| **newgrp** | Switch group | — |
