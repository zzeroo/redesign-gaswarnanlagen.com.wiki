# Installation
## Docker Installation auf Entwicklersystem
```bash
apt-get install docker-engine
```

# Installation im Docker Container
## Installation Datenbank, Postgresql

```bash
apt-get update
apt-get install postgresql libpq-dev
```

Im Docker Container startet die Postgres Datenbank nicht automatisch nach der Installation. 

```bash
service postgresql start
```

## Installation Rails

```bash
apt-get update
apt-get install curl git python
```

## Installation RVM 
https://rvm.io/

```bash
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
```

```bash
\curl -sSL https://get.rvm.io | bash -s stable
```

## Installation Ruby

```bash
rvm install ruby-2.1.2
```

## Installation Webseite

```bash
git clone https://github.com/zzeroo/redesign-gaswarnanlagen.com.git
cd redesign-gaswarnanlagen.com
bundle install
```

# Setup
## Setup Datenbank

```bash
apt-get install imagemagick
```

adduser gaswarnanlagen
su postgres -c psql
CREATE ROLE gaswarnanlagen SUPERUSER LOGIN;
\password gaswarnanlagen
CREATE DATABASE gaswarnanlagen_dev OWNER gaswarnanlagen;



# Links

* Gutes aktuelles Rails Update Tutorial http://railsapps.github.io/updating-rails.html
* https://rvm.io/


