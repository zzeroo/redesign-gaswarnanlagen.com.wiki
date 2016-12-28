# Installation
## Docker Installation auf Entwicklersystem
```bash
apt-get install docker-engine
```

# Installation im Docker Container
Zuerst müssen einige Tools und die Postgres Datenbank installiert werden.
```bash
apt-get update
apt-get install curl git python postgresql libpq-dev
```

```bash
\curl -sSL https://get.rvm.io | bash -s stable
```

```bash
rvm install ruby-2.1.2
```

```bash
git clone https://github.com/zzeroo/redesign-gaswarnanlagen.com.git
cd redesign-gaswarnanlagen.com
bundle install
```

## RVM
https://rvm.io/
```bash
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
```


# Links

* Gutes aktuelles Rails Update Tutorial http://railsapps.github.io/updating-rails.html
* https://rvm.io/


