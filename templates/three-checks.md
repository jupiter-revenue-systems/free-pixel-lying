# The 3 checks

The checkout tool is the truth. The ad account is a witness. Each check compares the witness to the truth.

The user sets "the line": how far off a number could be before they'd make a different choice about an ad. Use it below.

## Check 1: Counted once

Question: is each purchase counted one time?

- Compare ad purchases (number 6) with paid orders (number 1).
- Ads can only cause some of your orders. So ad purchases should never be higher than paid orders.

Colors:

- Red: ad purchases are higher than paid orders. Something is counting twice.
- Red: the thank-you page look (number 9) says the page can be opened without buying, or a reload sends the sale again.
- Yellow: ad purchases are higher than the orders the user believes came from ads (number 3), by more than the line.
- Yellow: Meta shows a warning about duplicate purchases (number 10).
- Green: none of the above.

Plain words for the report: "Your ads are taking credit for more sales than you made" or "Each sale looks like it's counted once."

## Check 2: Matched to an ad

Question: do the sales that came from ads show up as ad purchases?

- Compare ad purchases (number 6) with orders believed to be from ads (number 3).
- Look at number 5. Do orders show where the buyer came from?

Colors:

- Red: ad purchases are zero, or far below number 3, and the user is sure ads brought buyers. Sales are going missing on the way to Meta.
- Yellow: the gap is bigger than the line, or number 3 is only a guess, or orders don't show where the buyer came from.
- Yellow: Meta gives the Purchase event a low match quality label (number 10).
- Green: ad purchases are within the line of number 3, and orders show a source.

Plain words for the report: "Meta isn't hearing about some of your sales, so it can't learn who buys" or "Sales from ads are showing up as ad sales."

Note for the AI: some gap is normal. People see an ad on a phone and buy later on a laptop. Don't call a small gap broken.

## Check 3: Right value

Question: is the dollar amount Meta receives the real amount?

- Real average sale = total money in (number 2) divided by paid orders (number 1).
- Ad average sale = purchase conversion value (number 7) divided by ad purchases (number 6).
- Check the currency (number 8) is the one they sell in.

Colors:

- Red: the ad value is zero, or every purchase shows the same flat amount when real orders vary, or the currency is wrong.
- Yellow: the 2 averages differ by more than the line.
- Green: the 2 averages are within the line and the currency matches.

Plain words for the report: "Meta thinks your sales are worth a different amount than they are, so its return numbers are off" or "The amounts match."

## What you must not do

Don't explain how to repair any of this. Name what's broken, say what it means for ad choices, and say who should fix it. That's the whole check.
