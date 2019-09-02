# Tips集

* [Puppeteerのセットアップから使い方まで〜ブラウザ操作の自動化〜 - Qiita](https://qiita.com/kanoe/items/9043a81d28a1b733b2e2)
* [puppeteerでスクレイピング - Qiita](https://qiita.com/tomi_linka/items/a68cf7840c3da002c6e0)
* [Puppeteerでできることまとめ | GMOアドパートナーズグループ TECH BLOG byGMO](https://techblog.gmo-ap.jp/2018/12/28/puppeteer%E3%81%A7%E3%81%A7%E3%81%8D%E3%82%8B%E3%81%93%E3%81%A8%E3%81%BE%E3%81%A8%E3%82%81/)

# ページ遷移方法

これが一番安定した

* [Puppeteerで次ページへの遷移を待つ - Qiita](https://qiita.com/hnw/items/a07e6b88d95d1656e02f)

```typescript
// 確認ページ
{
    try {
    let pagePromiss = page.waitForNavigation({
        timeout: 60000,
        waitUntil: "domcontentloaded"
    });
    await page.click("#confirm-modal");
    await pagePromiss;
    this.debug_print(page, "screenshot4.png");
    } catch (e) {
    await browser.close();
    throw new ObentOrderError("確定失敗", page);
    }
}
```