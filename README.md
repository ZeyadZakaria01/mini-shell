# Mini Shell

A small Unix shell written in C++. Lex and Yacc split each line into commands, and the shell runs them with `fork`, `execvp` and pipes.

An operating systems course lab (CC373) by [Zeyad Zakaria](https://github.com/ZeyadZakaria01) and [Eyad Salama](https://github.com/iZarrios), built on a starter template.

## Features

| Feature | Example |
|---|---|
| Run a program with arguments | `ls -a` |
| Pipes | `cat in.txt \| grep foo \| wc -l` |
| Read input from a file | `cat < in.txt` |
| Write or append output to a file | `ls > out.txt`, `ls >> out.txt` |
| Write or append output and errors | `make >& log.txt`, `make >>& log.txt` |
| Run in the background | `sleep 5 &` |
| Wildcards | `ls *.c` |
| Change folder | `cd /tmp`, or `cd` for your home folder |
| Leave the shell | `exit` |

The prompt shows the current folder. When a program ends, the shell records the time in a `shell.log` file in the current folder.

## Build and run

On Ubuntu or Debian:

```bash
sudo apt install build-essential flex bison libfl-dev
git clone https://github.com/ZeyadZakaria01/mini-shell.git
cd mini-shell
make
./shell
```

## Example

The shell prints how it understood each command, which was part of the lab. Those lines are left out here:

```text
[/home/me/files]$ cat in.txt | grep foo
foo bar
[/home/me/files]$ cd /tmp
[/tmp]$ exit
```
