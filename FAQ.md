# FAQ

### How do I change the default OpenFlow port number (6653/tcp) to 6633?

Use `--port` option at command line.

```bash
trema run --port 1234 my_controller.rb
```


### Can I install Trema on Ubuntu 14.04?

Yes. Trema run on Ubuntu 14.04, but rubygems distributed with Ubuntu 14.04 has a bug and you need to upgrade rubygems. [#366](https://github.com/trema/trema/issues/366)

    sudo apt-get install ruby ruby-dev rubygems-integration
    sudo gem install rubygems-update
    sudo update_rubygems
    sudo gem install trema
