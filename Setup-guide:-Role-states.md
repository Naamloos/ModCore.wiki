ModCore supports rolestates. These will make sure members regain their roles when rejoining a server. You can easily enable or disable this using `config rolestate enable/disable`.

Rolestates can also be configured to ignore specific roles. The roles you want to be ignored can be set up using `config rolestate role ignore [roleid]`. You can unignore them using `config rolestate role unignore [roleid]`.

The same can be done to channels containing overwrites. This can be done with `config rolestate channel ignore/unignore [channel]`.