# Chromium (Modded Edition)

📢 **Join our Telegram channel:** [@flathK](https://t.me/flathK)

Forked from [Sparticuz/chromium](https://github.com/Sparticuz/chromium) (MIT)

## Chromium for Serverless Platforms

Chromium binary tuned for serverless environments, providing only Chromium, the code required to decompress the Brotli package, and a set of predefined arguments tailored for serverless environments.

## Install

`puppeteer` ships with a preferred version of `chromium`. To determine which version you need, visit the Puppeteer Chromium Support page.

\`\`\`shell
npm install --save puppeteer-core@$PUPPETEER_VERSION
npm install --save-dev @seraphx/chromium@$CHROMIUM_VERSION
\`\`\`

## Usage

\`\`\`javascript
const puppeteer = require("puppeteer-core");
const chromium = require("@seraphx/chromium");

(async () => {
  const browser = await puppeteer.launch({
    args: chromium.args,
    executablePath: await chromium.executablePath(),
    headless: "shell",
  });

  const page = await browser.newPage();
  await page.goto("https://example.com");
  await page.screenshot({ path: "out.png" });
  await browser.close();
})();
\`\`\`

## API

| Method / Property                   | Returns           | Description                                   |
| ------------------------------------ | ------------------ | ---------------------------------------------- |
| `args`                                | `Array<string>`     | Recommended Chromium flags for serverless.     |
| `executablePath(location?: string)`   | `Promise<string>`  | Returns the path to the extracted binary.      |
| `setGraphicsMode`                     | `void`              | Enable/disable graphics stack (WebGL).         |

## License

MIT — see [LICENSE](./LICENSE)
