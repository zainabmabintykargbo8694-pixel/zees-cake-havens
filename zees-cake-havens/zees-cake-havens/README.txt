ZEE'S CAKE HAVENS - HOW TO RUN YOUR WEBSITE

1) SET UP YOUR CAKE LIST (Google Sheet)
 a. Create a Google Sheet. In row 1 type these headings exactly:
      cake | description | size | price | available
 b. Add one row for each cake AND size, e.g.
      Chocolate Cake | Rich fudge sponge | Small (6 inch) | 250000 | yes
      Chocolate Cake | Rich fudge sponge | Medium (8 inch) | 400000 | yes
 c. Add ONE row for the delivery fee: type  delivery  under "cake" and the fee under "price".
 d. To hide a cake or size for now, type  no  under "available".
 e. File > Share > Publish to web > choose this sheet and "Comma-separated values (.csv)" > Publish.
    Copy the link it gives you.
 f. Open config.js, paste the link between the quotes after sheetCsvUrl:  "" , save.
 After this, any change you make in the sheet shows on the website within a few minutes.
 Use plain numbers for prices (250000, not Le 250,000).

2) PUT IT ONLINE (free)
 a. Unzip this folder.
 b. Go to app.netlify.com/drop, log in, and drag the zees-cake-havens folder onto the page.
 c. Open the link Netlify gives you and test with a pretend order.
 To update the site later, drag the folder onto your project's Deploys page again.

3) ORDERS
 Customers press "Send order on WhatsApp" and the order opens in WhatsApp to +232 88 232 322.
 You confirm each order and arrange payment yourself. The site does not take payments.
 Your WhatsApp number is in config.js (international form, no + sign).
