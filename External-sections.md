The list of unofficial custom sections is down below:

# Oh-My-ZSH Git WIP status

Displays a WIP warning when the current Git branch has a WIP commit. See https://coderwall.com/p/kbnufw/wip-git-oh-my-zsh-improve-your-branch-switching for details.

```zsh SPACESHIP_WIP_SHOW="${SPACESHIP_WIP_SHOW=true}"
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

## Usage

Just add the new section function name (sans the `spaceship_` prefix) to `SPACESHIP_PROMPT_ORDER` or `SPACESHIP_RPROMPT_ORDER`. For instance, to add WIP:

```
SPACESHIP_PROMPT_ORDER=(user host dir git wip node line_sep char)
```

---

# Watson current working project

[Watson](https://tailordev.github.io/Watson) is a CLI time tracker. And it's
nice to keep reminding what we are working on right in the CLI prompt

## Code

```zsh
#!/bin/sh

SPACESHIP_WATSON_SHOW="${SPACESHIP_WATSON_SHOW=true}"
SPACESHIP_WATSON_SYMBOL="${SPACESHIP_WATSON_SYMBOL="🔨 "}"
SPACESHIP_WATSON_PREFIX="${SPACESHIP_WATSON_PREFIX="$SPACESHIP_PROMPT_DEFAULT_PREFIX"}"
SPACESHIP_WATSON_SUFFIX="${SPACESHIP_WATSON_SUFFIX="$SPACESHIP_PROMPT_DEFAULT_SUFFIX"}"
SPACESHIP_WATSON_COLOR="${SPACESHIP_WATSON_COLOR="green"}"

spaceship_watson() {
  [[ $SPACESHIP_WATSON_SHOW == false ]] && return
  spaceship::exists watson || return
  local 'watson_status'
  watson_status=$(watson status | perl -pe 's/(Project | started.*\(.*\))//g')
  [[ -z $watson_status ]] && return
  [[ $watson_status = 'No project started' ]] && return
  spaceship::section \
    "$SPACESHIP_WATSON_COLOR" \
    "$SPACESHIP_WATSON_PREFIX" \
    "$SPACESHIP_WATSON_SYMBOL$watson_status" \
    "$SPACESHIP_WATSON_SUFFIX"
}

```

[Code with more comment](https://github.com/letientai299/dotfiles/blob/master/spaceship/watson.zsh)

## Screenshot

![Section watson](https://user-images.githubusercontent.com/8386780/57747536-82d5bc80-7708-11e9-8f9e-211e636019d0.png)

---

# Git last commit message

This custom section will show last commit message subject line in git repo.
Inspired by [xfanwu/oh-my-zsh-custom-xxf](https://github.com/xfanwu/oh-my-zsh-custom-xxf).

## Code

```zsh
#!/bin/sh

SPACESHIP_GIT_LAST_COMMIT_SHOW="${SPACESHIP_GIT_LAST_COMMIT_SHOW=true}"
SPACESHIP_GIT_LAST_COMMIT_SYMBOL="${SPACESHIP_GIT_LAST_COMMIT_SYMBOL=""}"
SPACESHIP_GIT_LAST_COMMIT_PREFIX="${SPACESHIP_GIT_LAST_COMMIT_PREFIX="("}"
SPACESHIP_GIT_LAST_COMMIT_SUFFIX="${SPACESHIP_GIT_LAST_COMMIT_SUFFIX=") "}"
SPACESHIP_GIT_LAST_COMMIT_COLOR="${SPACESHIP_GIT_LAST_COMMIT_COLOR="magenta"}"

spaceship_git_last_commit() {
  [[ $SPACESHIP_GIT_LAST_COMMIT_SHOW == false ]] && return

  spaceship::is_git || return

  local 'git_last_commit_status'
  git_last_commit_status=$(git log --pretty='format:%s 🕑 %cr' 'HEAD^..HEAD' | head -n 1)

  [[ -z $git_last_commit_status ]] && return

  spaceship::section \
    "$SPACESHIP_GIT_LAST_COMMIT_COLOR" \
    "$SPACESHIP_GIT_LAST_COMMIT_PREFIX" \
    "$SPACESHIP_GIT_LAST_COMMIT_SYMBOL$git_last_commit_status" \
    "$SPACESHIP_GIT_LAST_COMMIT_SUFFIX"

}
```

[Code with more comment](https://github.com/letientai299/dotfiles/blob/master/spaceship/last-commit.zsh)

## Screenshot

![Section git last commit](https://user-images.githubusercontent.com/8386780/57747539-89643400-7708-11e9-832e-3c5eb78b0efb.png)

# Current network namespace

Displays the current network namespace id (https://man7.org/linux/man-pages/man8/ip-netns.8.html).

```zsh
# Display namespace in prompt
SPACESHIP_NETNS_COLOR="${SPACESHIP_NETNS_COLOR="magenta"}"
SPACESHIP_NETNS_PREFIX="${SPACESHIP_NETNS_PREFIX="("}"
SPACESHIP_NETNS_SUFFIX="${SPACESHIP_NETNS_SUFFIX=")"}"
SPACESHIP_NETNS_SYMBOL="${SPACESHIP_NETNS_SYMBOL="ns🛸"}"
SPACESHIP_NETNS_SHOW="${SPACESHIP_NETNS_SHOW=true}"
spaceship_netns_prompt() {
  [[ $SPACESHIP_NETNS_SHOW == false ]] && return

  spaceship::exists ip || return

  netns=$(ip netns id 2> /dev/null)   
  if [[ ! -z "$netns" ]]; then   
    # Display netns section
    spaceship::section \
      "$SPACESHIP_NETNS_COLOR" \
      "$SPACESHIP_NETNS_PREFIX" \
      "$SPACESHIP_NETNS_SYMBOL${netns}" \
      "$SPACESHIP_NETNS_SUFFIX"
  fi
}
```

## Usage

Just add the new section function name (without the spaceship_ prefix) to SPACESHIP_PROMPT_ORDER or SPACESHIP_RPROMPT_ORDER. For example:

```zsh
SPACESHIP_PROMPT_ORDER=(user host dir git node ruby golang php rust docker pyenv netns_prompt line_sep char)
```

## Screenshot

![image](https://user-images.githubusercontent.com/16578570/167825380-27d54333-6a5e-480b-acde-263adf27d858.png)
