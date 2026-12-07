# Setup

Run the following command:

```
bash <(curl -s https://raw.githubusercontent.com/phill4y/dotfiles/master/install.sh)
```

# Default shell

The script makes zsh the default shell with `chsh`. If `chsh` fails, for
example without sudo or for a domain account, the script adds a few lines to
`~/.bashrc` that start zsh from every interactive bash.
