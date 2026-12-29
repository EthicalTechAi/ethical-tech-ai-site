# Ethical Tech AI website

The site at https://ethicaltechai.com.

## How it works
- Pages: `index.html` (home), `workshops.html` (bootcamp), `lessons.html` + `lesson-1.html`, `worksheets.html` + `worksheet-1.html`, `values.html`.
- All colors and layout are in `style.css`. Every page uses it.
- Hosted free on GitHub Pages from the `main` branch.
- `CNAME` points the site at ethicaltechai.com. Don't delete it. The domain is registered at GoDaddy; DNS isn't touched from here.

## How to update
1. Make changes on a new branch, not on `main`.
2. Open `index.html` in a browser to check it on phone and desktop sizes.
3. Open a pull request. Amber approves the preview, then it gets merged to `main`. The live site updates in a minute or two.
4. To undo a change, revert the pull request on GitHub.

## Adding a weekly lesson
1. Copy `lesson-1.html` to `lesson-2.html` and change the text.
2. Copy `worksheet-1.html` to `worksheet-2.html` and change the questions.
3. In `lessons.html` and `worksheets.html`, copy a card, point it at the new page, and put it at the top.

## Things to know
- Brand colors are at the top of the `<style>` block (`:root`).
- The bootcamp "Save My Seat" button is marked with a `SIGN-UP LINK` comment and goes to the Square checkout link.
- Brand voice: warm, clear, non-technical, honest about AI's benefits and risks. No robot or neon "AI" imagery.
- Don't add paid services, remove content, or change hosting/DNS without Amber's OK.

## Book sales (Build It. Own It. Launch It.)
- `book.html` is the sales page: $9.99 "Buy the Book" button (Square payment link) and a free-code box.
- Free code is set near the bottom of `book.html` (`var FREE_CODE = "FREE99";`). Change the word in quotes to change the code.
- In Square, set the payment link's "Redirect to a website after checkout" to `https://ethicaltechai.com/thank-you-book.html`.
- `thank-you-book.html` has the download button. The PDF lives in `books/`. The code works on trust: this repo is public, so the PDF can be found here by anyone who looks.

## Book sales (Your Business Roadmap)
- Same setup as the first book: `roadmap-book.html` is the sales page ($9.99, code `FREE99`), `thank-you-roadmap-book.html` has the download button.
- In Square, the payment link sends buyers to `https://ethicaltechai.com/thank-you-roadmap-book.html` after checkout.

## Book sales (Your 90-Day Marketing Plan)
- Same setup: `marketing-plan-book.html` is the sales page ($9.99, code `FREE99`), `thank-you-marketing-plan-book.html` has the download button.
- The Buy button is not on the page yet. When the Square link is ready, copy the button from `book.html`, and have Square send buyers to `https://ethicaltechai.com/thank-you-marketing-plan-book.html` after checkout.

## Book sales (Your First Website)
- Same setup: `first-website-book.html` is the sales page ($9.99, code `FREE99`), `thank-you-first-website-book.html` has the download button.
- The Buy button is not on the page yet. When the Square link is ready, copy the button from `book.html`, and have Square send buyers to `https://ethicaltechai.com/thank-you-first-website-book.html` after checkout.
