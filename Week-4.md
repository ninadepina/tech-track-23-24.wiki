This week I started by crafting a new component that lets you switch between various map styles. I thought it would be a nice addition to my map, it adds interactivity but more importantly fun.

Next, I focused on the search functionality, a new component with an autocomplete feature. This allows you to search for destinations, and gives suggestions based on your input. Upon selecting a suggestion or hitting 'Enter', you swiftly 'fly' to the chosen location.

Last week I stumbled upon a performance issue related to fetching Schiphol destinations data. Initially, I got my Schiphol destinations from an API fetch, but the data received was both excessive and inaccurate. To address this, I transitioned to using a JSON file, derived from a web-scraped table. This gives me not only more accurate data but also significantly reduces the fetching time. 

In my previous minor I briefly touched upon web-scraping in node with the puppeteer library, and since I couldn't find a `csv` or `json` file with all Schiphol destinations and I knew web-scraping isn't much work I thought this would be the perfect way to use it.

```js
// scraping the Schiphol destinations
import puppeteer from 'puppeteer';

const scrapeDestinations = async (url) => {
    const browser = await puppeteer.launch({ headless: 'new' });
    const page = await browser.newPage();
    await page.goto(url, { waitUntil: 'domcontentloaded' });

    const data = await page.evaluate(() => {
        const items = document.querySelectorAll('li.rw-nested-list__item');
        const extractedData = [];

        items.forEach((item) => {
            const city = item.innerHTML.trim();

            extractedData.push({
                city: city
            });
        });

        return extractedData;
    });

    await browser.close();

    return data;
};

const urls = [
    'https://www.schiphol.nl/en/route-development/airport-facts/european-destinations/',
    'https://www.schiphol.nl/en/route-development/airport-facts/intercontinental-destinations/'
];

const scrapeAll = async () => {
    const promises = urls.map((url) => scrapeDestinations(url));
    const results = await Promise.all(promises);

    const combinedResults = [].concat(...results);
    return combinedResults;
};

export { scrapeAll };
```

The web-scraped data I then used to compare to my `airport-code@public.json` which contains coordinates for all airports. I compared the web-scraped city to the `json` file, and made a new array containing; iata (airport code), latitude, longitude and city name. This array is used to display dots on my map. Before having web-scraped data, I had an API I fetched from and that data I also put in an array, so I already had the code for that. 



