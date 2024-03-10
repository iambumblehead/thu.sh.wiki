## with vifm

<div align="left"><img src="https://raw.githubusercontent.com/iambumblehead/render-thumb-for.sh/smoke-test-release/test/render-for-vifm.gif" alt="vifm" height="400px"></div>

First, download and extract the latest `render-thumb-for.sh` to vifm's xdg _~/.config/vifm/scripts/_. A one-liner command can be used as below. This command downloads the latest `render-thumb-for.sh` and places it inside the scripts folder,
``` bash
curl -sl \
  https://api.github.com/repos/iambumblehead/render-thumb-for.sh/releases/latest \
  | grep "tarball_url" \
  | cut -d\" -f4 \
  | xargs curl -L -o render-thumb-for.tar.gz \
  && tar -xf render-thumb-for.tar.gz --one-top-level \
  && cp render-thumb-for/*/render-thumb-for.sh ~/.config/vifm/scripts/ \
  && sleep 2; chmod +x ~/.config/vifm/scripts/render-thumb-for.sh \
  && rm -rf render-thumb-for render-thumb-for.tar.gz
```

Then update vifmrc to use `render-thumb-for.sh` changing width and height multipliers `29` and `64` below to suite your terminal and layout. Remove file extensions used by this fileviewer from all other fileviewer directives. _**If the product from the multipliers is too wide or tall,** scaled images with "wide" or "tall" proportions may leave artifacts at the edge of vifm's view area._


_~/.config/vifm/vifmrc_
```bash
fileviewer {*.bmp,*.jpg,*.jpeg,*.png,*.gif,*.xpm,*.svg,*.pdf,*.epub,
           \*.ttf,*.otf,*.woff,*.wav,*.mp3,*.flac,*.m4a,*.wma,*.ape,
           \*.ac3,*.og[agx],*.spx,*.opus,*.aac,*.mpga,*.avi,*.mp4,
           \*.wmv,*.dat,*.3gp,*.ogv,*.mkv,*.mpg,*.mpeg,*.vob,
           \*.fl[icv],*.m2v,*.mov,*.webm,*.ts,*.mts,*.m4v,*.r[am],
           \*.qt,*.divx,*.as[fx],*.unknown_video},
         \ render-thumb-for.sh %c %pw %ph 29 64 %pd
```

## with xterm

`xterm` may be usable, but is not well supported because no contributors are using xterm. Values below should be added to your `~/.Xresources` file before the session is started or restarted,

_~/.Xresources_
```
xterm*maxStringParse: 10000000
xterm*maxGraphicSize: 10000x10000
xterm*decTerminalID: vt340
xterm*numColorRegisters: 256
```