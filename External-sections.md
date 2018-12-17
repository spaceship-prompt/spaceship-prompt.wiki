The list of unofficial custom sections is down below:

# Oh-My-ZSH Git WIP status

Displays a WIP warning when the current Git branch has a WIP commit. See https://coderwall.com/p/kbnufw/wip-git-oh-my-zsh-improve-your-branch-switching for details.

```zsh
SPACESHIP_WIP_SHOW="${SPACESHIP_WIP_SHOW=true}"
SPACESHIP_WIP_PREFIX="${SPACESHIP_WIP_PREFIX="$SPACESHIP_PROMPT_DEFAULT_PREFIX"}"
SPACESHIP_WIP_SUFFIX="${SPACESHIP_WIP_SUFFIX="$SPACESHIP_PROMPT_DEFAULT_SUFFIX"}"
SPACESHIP_WIP_SYMBOL="${SPACESHIP_WIP_SYMBOL="🚧 "}"
SPACESHIP_WIP_TEXT="${SPACESHIP_WIP_TEXT="WIP!!! "}"
SPACESHIP_WIP_COLOR="${SPACESHIP_WIP_COLOR="red"}"

spaceship_wip() {
  [[ $SPACESHIP_WIP_SHOW == false ]] && return

  spaceship::is_git || return
  spaceship::exists work_in_progress || return

  if [[ $(work_in_progress) == "WIP!!" ]]; then
    # Display WIP section
    spaceship::section \
      "$SPACESHIP_WIP_COLOR" \
      "$SPACESHIP_WIP_PREFIX" \
      "$SPACESHIP_WIP_SYMBOL" \
      "$SPACESHIP_WIP_TEXT" \
      "$SPACESHIP_WIP_SUFFIX"
  fi
}
```

# Usage

Just add the new section function name (sans the `spaceship_` prefix) to `SPACESHIP_PROMPT_ORDER` or `SPACESHIP_RPROMPT_ORDER`. For instance, to add WIP: 
```
SPACESHIP_PROMPT_ORDER=(user host dir git wip node line_sep char)
```