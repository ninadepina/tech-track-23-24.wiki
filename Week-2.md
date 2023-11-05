This week I started by setting up my project. I'm using node and sveltekit. I've worked with node a lot before, and have touched sveltekit briefly once (see [here](https://github.com/ninadepina/git-grimoire/)). My knowledge of the sveltekit basics made it very easy to set up this project.

The rest of the week I played around with my API and worked on showing the fetched data on a map using [Mapbox](https://github.com/ninadepina/tech-track-23-24/wiki/Mapbox). I first fetched city names from the api, then with those city names I fetched the corresponding coordinates. This data I put into a `.json` file so I could access it quicker, because the whole fetching process takes a minute (and the data doesn't change very often). Using Mapbox and d3 I displayed the data on a map.

I wanted to display the data in dots and in lines but not simultaneously. I struggled a bit on how I could let the user decide how the data was displayed without reloading the whole page. Luckily I found an example on [how to toggle layers](https://docs.mapbox.com/mapbox-gl-js/example/toggle-layers/), this was a really good starting point.

This week I also split up my code into components, mainly because it's easier to read this way and the code can be reused an infinite number
of times without rewriting/copying the code.

## Exercises

The homework assignments for this week were to research APIs/data sources for the project. You can read my research on data sources/APIs [here](https://github.com/ninadepina/tech-track-23-24/wiki/Possible-APIs).

## 'Finding Visualizations' (article) by Curran Kelleher

"Datavis 2020 Episode 3 – Finding Visualizations," discusses various platforms for discovering data visualizations. The article highlights several sources, including Reuters Graphics, The Upshot from The New York Times, The Pudding, FiveThirtyEight, FlowingData, and more. Each platform has its unique characteristics and content styles, making it a valuable resource for data enthusiasts and visualization enthusiasts.

**All platforms:**

- Reuters Graphics: Offers frequent updates on data visualizations related to current events, with a scrollable format for interactive presentations.

- The Upshot (New York Times): Known for producing a substantial quantity of interactive data visualizations.

- The Pudding: A digital publication that explains cultural ideas through visual essays.

- FiveThirtyEight: Provides a wide range of data visualizations with a distinct brand style and frequent updates.

- FlowingData: A blog that curates data visualizations from around the web, updated regularly.

- Data is Beautiful: A crowd-sourced, continuously updated list of existing data visualizations.

- Information is Beautiful Awards: An annual awards ceremony recognizing aesthetically pleasing and highly curated visualizations in different categories.

- Quartz: Publishes both articles about data visualization and features data visualizations.

- Graphic Detail (The Economist): Offers daily visualizations and detailed print pieces.

- #dataviz on Twitter: A place to discover new releases and shared visualizations.

In addition to these platforms, the article also mentions places to find D3.js implementations, such as Blockbuilder and Observable, which provide code examples and interactive visualizations for study and use.