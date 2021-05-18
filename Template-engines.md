### Wat is een template engine?
Een template engine is een programma dat een template kan compileren (iets van een taal overzetten naar een andere taal) naar HTML. De template engine haalt normaal gesproken data van een externe bron, die het in de template zet waar het wordt gecompileerd. De afbeelding hieronder is een voorbeeld van hoe het werkt. 

![](https://upload.wikimedia.org/wikipedia/en/thumb/a/a2/TempEngWeb016.svg/245px-TempEngWeb016.svg.png)

Hierdoor kan je elementen van statische pagina's hergebruiken, terwijl je dynamische elementen definieert op basis van ingevoerged gegevens. Daarnaast maakt het het ook overzichtelijker, doordat dat deze twee gescheiden zijn.

## Voorbeelden van template engines
* Nunjucks
> Nunjucks is a high-performant, full-featured JavaScript templating engine, inspired by the Jinja2 templating engine for Python. It has been developed and maintained by Mozilla who also uses Nunjucks for its own products like Firefox Marketplace and Mozilla Webmaker. Nunjucks comes with many advanced features such as built-in filters, keyword arguments, template inheritance, asynchronous templates, and more. 

> You can add Nunjucks to your project either with npm or by adding the nunjucks.js library to your HTML page. Nunjucks supports all modern browsers, however, you need to use ES5-shim to support Internet Explorer 8.

* Pug
> Pug was formerly known as Jade but the dev team had to rename it when it turned out that Jade was a registered trademark. If you have used Haml before, you will be familiar with Pug, as it was heavily inspired by it. Pug allows you to rapidly write static templates. The Pug syntax includes conditionals, filters, includes, iterations, mixins, interpolation, and other logic constructs.

> It fully integrates with Express.js as a supported view engine. If you want to use your Pug templates in React development, you can transpile them to JSX using this Babel plugin, too. You can also develop WordPress themes using Pug templates with the help of the Wordless plugin. It adds Pug, Sass, CoffeeScript, and Webpack to your WordPress theme.

* Handlebars
> The Handlebars engine allows you to build semantic templates similar to Mustache templates. In most cases, you can use Mustache and Handlebars templates in place of each other, however there are some exceptions as well. The Handlebars syntax is a superset of Mustache. It extends the Mustache syntax with some extra features that make template creation easier.

> With Handlebars, you can use nested paths while Mustache only supports simple paths. The Block Expression feature enables you to create helpers that call your template in different contexts. You can also pass literal values to helpers as arguments, including strings, numbers, boolean values, null, and undefined. According to performance tests, the current version of Handlebars (Handlebars 4) is 5 to 7 times faster than its Mustache equivalent.

### Bronnen
A Beginner’s Guide to Pug - SitePoint. (z.d.). Https://Www.Sitepoint.Com/. Geraadpleegd op 18 mei 2021, van https://www.sitepoint.com/a-beginners-guide-to-pug/

7 JavaScript Templating Engines with Code Examples - Developer Drive. (z.d.). Web Development Blog, News and Tutorials | DeveloperDrive.Com. Geraadpleegd op 18 mei 2021, van https://www.developerdrive.com/best-javascript-templating-engines/