As promised in the [previous post](/blog/2014/11/18/installing-rabbitmq-on-centos-7/), I thought I would share my Sensu/Puppet config. This is based on the Puppet infrastucture I decribed [here](/blog/2014/06/25/super-slick-agile-puppet-for-devops/) so everything goes into Hiera.

First your `Pupeptfile` tells R10k to install the Sensu module:

```
mod 'sensu/sensu'
```


