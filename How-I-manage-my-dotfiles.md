There are many way people manage their dotfiles. A naive approach would be to create a git repository in the `$HOME` directory. This is obviously a bad idea because you could no longer have nested git repositories in your home directory. A second still naive approach would be to create a git repository in a directory and copy all dotfiles from the `$HOME` directory to it. This is again not a good idea as you will have to remember to copy all files to the created git directory at every change. After using the second approach, you might stumble upon an article about **symbolic links (symlinks)**  and think that symlinking the files into your initialized git repositry is a good idea. This third method is a huge improvement compared to the first method but symlinks can get out of hand after a while. Soon you will realize that you are not SystemD and you don't want to bother with symlinking. 


***

So here's what I now do to manage my dotfiles after going through all those steps: 

1. create a bare git repository. Git bare repositories, contain no working or checked out copy of your source files and the revision history of your repo in the root folder of your repository instead of in a `.git` subfolder. 

>`git init --bare $HOME/dotfiles`

2. Set an alias for managing the bare repository we just created. You can name your alias _dot_ or _config_. Let's call it _dot_. (change `.bashrc` to `.zshrc` if you use zsh.

>`echo "alias dot='/usr/bin/git --git-dir=$HOME/dotfiles/ --work-tree=$HOME'" >> $HOME/.bashrc`

3. There will be a lot of files in our `$HOME` directory that won't be dotfiles. So let's also ignore all those untracked files. 
> `dot config --local status.showUntrackedFiles no`

***

Here you have it! You can now use the new git dotfiles repo like any other git repo.

```
dot add /path/to/file
dot commit -m "A short message"
dot push
```

***

Many people also use [GNU Stow](https://www.gnu.org/software/stow/) which is also a good option. 
