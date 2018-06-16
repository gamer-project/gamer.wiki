GAMER is distributed on the
[GAMER GitHub repository](https://github.com/gamer-project/gamer).
To download the code, you will need to install
[git](https://help.github.com/articles/set-up-git)
(if not installed yet) and then type

```bash
> git clone https://github.com/gamer-project/gamer
```

If you have downloaded the code previously and want to update
to the latest version, move to the code directory and type

```bash
> git pull
```

### Caution

GAMER uses symbolic links to avoid duplicate files, which
however are not supported on some filesystems (e.g., FAT). To validate
whether the downloaded code correctly retains these links, try

```bash
> ls -l gamer/src/SelfGravity/CPU_Gravity/
```

Correct: `CPU_ExternalAcc.cpp -> ../GPU_Gravity/CUPOT_ExternalAcc.cu` <br/>
Incorrect: `CPU_ExternalAcc.cpp`

If you get incorrect results, try adding either `--config core.symlinks=true`
or `--config core.symlinks=false` to your `git clone` command.