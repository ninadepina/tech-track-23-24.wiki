Beginning of this week was mainly focussed on a problem I stumbled across. Since I'm new to sveltekit it took a little more time to fix than I'd liked to. The issue I had was that I wanted to fetch server-side on click of the user, but I didn't know how I could link my client-side and server-side, so that took a little while to find out. I ultimately fixed it by creating an additional route (`api/flights`) so that my client-side could make a fetch to that endpoint.

`api/flights/+server.js`
```js
// import of server-side fetch
import { fetchIata } from '$lib/fetchIata.js';

export const GET = async (request) => {
    const { searchParams } = new URL(request.url);
    const iata = searchParams.get('iata');

    const options = {
        status: 200,
        headers: {
            'Content-Type': 'text/plain'
        }
    };

    if (iata) {
        const data = await fetchIata(iata);

        if (data) {
            return new Response(JSON.stringify(data), options); 
        } else {
            return new Response('No data found', options);
        }
    } else {
        options.status = 400;
        return new Response('Missing "iata" parameter', options);
    }
};
```

In a different file I then can make a fetch to my just created endpoint:

`renderMap.js`
```js
const getIATAData = async (selectedIATA) => {
    const url = `/api/flights?iata=${selectedIATA}`;

    const res = await fetch(url);

    if (res.ok) {
        iataData = await res.text();
    }
};

map.on('click', 'other-dots', async (e) => {
    // more code

    await getIATAData(iata);

    // more code
});

```

When I got the functionality working, I also decided to change the styling (of displaying the fetched data) a bit. With changing it a bit, I mean I started with no styling so it probably change a lot.

![drawn sketch](https://github.com/ninadepina/tech-track-23-24/assets/89778503/58e6e439-ee80-448a-b2e0-5c8266ec214e)


![figma sketch](https://github.com/ninadepina/tech-track-23-24/assets/89778503/b6853d5d-32b3-476b-8f4c-1eb3b5e0f98a)

This week I also linked fetching coordinate data to my page. I previously fetched the data in my terminal once and kept it in a `json` file. Now, I still keep my data in that same `json` file, but the data gets refetched when a user joins the page AND the data in the file is older then a day (probably going to increase this timespan since the data won't change very often).