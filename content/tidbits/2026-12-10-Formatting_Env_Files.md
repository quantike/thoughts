+++
title = "How to f!;& up your .env file"
description = "Using format-on-save in neovim broke me"
date = 2026-12-10
draft = false

[taxonomies]
tags = ["vim"]
+++

I couldn't get a script to run after saving a recently generated password in my `.env`. Turns out my format-on-save
plugin, [conform.nvim](https://github.com/stevearc/conform.nvim), was running `shfmt` on my `.env`.

## Root cause

`shfmt` parses .env as bash, so any value containing a shell operator gets split into "separate commands":

```diff
   # before
-  API_KEY=x;y,z
-  WEBHOOK=https://hook.example.com/?a=1&b=2

   # after every :w
+  API_KEY=x
+  y,z
+  WEBHOOK=https://hook.example.com/?a=1 &
+  b=2
```

Semicolons become a command separator, and `&` backgrounds the "command". This mangles perfectly good generated
passwords like `PASSWORD=Kh9x;q2&mL7` or webhook URLs with more than one query param.

## Fix

Neovim's built-in filetype detector treats `*.env` as a shell script (it technically is). It would attach the `bashls`
language server that I have enabled which conform.nvim would use to run `shfmt` on save with `:wq`.

It came down to a single line fix in my [dotfiles](https://github.com/quantike/dotfiles):

```lua
  vim.filetype.add({ extension = { env = "dosini" } })
```

If your formatter is mangling your files, maybe check what filetype your editor thinks its looking at before blaming the
formatter ;)
