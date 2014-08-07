# Dahu "next"

## Pre-requisites

* Install Java >= 8 (oracle) on your system.
* Install nodejs on your sysem: http://nodejs.org/
* Make sure npm (provided with nodejs) is in your $PATH, and check the installation directory (`npm bin -g`, if needed change it with `npm config set prefix <path>`)
* Install grunt and bower:
`npm install -g grunt-cli bower`
* Check that the `grunt` and `bower` command work (e.g. `bower --version`, `grunt --version`)

## Download Dahu

```
git clone -b next https://github.com/dahuapp/dahu.git dahu-next
cd dahu-next
```

## Run

```
./gradlew run
```