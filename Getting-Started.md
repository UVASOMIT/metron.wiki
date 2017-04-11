# Getting Started

### Setup

After installing metron, include the necessary files in your web page. The code block below assumes your Bower components are installed in a `static` folder:

```
<link type="text/css" href="/static/bower_components/metron.v2/dist/css/app.css" rel="stylesheet" />
<script type="text/javascript" src="/static/bower_components/rsvp.js/rsvp.js"></script>
<script type="text/javascript" src="/static/bower_components/metron.v2/dist/gen/metron.js"></script>
```

If the JavaScript was not transpiled during the Bower install, run the Grunt command in the root of the metron.v2 installation directory:

`grunt default`

Metron does not require the Milligram CSS framework, but it is installed with metron by default for lightweight styling. If you want to use it (and I recommend that you do), add the following lines above the metron CSS link:

```
<link rel="stylesheet" href="//fonts.googleapis.com/css?family=Roboto:300,300italic,700,700italic">
<link type="text/css" href="/static/bower_components/normalize.css/normalize.css" rel="stylesheet" />
<link type="text/css" href="/static/bower_components/milligram/dist/milligram.min.css" rel="stylesheet" />
```

On the body tag of your web page add a root attribute:

`<body data-m-root="">`

Metron uses HTML5 data-* attributes rather than custom attributes or tags. The "m" is to avoid conflicts with other libraries that might use data attributes.

The `data-m-root` attribute tells metron the root folder of your metron application. Where the application is installed in the root of the server, this will be blank; otherwise it will have a folder path relative to the root of the server. This attribute is required, as it gives the framework a hint at where to locate the `metron.json` configuration file.

### Configuration

Speaking of `metron.json`, create this file in the root of your application. This is just a standard JSON file with some configuration data. Each key/value pair in this file is loaded into the `metron.globals` namespace and can be accessed later. You can copy the file in the demo folder if you cloned the metron.v2 repository. A vanilla configuration file will look like this:

```
{
  "config.baseURL": "http://localhost",
  "config.api.dir": "api",
  "config.api.extension": ""
}
```

The `config.baseURL` is self explanatory. For `config.api.dir`, point this to the root of your web service if it is different than the root URL in the `data-m-root` attribute. For example, if you are using ASP.NET MVC WEB API, and you've installed your application on a Windows Server as a virtual application inside of a web site, if the virtual application folder is `MyMetronExample`, your `config.api.dir` entry would be `api`, so that targeting a web service for `Foo` would point to `http://localhost/MyMetronExample/api/Foo`.

Needless to say, this file is not secure and can be loaded from any browser by anybody. Do not put sensitive data in this file.

### Auto-loading

Metron can attempt to autoload all of the components in your application without you having to write any TypeScript or JavaScript. This is enabled by default. To turn it off, set the autoload attribute:

`<body data-m-root="" data-m-autoload="false">`

If you are overriding autoloads in other pages, it's a good practice to explicitly set this to true for readability.
