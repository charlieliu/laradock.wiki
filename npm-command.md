Begin coding first step you have to lean using npm after setup laradock for laravel

* Step 1. Enter the container `docker-compose exec workspace bash`
* Step 2. Edit your layout and put css link with **_http://localhost/css/xxx.css_** your css on **_resources/css/xxx.css_**
* Step 3. Check **_http://localhost/css/xxx.css_** 404 not found
* Step 4. Sart `npm install`
* Step 5. Created css and js `npm run dev`
* Step 6. Check css file on **public/css/xxx.css**
* Step 7. Your browser **_http://localhost/css/xxx.css_** is work

Install laravel-mix

* Step 1. Enter the container `npm install laravel-mix --save-dev`
* Step 2. Edit your webpack.min.js
```
const mix = require('laravel-mix');

mix.styles([
    'resources/css/app.css',
    'resources/css/btn.css',
], 'public/css/app.css');

mix.minify('public/css/app.css');
```
* Step 3. Run `npm run production`
* Step 4. Check `public/css/app.min.css`