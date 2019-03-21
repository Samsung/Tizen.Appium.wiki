## What is Appium?
[Appium](http://appium.io/) is an open source test automation framework.<br>
I added the Tizen driver in Appium, so you can test UI automatically on the Tizen platform by using it.

## Install and start Appium
I recommand installing the Appium on the server that has a Tizen emulator or device connected.

First, you have to install [nodejs](https://nodejs.org/), so that you can use npm and run Appium.
I recommend you to install the latest stable version, though Appium supports nodejs 6+.

If you have installed the nodejs, follow the steps below
1. Clone [Appium git](https://github.com/appium/appium.git)
```
   git clone https://github.com/appium/appium.git
```

2. Go to appium folder and `npm install`
```
    npm install
```

3. Build Appium - Appium builds with `gulp`
```
    gulp transpile
```

4. run appium
```
   nodejs .
```

If Appium is running well, you can see the below command.
[[images/appium.png]]
