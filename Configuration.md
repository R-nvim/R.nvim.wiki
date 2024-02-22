## Minimal `~/.config/nvim` directory to try R.nvim

The minimal `~/.config/nvim` directory to try R.nvim contains just one file: `init.lua`. In this example, we use [lazy.nvim](https://github.com/folke/lazy.nvim) as plugin manager.

`~/.config/nvim/init.lua`:

```lua
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not vim.loop.fs_stat(lazypath) then
  vim.fn.system({
    "git",
    "clone",
    "--filter=blob:none",
    "https://github.com/folke/lazy.nvim.git",
    "--branch=stable", -- latest stable release
    lazypath,
  })
end
vim.opt.rtp:prepend(lazypath)

require("lazy").setup({
  "R-nvim/R.nvim",
  "R-nvim/cmp-r",
  {
    "hrsh7th/nvim-cmp",
    config = function()
      require("cmp").setup({ sources = {{ name = "cmp_r" }}})
      require("cmp_r").setup({ })
    end,
  },
}, {})

vim.o.termguicolors = true
vim.cmd.colorscheme("habamax")
```

With this minimal configuration, you have to press `<C-n>` during auto-completion to select the next item in the menu. The command `:RMapsDesc` will display the list of R.nvim key bindings.
