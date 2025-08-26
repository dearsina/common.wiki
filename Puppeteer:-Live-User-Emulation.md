The default Puppeteer does not try to emulate a real user beyond inputting data which it still does robotically. Mostly this is all that is needed.

For sites that try determine if a user is driving the browser using environmental properties, there is the extra set of puppeteer tools.
Using them is simple, and the code sample bellow covers faking a user driven browser.

## Step 1: Install

Use **npm** to install the plugins.

```shell
npm install puppeteer-extra puppeteer-extra-plugin-stealth
```

## Step 2: Usage

For the most part you would use puppeteer just as before. The only changes are to loading puppeteer and creating pages.

```js
// first load puppeteer from puppeteer-extra
const puppeteer = require('puppeteer-extra');
// and the StealthPlugin from puppeteer-extra-plugin-stealth
const StealthPlugin = require('puppeteer-extra-plugin-stealth');

// Enable to StealthPlugin
puppeteer.use(StealthPlugin());

const browser = await puppeteer.launch({
    headless: true,
    args: ['--no-sandbox'],
});

const page = await browser.newPage();

// set some believable values on the page before loading urls.
await page.setViewport({ width: 1366, height: 768 });
await page.setUserAgent('Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/123.0.0.0 Safari/537.36');
```
