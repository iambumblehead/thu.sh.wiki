## with vifm

<div align="left"><img src="https://raw.githubusercontent.com/iambumblehead/thu.sh/main/test/render-for-vifm.gif" alt="vifm" height="400px"></div>

Download and extract `thu.sh` to vifm's xdg _~/.config/vifm/scripts/_ using one-liner below,
``` bash
curl -sl \
  https://api.github.com/repos/iambumblehead/thu.sh/releases/latest \
  | grep "tarball_url" \
  | cut -d\" -f4 \
  | xargs curl -L -o thu.tar.gz \
  && tar -xf thu.tar.gz --one-top-level \
  && cp thu/*/thu.sh ~/.config/vifm/scripts/ \
  && sleep 2; chmod +x ~/.config/vifm/scripts/thu.sh \
  && rm -rf thu thu.tar.gz
```

Update vifmrc to use `thu.sh` changing zoom factor integer below, if needed for your terminal. Remove file extensions used by this fileviewer from all other fileviewer directives.

_~/.config/vifm/vifmrc_
```bash
fileviewer {*.bmp,*.jpg,*.jpeg,*.png,*.gif,*.xpm,*.svg,*.pdf,*.epub,
           \*.ttf,*.otf,*.woff,*.wav,*.mp3,*.flac,*.m4a,*.wma,*.ape,
           \*.ac3,*.og[agx],*.spx,*.opus,*.aac,*.mpga,*.avi,*.mp4,
           \*.wmv,*.dat,*.3gp,*.ogv,*.mkv,*.mpg,*.mpeg,*.vob,
           \*.fl[icv],*.m2v,*.mov,*.webm,*.ts,*.mts,*.m4v,*.r[am],
           \*.qt,*.divx,*.as[fx],*.unknown_video},
         \ thu.sh -nc -z 1 %c %pw %ph %pd %pu %N
```

## with xterm

Values below should be added to your `~/.Xresources` file before the session is started or restarted,

_~/.Xresources_
```
xterm*maxStringParse: 10000000
xterm*maxGraphicSize: 10000x10000
xterm*decTerminalID: vt340
xterm*numColorRegisters: 256
```
