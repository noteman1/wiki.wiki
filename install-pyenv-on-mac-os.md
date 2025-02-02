# install pyenv on mac os

```sh
$ brew install pyenv xz
```

# pyenv 추가 설정
~/.zshrc
```rc
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
```

