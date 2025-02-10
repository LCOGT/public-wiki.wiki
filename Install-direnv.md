[direnv](https://direnv.net/) can automatically load/unload environment variables and scripts depending on your current working directory. It comes in very handy to automatically enter [devenv](https://devenv.sh/) shells automatically.

Install it to your system with [Nix](https://github.com/LCOGT/public-wiki/wiki/Install-Nix):

```sh
nix profile install nixpkgs#direnv
```

Then setup your shell to hook into it following the instruction here, https://direnv.net/docs/hook.html