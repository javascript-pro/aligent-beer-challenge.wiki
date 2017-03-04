### NPM Scripts

`npm start`
Runs webpack-dev-server with hot reload

`npm run build`
Creates production ready application into /build folder

`npm run elint`
Run & Summarise the linting process

`npm run slint`
Run the style lint process

## Developer Installation

cd to your working directory (ours is ~/node) and do the following. Clone the directory,
which uses a GitFlow methodology. Checkout both master and develop branches but DO NOT
develop into them. Create a feature. Develop that. Once it's done, merge into develop.

git clone https://github.com/listingslab/aligent-beer-challenge.git
npm install
npm start

Basta. That's it. You'll be running a local dev environment using webpack devserver. Your App is viewable on http://localhost:8080.

## PHP Proxy

In order to get round the problem of cross domain loading of JSON from a server without Access-Control-Allow-Origin setup (as in the case of BreweryDB), we implemented a proxy solution called Simple PHP Proxy (http://benalman.com/projects/php-simple-proxy/). It's a single PHP file residing here: http://jqueryresume.com/proxy.php?url=<api url>

Because our JavaScript is running on the same domain, the proxy makes it possible to load JSON from the API without contravening the Cross Origin rules.