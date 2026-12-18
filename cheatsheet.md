cat > cheatsheet.md << 'EOF'
# Linux and Git cheat sheet

## Navigation
- `pwd` : show the folder I'm in
- `ls` : list files
- `ls -l` : list with permissions, owner, size, date
- `ls -la` : same, including hidden files
- `cd folder` : go into a folder
- `cd ~` : go to my home folder
- `clear` : clear the screen

## Files
- `mkdir name` : make a folder
- `echo "text" > file` : write text into a file
- `cat file` : show a file's contents
- `nano file` : edit a file (Ctrl+O save, Ctrl+X exit)
- `whoami` : show my username

## Permissions
- `chmod 600 file` : owner read/write only (private)
- `chmod 644 file` : owner read/write, others read only (normal)
- `chmod 777 file` : everyone can do everything (dangerous)
- Numbers: 4 = read, 2 = write, 1 = execute, added per person
- Order: owner, group, everyone else

## System
- `sudo apt update && sudo apt upgrade -y` : update Ubuntu
- `python3 --version` : check the Python version

## Git
- `git config --global user.name "Name"` : set my name
- `git config --global user.email "email"` : set my email
- `git init` : start tracking a folder
- `git status` : see what changed
- `git add .` : stage all changes
- `git commit -m "message"` : save a snapshot
- `git log --oneline` : show commit history
- `git remote add origin URL` : connect to GitHub
- `git push -u origin main` : upload to GitHub (first time)
- `git push` : upload to GitHub (after that)

## PowerShell (Windows side)
- `wsl` : open Ubuntu
- `wsl -l -v` : list installed Linux distributions and version
EOF
