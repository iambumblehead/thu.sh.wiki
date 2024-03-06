This command downloads the latest `render-thumb-for.sh` and places it inside the scripts folder,
``` bash
curl -sl \
  https://api.github.com/repos/iambumblehead/render-thumb-for.sh/releases/latest \
  | grep "tarball_url" \
  | cut -d\" -f4 \
  | xargs curl -L -o render-thumb-for.tar.gz \
  | tar -xf render-thumb-for.tar.gz --one-top-level \
  | cp render-thumb-for/*/render-thumb-for.sh ~/.config/vifm/scripts/ \
  | sleep 2; chmod +x ~/.config/vifm/scripts/render-thumb-for.sh
```