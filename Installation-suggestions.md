# Windows

1. Use the [Installer](http://nodejs.org/download/) to install Node.js.
2. Install [Git](https://msysgit.github.io/)

## Starting

1.) Open the Node Command prompt: 

![screenshot 2015-01-20 02 34 29](https://cloud.githubusercontent.com/assets/914122/5804848/f505cd3c-a04c-11e4-8680-025d46c45047.png)

2.) Enter `node` or `npm` in the command line to run a script or install a package.

```
$ npm install learnyounode -g
```



# Mac

[[|mac-brew]]
If you have [homebrew](http://brew.sh/) installed it is recommended to use it to install node
because it will set your path and permissions settings properly:

```
$ brew install node
```

[[|mac-inst]]
If you don't feel like using homebrew you can also use the [Installer](http://nodejs.org/download/). However: Please note that the installer will setup your system in a way that requires you to install global packages as sudo.

`npm install learnyounode -g` becomes `sudo npm install learnyounode -g`