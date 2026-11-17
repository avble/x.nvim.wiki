set ignorecase
set ts=2
set shiftwidth=2


call plug#begin()

Plug 'nvim-lua/plenary.nvim', {'tag': 'v0.1.4'}
Plug 'nvim-telescope/telescope.nvim', {'tag': '0.2.2'}
Plug 'tpope/vim-fugitive', {'tag': 'v.3.7'}
Plug 'github/copilot.vim'


Plug 'tpope/vim-fugitive'

" lsp configuration
Plug 'neovim/nvim-lspconfig'
" treesitter configuration
Plug 'nvim-treesitter/nvim-treesitter', {'do': ':TSUpdate'}
" mason
Plug 'mason-org/mason.nvim'

Plug 'hrsh7th/nvim-cmp'
Plug 'hrsh7th/cmp-nvim-lsp'
Plug 'hrsh7th/cmp-buffer'
Plug 'hrsh7th/cmp-path'

"
Plug 'L3MON4D3/LuaSnip'
Plug 'saadparwaiz1/cmp_luasnip'

" vim airline configuration
Plug 'vim-airline/vim-airline'

Plug 'catppuccin/nvim'

call plug#end()

" window option 
set splitright

let g:copilot_filetypes = {
			\ '*': v:false,
			\ }

set nowrap
set number
colorscheme catppuccin 


augroup p_group
	autocmd VimEnter * if filereadable('.init.vim') | source .init.vim | endif
	autocmd VimEnter * if filereadable('.init.lua') | source .init.lua| endif
augroup END

lua << EOF

local capabilities = require("cmp_nvim_lsp").default_capabilities()

-- mason

require("mason").setup()

-- LSP configuration for Python
local clangd_cfg = {
	settings = {},
	capabilities = capabilities,
	cmd = {"clangd", "--query-driver=*"},
	}

vim.lsp.config('clangd', clangd_cfg)
vim.lsp.enable('clangd')
vim.lsp.enable('pyright')
vim.lsp.enable('vimls')

-- completion
local cmp = require("cmp")
local luasnip = require("luasnip")

cmp.setup({
  snippet = {
    expand = function(args)
      luasnip.lsp_expand(args.body)
    end,
  },
  mapping = cmp.mapping.preset.insert({
    ['<C-b>'] = cmp.mapping.scroll_docs(-4),
    ['<C-f>'] = cmp.mapping.scroll_docs(4),
    ['<C-Space>'] = cmp.mapping.complete(),
    ['<C-e>'] = cmp.mapping.abort(),
    ['<CR>'] = cmp.mapping.confirm({ select = true }), -- Accept selected item
    ['<Tab>'] = cmp.mapping.select_next_item(),
    ['<S-Tab>'] = cmp.mapping.select_prev_item(),
  }),
  sources = cmp.config.sources({
    { name = 'nvim_lsp' },
    { name = 'luasnip' },
  }, {
    { name = 'buffer' },
    { name = 'path' },
  })
})

vim.api.nvim_create_autocmd('LspAttach', {
  group = vim.api.nvim_create_augroup('UserLspConfig', {}),
  callback = function(ev)
    local opts = { buffer = ev.buf }
    -- Jump to the definition of the symbol under the cursor
    vim.keymap.set('n', 'gd', vim.lsp.buf.definition, opts)
  end,
})

EOF

set completeopt=menu,menuone,noselect

