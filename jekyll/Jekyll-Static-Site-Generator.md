# Jekyll

[Jekyll official website](https://jekyllrb.com/)

## Run from docker image

```bash
docker run --rm -p 4000:4000 --volume="$PWD:/srv/jekyll" --volume="$HOME/.local/jekyll-bundle:/usr/local/bundle" -it jekyll/builder jekyll <command-plus-options>
```

Or setup an alias, e.g. in .bashrc...
```bash
alias jekyll='docker run --rm -p 4000:4000 --volume="$PWD:/srv/jekyll" --volume="$HOME/.local/jekyll-bundle:/usr/local/bundle" -it jekyll/builder jekyll'
```
