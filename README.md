# Social Ecology for Kids - data

The stories, rhymes, lessons and activities for the Social Ecology for Kids page on authormasoncarter.com live here as JSON. The Blogger page fetches them through jsDelivr, so the page stays light and fast.

## Files

- `index.json` - the list of tabs and which file each tab loads.
- `critical.json`, `rhymes.json`, `commune.json`, `ecology.json`, `stories.json`, `printables.json`, `ethics.json` - one file per tab, each holding that tab's items.

## How to add a new story or rhyme

1. Open the tab file it belongs to (for example `stories.json` for a new fairy tale).
2. Add a new item to its `items` list, following the same shape as the others: `id`, `title`, `age` (6-8, 9-11 or 12+), `type` (lesson, rhyme, story or activity), `blocks` (paragraphs, try-this boxes, steps or rhyme lines) and a `cover` (a 300 by 450 SVG book cover).
3. Commit the change.

## How to add a whole new tab

1. Create a new `<name>.json` file in the same shape as the other tab files.
2. Add one line for it in `index.json`.

## After every change

jsDelivr caches the files, so after editing, open this link to clear the cache for the file you changed (replace FILENAME with the file name):

https://purge.jsdelivr.net/gh/Mushahid7734/social-ecology-kids@main/FILENAME

The page picks up the new content within a few minutes.
