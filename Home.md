# Usage example for fixtures dataLayer and collects_ga4

```js
import { test, expect } from '@lcrespilho/playwright-fixtures'
import { previewGTM, enableGADebug } from '@lcrespilho/playwright-utils'

test.beforeEach(async ({ context }) => {
  // blocks GA4 to avoid dirtying reports. Optional
  await context.route(/google.*collect/, route => route.abort())

  // Enables GTM Preview. I suppose you use GTM also... This may be interesting to you.
  // await previewGTM(
  //   context,
  //   'https://tagassistant.google.com/?hl=en&utm_source=gtm#/?source=TAG_MANAGER&id=GTM-WRKNVS&gtm_auth=KUoWHgf-EdG1aI3bna9vMg&gtm_preview=env-4557&cb=1866977805344316'
  // )

  // Enables GA4 Debug on console. Optional, but insightful. Just look at the console.
  // It shows a lot of information if you are using a Google Tag on the page.
  await enableGADebug(context)
})

test('Detecting dataLayer.push', async ({ page, dataLayer }) => {
  await page.goto('https://louren.co.in/datalayer-push-example.html')

  const [_, dlObject] = await Promise.all([
    page.getByRole('button', { name: 'Push to DataLayer' }).click(),
    dataLayer.waitForMessage({
      timeout: 4000,
      timeoutMessage: 'timeout waiting for DL event',
      // Internaly, matchObject uses expect.toMatchObject (https://playwright.dev/docs/api/class-genericassertions#generic-assertions-to-match-object)
      // There are a couple more validators you can choose, but this one is what I use 100% of the time.
      matchObject: {
        event: 'button_click',
        buttonName: 'Push to DataLayer',
        timestamp: expect.any(Number),
        customData: {
          category: 'user_interaction',
          action: 'button_click',
          label: 'example_button',
        },
      },
    }),
  ])

  console.log('DL object:', dlObject)
  // Outputs:
  //
  // DL object: {
  //   event: 'button_click',
  //   buttonName: 'Push to DataLayer',
  //   timestamp: 1744987814417,
  //   customData: {
  //     category: 'user_interaction',
  //     action: 'button_click',
  //     label: 'example_button'
  //   },
  //   _perfNow: 976
  // }
})

test('Detecting GA4 event', async ({ page, collects_ga4 }) => {
  await page.goto('https://louren.co.in/datalayer-push-example.html')

  const [_, ga4Hit] = await Promise.all([
    page.getByRole('button', { name: 'Trigger GA4 Event' }).click(),
    collects_ga4.waitForMessage({
      timeout: 7000, // since GA4 events can be batched for some seconds before sent to the network
      timeoutMessage: 'timeout waiting for GA4 event',
      regex: /en=some_event.*&ep.param1=some_value/,
    }),
  ])

  console.log('GA4 hit:', ga4Hit)
  // Outputs something similar to this:
  // https://www.google-analytics.com/g/collect?v=2&tid=G-1231231234&gtm=45je54h0h2za200&_p=1744988133683&gcd=13l3l3l3l1l1&npa=0&dma=0&tag_exp=101509156~102803279~102813109~102887800~102926062~103027016~103051953~103055465~103077950~103106314~103106316&cid=1453950333.1744988134&ul=en-us&sr=800x600&uaa=x64&uab=64&uafvl=Chromium%3B134.0.6998.35%7CNot%253AA-Brand%3B24.0.0.0%7CHeadlessChrome%3B134.0.6998.35&uamb=0&uam=&uap=Windows&uapv=10.0&uaw=0&are=1&frm=0&pscdl=noapi&_eu=AAAAAAI&_s=2&sid=1744988134&sct=1&seg=0&dl=https%3A%2F%2Flouren.co.in%2Fdatalayer-push-example.html&dt=DataLayer%20Push%20Example&en=some_event&_ee=1&ep.param1=some_value&_et=46&tfd=5989
})
test.afterEach(async ({ context }) => await context.close())

```