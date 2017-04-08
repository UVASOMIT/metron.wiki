# Getting Started

After installing metron, include the required files in your web page. If the JavaScript was not generated during the Bower install, run the Grunt command in the root of the metron.v2 installation directory:

`grunt default`

Metron does not require the Milligram CSS framework, but it is installed with metron by default for lightweight styling.

On the body tag of your web page add a root attribute:

`<body data-m-root="">`

Metron uses HTML5 data-* attributes rather than custom attributes or tags. The "m" is to avoid conflicts with other libraries that might use data attributes.

The `data-m-root` attribute tells metron the root folder of your metron application. Where the application is installed in the root of the server, this will be blank; otherwise it will have a folder path relative to the root of the server.

Metron can attempt to autoload all of the components in your application without you having to write any TypeScript or JavaScript. This is enabled by default. To turn it off, set the autoload attribute:

`<body data-m-root="" data-m-autoload="false">`

If you are overriding autoloads in other pages, it's a good practice to explicitly set this to true for readability.
