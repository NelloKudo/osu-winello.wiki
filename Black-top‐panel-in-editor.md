By default, the editor's top panel bar looks like this:

![image](https://github.com/user-attachments/assets/3d2568f6-597c-4344-b94e-060f06c6ef5f)

That is due to a Wine OpenGL patch which happens to boost performance by a lot on many machines, having as its only downside
this panel. Easiest way to fix is to edit `~/.local/bin/osu-wine` (example, with `nano ~/.local/bin/osu-wine`) and adding:
```
export WINE_DISABLE_GLCHILD_HACK=1
```

Relaunch your game and the editor should now look totally fine!