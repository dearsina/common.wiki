The default Puppeteer does not try to emulate a real user beyond inputting data which it still does robotically. Mostly this is all that is needed.

For sites that try determine if a **user** or **bot** is driving the browser there are various puppeteer plugins that can be loaded using the **puppeteer-extra** wrapper.

> NOTE: I've found **puppeteer-extra** and **puppeteer-extra-plugin-stealth** together with some sane parameters to be very effective. The **Recaptcha** plugin requires an API_KEY so I've not used it myself.

## Step 1: Install

Use **npm** to install the plugins.

```shell
npm install puppeteer puppeteer-extra puppeteer-extra-plugin-stealth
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

## Element Interaction

Puppeteer does try simulate typing and clicking but I've found this to be somewhat hit and miss. Rather trigger events manually. Wrapping this in a function works nicely.

```js
// document.querySelector
const el = await page.$(selector);

// Click
await el.evaluate((el) => {
    el.click();
    // I've found sending these three events covers all bases, so far.
    el.dispatchEvent(new Event('input', { bubbles: true }));
    el.dispatchEvent(new Event('change', { bubbles: true }));
    el.dispatchEvent(new Event('focus', { bubbles: true }));
});

// Typing
await el.evaluate((el, value) => {
    el.value = value;
    // I've found sending these three events covers all bases, so far.
    el.dispatchEvent(new Event('input', { bubbles: true }));
    el.dispatchEvent(new Event('change', { bubbles: true }));
    el.dispatchEvent(new Event('focus', { bubbles: true }));
}, 'Some text value.');
```

## Appendix

### Plugins

#### puppeteer-extra

puppeteer-extra is a community-maintained wrapper around Puppeteer that makes it easier to extend Puppeteer with plugins. It’s especially useful for things like stealth browsing, captcha solving, adblock, and other automated browsing features.

```shell
npm install puppeteer-extra
```

#### Stealth Plugin

Helps evade detection on sites that block bots.

```shell
npm install puppeteer-extra-plugin-stealth
```

```js
const puppeteer = require('puppeteer-extra')
const StealthPlugin = require('puppeteer-extra-plugin-stealth')

puppeteer.use(StealthPlugin())

;(async () => {
  const browser = await puppeteer.launch({ headless: true })
  const page = await browser.newPage()
  await page.goto('https://bot.sannysoft.com/')
  await page.screenshot({ path: 'stealth.png' })
  await browser.close()
})()
```

#### Recaptcha Plugin

Automatically detects and solves captchas with external services.

> NOTE: Untested by me.

```shell
npm install puppeteer-extra-plugin-recaptcha
```

### Example

```js
const puppeteer = require('puppeteer-extra')
const StealthPlugin = require('puppeteer-extra-plugin-stealth')
const RecaptchaPlugin = require('puppeteer-extra-plugin-recaptcha')

// 🔹 Use stealth
puppeteer.use(StealthPlugin())

// 🔹 Use reCAPTCHA solver (needs an API key from 2captcha/anticaptcha/etc.)
puppeteer.use(
  RecaptchaPlugin({
    provider: {
      id: '2captcha',              // also supports 'anticaptcha', 'capmonster'
      token: 'YOUR_2CAPTCHA_API_KEY' // 🔑 replace with your API key
    },
    visualFeedback: true // highlights captchas being solved
  })
)

;(async () => {
  const browser = await puppeteer.launch({ headless: false }) // run with head for debugging
  const page = await browser.newPage()

  // Go to a site with captcha
  await page.goto('https://www.google.com/recaptcha/api2/demo', { waitUntil: 'domcontentloaded' })

  // Solve captchas on the page
  const { captchas, solved, error } = await page.solveRecaptchas()
  console.log('captchas found:', captchas)
  console.log('solved:', solved)
  console.log('error:', error)

  // Submit form after captcha is solved
  await Promise.all([
    page.waitForNavigation(),
    page.click('#recaptcha-demo-submit') // button on the demo page
  ])

  console.log('Captcha solved and form submitted!')
  await browser.close()
})()
```
