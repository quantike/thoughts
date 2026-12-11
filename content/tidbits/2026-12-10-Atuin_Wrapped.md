+++
title = "Atuin Wrapped 2026"
date = 2026-12-10
draft = false

[taxonomies]
tags = ["vim", "terminal"]
+++

```
╭──────────────────────────────────────────────────────────────────────────╮
│                                                                          │
│                            ATUIN WRAPPED 2026                            │
│                                                                          │
│   You           13,418 commands                                          │
│   Top command   git status, 1,457 times                                  │
│   Terminal age  12                                                       │
│   Same age as   Swift                                                    │
│                                                                          │
│   Commands      ARTISAN               Failures   AGENTMOGGED             │
│   Sleep         NIGHT OWL                                                │
│                                                                          │
╰──────────────────────────────────────────────────────────────────────────╯
```

One of my long-time favorite CLI tools, [atuin](https://atuin.sh/), just dropped the `atuin wrapped` for 2026 in the
latest v18.27.0.

If we look at my total `atuin stats`

```
[▮▮▮▮▮▮▮▮▮▮] 7357 clear
[▮▮▮▮▮▮▮▮▮ ] 7011 nvim
[▮▮▮▮▮     ] 4039 git status
[▮▮▮       ] 2412 uv
[▮▮▮       ] 2319 ls
[▮▮        ] 2035 opencode
[▮▮        ] 1672 cd
[▮         ] 1430 git add
[▮         ] 1257 z
[▮         ] 1142 git push
Total commands:   52201
Unique commands:  9704
```

We can `clear`ly deduce that I learned to use `Ctrl+L` instead of `clear` to clear my terminal. In case you're wondering
how I broke that habit...

```fish
# Block the clear command; Ctrl-L still clears via the clear-screen widget
function clear --description "Redirect to Ctrl-L"
    echo "Use 'Ctrl+L' to clear the screen"
    return 1
end
```

[clear.fish](https://github.com/quantike/dotfiles/blob/main/fish/functions/clear.fish)
