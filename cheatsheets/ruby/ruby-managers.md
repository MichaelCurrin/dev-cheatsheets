# Ruby version managers

Install Ruby with an environment manager.

Use a Ruby version manager to install and switch between Ruby versions. This is especially useful when your Linux distribution doesn't provide the version you need.

## rbenv

- [rbenv](https://github.com/rbenv/rbenv)

The more popular and lightweight option and is usually the simpler **modern** default.

It uses shims and plugins, with [ruby-build](https://github.com/rbenv/ruby-build) providing Ruby installation support.

It manages Ruby versions and gemsets, but integrates more deeply with the shell.

For Bash, initialize rbenv in `~/.bashrc` so its shims take precedence over the system Ruby:

```sh
eval "$(rbenv init - bash)"
```

Open a new shell after adding this line.

```sh
$ rbenv install 3.4
$ rbenv global 3.4
```

Use `rbenv global` to select the default Ruby version, or `rbenv local 3.4` inside a project to select it for that directory.

If you get `ruby-build: definition not found`, update `ruby-build` and try again. On Debian or Ubuntu, `sudo apt update && sudo apt install --only-upgrade ruby-build` only installs the version available from your configured repositories, which may be **outdated**.

For current definitions, install `ruby-build` as an rbenv plugin:

```sh
$ mkdir -p "$(rbenv root)/plugins"
$ git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)/plugins/ruby-build"
```

If that plugin directory already exists, update it with `git -C "$(rbenv root)/plugins/ruby-build" pull`. With Homebrew, run `brew upgrade ruby-build`.

Then run the `install` command again.



## RVM

The **older**, full-featured option. It is still useful if you need its gemset or legacy workflow features.

- [RVM](https://rvm.io/)

```sh
$ rvm install 3.4
$ rvm use 3.4
```

`rvm use` selects the version for the current shell. Use `rvm use 3.4 --default` to make it the default for new shells.
