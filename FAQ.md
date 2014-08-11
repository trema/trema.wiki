# FAQ

### Why did change the port number to 6653?

6653 has been defined in openflow 1.0.2. [#333](https://github.com/trema/trema/issues/333)

https://www.opennetworking.org/images/stories/downloads/sdn-resources/onf-specifications/openflow/openflow-spec-v1.0.2.pdf

### How do I change the default OpenFlow port number (6653/tcp) to 6633?

There are two ways: [#334](https://github.com/trema/trema/issues/334)
* Use `--port` option at command line
* Specify `port NNNN` parameter in the configuration file (`trema.conf` or `~/.trema.conf`)

### Can I install Trema on Ubuntu 14.04?

Yes. Trema run on Ubuntu 14.04, but rubygems distributed with Ubuntu 14.04 has a bug and you need to upgrade rubygems. [#366](https://github.com/trema/trema/issues/366)

    sudo apt-get install ruby ruby-dev rubygems-integration
    sudo gem install rubygems-update
    sudo update_rubygems
    sudo gem install trema
