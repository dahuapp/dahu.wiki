# Dahu "next"

## Pre-requisites

* Install Java >= 8 (oracle) on your system.
* Install [nodejs](http://nodejs.org/) on your system.
* Make sure npm (provided with nodejs) is in your $PATH, and check the installation directory (`npm bin -g`, if needed change it with `npm config set prefix <path>`)
* Install [grunt-cli](https://github.com/gruntjs/grunt-cli): `npm install -g grunt-cli`
* Check that the `grunt` command works (e.g. `grunt --version`)
* Install [compass](http://compass-style.org) (see http://compass-style.org/install/). Compass requires Ruby so you will have to install ruby first (On Debian you can install compass as follow `aptitude install ruby-compass`)

## Download Dahu

```
git clone -b next https://github.com/dahuapp/dahu.git dahu-next
cd dahu-next
```

## Run

```
./gradlew :dahu:editor:run
```