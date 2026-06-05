## Minimal configuration

Below is a minimal `init.lua` for `R.nvim`:

```lua
vim.pack.add({
    "https://github.com/romus204/tree-sitter-manager.nvim",
    "https://github.com/saghen/blink.lib",
    "https://github.com/Saghen/blink.cmp",
    "https://github.com/R-nvim/R.nvim"
})

require("tree-sitter-manager").setup({
    -- Possibly embedded in Quarto
    ensure_installed = {
        "yaml",
    },
    -- Everything else
    auto_install = true,
})

require("blink-cmp").setup({
    sources = {
        default = {
            "lsp",
            "path",
        },
    },
    signature = { enabled = true },
})
```


## Using `params` in R Markdown

With this shortcut, you can read the YAML` header of the `.Rmd` file (the saved version of the file) into the `params` variable.

```lua
  {
    "R-nvim/R.nvim",
    keys = {
      {
        "<LocalLeader>pr",
        "<cmd>lua require('r.send').cmd('params <- lapply(knitr::knit_params(readLines(\"' .. vim.fn.expand(\"%:p\") .. '\")), function(x) x$value); class(params) <- \"knit_param_list\"')<CR>",
        desc = "read params from the YAML header",
      },
    }
  }
```

## Using `httpgd` as the default graphics device

You can add this to your `.Rprofile` file to use the modern `httpgd` device as the default graphics device:

```r
options(device=httpgd::hgd)
```

This requires `httpgd` package to be installed.

You can also bind this to a shortcut to open the browser:

```lua
      {
        "<LocalLeader>gd",
        "<cmd>lua require('r.send').cmd('tryCatch(httpgd::hgd_browse(),error=function(e) {httpgd::hgd();httpgd::hgd_browse()})')<CR>",
        desc = "httpgd",
      },
```

Please note that httpgd is not currently hosted on CRAN due to an [issue](https://github.com/nx10/httpgd/issues/218) with some upstream dependencies. The package maintainer suggests that users install the package from GitHub.

```r
remotes::install_github("nx10/httpgd")
# Alternatively, R-Universe still hosts the package
install.packages('httpgd', repos = c('https://remlapmot.r-universe.dev'))
```

## Using `terminalgraphics` as the default graphics device

[Terminalgraphics](https://cran.r-project.org/web/packages/terminalgraphics/index.html) is an R package that defines a graphics device and functions for graphical output in terminal emulators that support graphical output, such as Kitty and WezTerm.

If you run R in an external terminal emulator or split pane, you can add this to your `.Rprofile` file to use the R package `terminalgraphics` as the default graphics device using these settings as recommended by the package maintainer:

```r
options(device = terminalgraphics::tgp, term_col = TRUE)
```
For more information about the `terminalgraphics` package and for a list of supported terminal emulators, please refer to the [package repository](https://codeberg.org/djvanderlaan/terminalgraphics).

## Support for webr and pyodide

Add this to your `nvim-treesitter` configuration to get `webr` and `pyodide` recognized as `r` and `python` respectively:

```lua
    {
        "nvim-treesitter/nvim-treesitter",
        config = function ()
            vim.treesitter.language.register("r", "webr")
            vim.treesitter.language.register("python", "pyodide")
        end,
    }
```

## See also

[R.nvim-config-examples](https://github.com/R-nvim/R.nvim-config-examples)