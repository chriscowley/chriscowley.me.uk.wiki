As promised in the [previous post](/blog/2014/11/18/installing-rabbitmq-on-centos-7/), I thought I would share my Sensu/Puppet config. This is based on the Puppet infrastucture I decribed [here](/blog/2014/06/25/super-slick-agile-puppet-for-devops/) so everything goes into Hiera.

For reasons best known to me (or my DHCP server) my Sensu host is on 192.168.1.108.

First your `Puppetfile` tells R10k to install the Sensu module, plus a few more:

```
mod 'nanliu/staging'
mod 'puppetlabs/rabbitmq'
mod 'sensu/sensu'

mod 'redis',
:git => 'https://github.com/chriscowley/chriscowley-redis.git',
:commit => '208c01aaf2435839ada26d3f7187ca80517fa2a8
```

I tend to put my classes and their parameters in Hiera. My `hieradata/common.yaml` contains:

```
---
classes:
- rabbitmq
- redis
- sensu
rabbitmq::port: '5672'
sensu::install_repo: true
sensu::purge_config: true
sensu::rabbitmq_host: 192.168.1.108
sensu::rabbitmq_password: password
sensu::rabbitmq_port: 5672
sensu::rabbitmq_vhost: '/sensu'
sensu::use_embedded_ruby: true
sensu::subscriptions:
- base
```

This will do all the configuration for all your nodes. Next up, to configure your master, ensure that `hieradata/nodes/monitor.whatever.com.yaml` contains:

```
---
classes:
- graphite
- elasticsearch
- yumrepos::elasticsearch
elasticsearch::java_install: true
elasticsearch::status: running
sensu::server: true
sensu::api: true
```

This does not do everything though. Unfortunately, I have not really settled on a good way of getting defined types into Hiera, so now we jump into `manifests/site.pp`.

```
node default inherits basenode {
    package { 'wget':
    ensure => installed,
  }
  file { '/opt/sensu-plugins':
    ensure => directory,
    require => Package['wget']
  }
  staging::deploy { 'sensu-community-plugins.tar.gz':
    source => 'https://github.com/sensu/sensu-community-plugins/archive/master.tar.gz',
    target => '/opt/sensu-plugins',
    require => File['/opt/sensu-plugins'],
  }
  sensu::handler { 'default':
    command => 'mail -s \'sensu alert\' ops@foo.com',
  }
  sensu::check { 'check_cron':
    command => '/opt/sensu-plugins/sensu-community-plugins-master/plugins/processes/check-procs.rb -p crond -C   1',
    handlers => 'default',
    subscribers => 'base',
    require => Staging::Deploy['sensu-community-plugins.tar.gz'],
  }
  sensu::check { 'check_dns':
    command => '/opt/sensu-plugins/sensu-community-plugins-master/plugins/dns/check-dns.rb -d google-public-dns-a.google.com -s 192.168.1.2 -r 8.8.8.8',
    handlers => 'default',
    subscribers => 'base',
    require => Staging::Deploy['sensu-community-plugins.tar.gz'],
  }
  sensu::check { 'check_disk':
    command => '/opt/sensu-plugins/sensu-community-plugins-master/plugins/system/check-disk.rb',
    handlers => 'default',
    subscribers => 'base',
    require => Staging::Deploy['sensu-community-plugins.tar.gz'],
  }
  class { 'rabbitmq':
    port => '5672',
  }
}

node 'monitor.chriscowley.lan' inherits default {
  rabbitmq_user { 'sensu':
    admin => false,
    password => 'password',
  }
  rabbitmq_vhost { '/sensu':
    ensure => present,
  }
}
```

