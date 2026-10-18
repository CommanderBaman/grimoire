- [ ] Decide on a folder structure = confused where to keep common variables and
  common commands

Here we need to divide up the responsibilities:
- variables to keep all the common variables
- commands folder to keep for things like fd, typochecker, etc. and their
  ensures that the command is present on the device
- core so it contains a taskfile that is common to everyone


- [ ] complete the yamlfmt setup
- [ ] Add for the following languages
    - yaml = yamlfmt
    - toml = taplo
    - markdown = mdsf, mdslw
    - rust
    - c and cpp (i think having just a format command is okay here)
