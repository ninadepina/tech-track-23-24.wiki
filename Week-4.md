This week I started by crafting a new component that lets you switch between various map styles. I thought it would be a nice addition to my map, it adds interactivity but more importantly fun.

Next, I focused on the search functionality, a new component with an autocomplete feature. This allows you to search for destinations, and gives suggestions based on your input. Upon selecting a suggestion or hitting 'Enter', you swiftly 'fly' to the chosen location.

## Web-scraping

Last week I stumbled upon a performance issue related to fetching Schiphol destinations data. Initially, I got my Schiphol destinations from an API fetch, but the data received was both excessive and inaccurate. To address this, I transitioned to using a JSON file, derived from a web-scraped table. This gives me not only more accurate data but also significantly reduces the fetching time. 

In my previous minor I briefly touched upon web-scraping in node with the puppeteer library, and since I couldn't find a `csv` or `json` file with all Schiphol destinations and I knew web-scraping isn't much work I thought this would be the perfect way to use it.

```js
// scraping the Schiphol destinations
import puppeteer from 'puppeteer';
import fs from 'fs/promises';

const start = async () => {
    const browser = await puppeteer.launch({ headless: 'new' });
    const page = await browser.newPage();
    await page.goto('https://www.schipholairport.eu/flights.shtml', {
        waitUntil: 'domcontentloaded'
    });

    const data = await page.evaluate(() => {
        const items = document.querySelectorAll('div.data3.alone .item');
        const extractedData = [];

        items.forEach((item) => {
            const city = item.querySelector('.col1 span');
            const iata = item.querySelector('.col2 span');
            const operator = item.querySelector('.col3 span');

            if (city && iata) {
                const cityText = city.textContent.trim().replace('Airport', '');
                const iataText = iata.textContent.trim();
                const operatorText = operator.textContent.trim().replace(' and', ',');

                extractedData.push({
                    city: cityText,
                    iata: iataText,
                    operator: operatorText
                });
            }
        });

        return extractedData;
    });

    await browser.close();

    const filePath = 'static/destinations.json';
    await fs.writeFile(filePath, JSON.stringify(data, null, 2));
}

start();
```

