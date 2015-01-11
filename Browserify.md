Here's the scenario. I'm digging modular js. I'm also digging browserify's simplicity. However, getting browserify to run module 'a' on 'a.html' and module 'b' on 'b.html' turns out to be kind of a pain.

So, here's what I did. I created a root module in app.js which serves as the entry point for all pages. In there, I have this code:

    var moduleName = document.querySelector('script[data-browserify]').dataset.browserify;
    
    if (!moduleName) {
      moduleName = './main';
      console.log('No browserify entry point specified... defaulting to ' + moduleName);
    }

    require(moduleName)();

So, in 'a.html', there might be a script tag like this:

    <script data-browserify="a" src="app.js"></script>

And in 'b.html', there might be a script tag like this:

    <script data-browserify="b" src="app.js"></script>

To wire it all up, I used glob in my gulpfile to grab all of my application's non-vendor js files. I then passed this array to browserify. It looks something like this:

    var bundler = browserify({
      entries: [config.src.browserifyEntryPoint],
      debug: true
    });

    bundler.require(filesFromGlob);

The rest of it is pretty much business as usual. 