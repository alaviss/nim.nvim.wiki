This page contains ways to configure your favorite completion plugin to work with `nim.nvim`.

If you have successfully configured the plugin of your choice to work with `nim.nvim`, please share it here with everyone :)

#### NCM2 ([`ncm2/ncm2`](https://github.com/ncm2/ncm2))
Authored by: @[alaviss](https://github.com/alaviss)

Tested by: @[mfiano](https://github.com/mfiano)

Add the following snippets to your configuration file
```vim
autocmd User Ncm2Plugin call ncm2#register_source({
\   'name': 'nim.nvim',
\   'priority': 9,
\   'scope': ['nim'],
\   'mark': 'nim',
\   'on_complete': {ctx -> nim#suggest#sug#GetAllCandidates({start, candidates -> ncm2#complete(ctx, start, candidates)})}
\})
```
