---
name: ui-screenshots
description: How to test a page in the browser with Playwright and save screenshots for review
roles: [implementer, tester]
---
# Browser tests with screenshots

The person approving the change sees the screenshots your tests save, under the acceptance
criterion each one shows. Make them show the right thing.

1. **Find how the project runs the page for tests.** Read `playwright.config.*`: its `webServer`
   starts the app (usually a demo or test mode with sample data, no outside services) and its
   `testDir` says where browser tests go. Don't start a second server; the config does it.
2. **Find the screenshots folder.** It is `verify.screenshots` in `.factory/factory.yaml` (for
   example `.factory-screenshots`). If the project has a helper for it (such as `shot()` in
   `e2e/shots.ts`), use that.
3. **Drive the page as a person would.** `page.getByLabel('Your email').fill(...)`,
   `page.getByRole('button', { name: 'Find my bookings' }).click()`.
4. **Wait for the state, then take the picture.** First wait for what proves the page has settled,
   then save the screenshot, then make the assertions that could fail:

   ```ts
   await expect(page.getByRole('status')).toBeVisible();          // the page has settled
   await page.screenshot({ path: '.factory-screenshots/criterion-2-cancel-confirmed.png', fullPage: true });
   await expect(page.getByRole('status')).toContainText('Cancelled');
   ```

   If the expected element never comes, take the screenshot anyway in a `finally`, so a failing run
   still shows what was there.
5. **Name each screenshot after the criterion it shows:** `criterion-<number>-<a-few-words>.png`,
   with the number from the spec's acceptance criteria. Other screenshots get a plain name
   (`bookings-list.png`). One state per screenshot; a few good ones beat many.
6. **Keep them stable.** Use the sample data and fixed viewport the config gives; don't depend on
   the current time to the minute, random data or animations.
7. **Run the whole test command** before finishing, and check the screenshots exist and show what
   you meant. Never commit them.
