# Monday - Geospatial data
If you want to create maps, you'll have to work with geospatial data. Most of the time that comes in the form of a GeoJSON file. 

![Untitled](https://github.com/spacejump3/tech-track-23-24/assets/112871518/1405fdd9-943b-4fc3-9d42-e59d4d9fa03d)

If you get a GeoJSON file with some good data, you can do some fun stuff with it. You can create heatmaps, specific points on a map, routes and much more. But the way you showcase this is also a different story...

## Map projections

Because the world is a sphere, it can be difficult to project the world onto a 2D plane, like a computer screen. In fact, it's impossible to do this. The maps you see on google maps or heck, even in your classroom wall is actually not an accurate representation of the world. Instead it gets as close as it can get. The most famous projection, the one you most likely see in your classroom, is called the mercator projection. But there are many, many more projections which you can choose from:

<img width="1063" alt="8ssm7hfbeko21" src="https://github.com/spacejump3/tech-track-23-24/assets/112871518/01650c83-cbef-4e96-8420-f7fba6da32fd">

Make sure you choose a map projection which best fits your goals and target group.

## API's
You can use API's for your data visualization too. Google maps for example has an API where you can add a widget of Google Maps. You can create custom colors maps, add pins. Leaflet is another option to do some of the same things. Sadly, in neither of these cases do you have the option to just focus on one part of the map. You can't customize your own earth projection either. So for a quick map it's very useful, but if you really want to specifically focus on one country and make it very interactive, you might want to use GeoJSON + D3 instead.

# Wednesday - Date objects

Using dates on a website can be a pain. You have to think about different time zones, different ways of displaying time (24 hour clock or AM and PM). There are even cultures which adopt wildly different data formats, so you have to think carefully of how you want to showcase dates and time on your website. 

In Javascript, the way date and time is calculated is very interesting. Javascript represents the date and time by counting the milliseconds since 1-1-1970 at 00:00. From there it's able to translate those milliseconds to an understandable date format.

```js
Date.now();

const today = new Date();

today.toString();

const tomorrow = new Date ('2023-11-28')

tomorrow.toString();

const aDate = new Date (2023, 11, 28);

aDate.toString();

tomorrow.getTime() - today.getTime();

console.log(tomorrow.getTime() - today.getTime())

console.log(today)
```

# Friday - Deployment and Guest speaker

## Deployment
There are a couple different ways to deploy your webpage. We can use the good old oege, but there are also other ways. Github for example offers a way to deploy your repositories with Github Pages. Github Pages definitely works and it's easy, but Vercel offers a much better way to test your webpages. You can have multiple deployments and even link it to Github so that every time you push some changes, your website gets updated.

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/5413cd49-bd45-4b44-b230-9a08b4bc9146)

## Guest speaker
Today Daniël Staal from Climate Adaptation Services (CAS) came over to talk about his way of creating visualizations with D3 and Svelte. His company mostly works on visualizations regarding climate. 

He uses D3 + Svelte in a slightly different way that we're used to. We use D3 the way it's originally used, by constantly chaining functions back to back with `.select`, `.append`, `.attr` etc. Daniël utilizes Svelte a bit more by writing most of the chart code in the html instead of the JavaScript. This is a much more intuitive way of writing charts and works great with D3. The downside of this is that it's very limiting of what you can do. Making simple barcharts or linecharts is perfect for this, but once you want to create something more complex and involved, you'd have to use traditional D3. 

Below is an example of a project Daniël did for CAS:

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/f6f6bb11-aa2f-4d84-9aea-8fa9a3c44137)

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/9d32be0b-4812-4d88-908c-ef0d9ecee568)

# Project progress
The final week is approaching, and I'm happy to say I finally feel like I'm making something I'm very proud of! Below is a screenshot of my progress:

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/a2f0b6e9-7af1-4eff-b68c-8b7f0a3e777f)

So, let's break it down:

I removed the barchart and instead went for a force directed graph, in this case a network graph. Force directed basically means every data point or node which gets visualized has gravity and can get either attracted or repelled to other nodes. Every node is a skill. The radius of the node indicates how much experience points you have (bigger = more experience points). If the skill icon has a yellow glow around it, it means the skill is maxed (level 99 or 13.034.431 experience points). The color of the node indicates the rank of your skill (green = higher rank). Hovering over a node shows extra information like the name, level and rank of that particular skill. 

There are also links with arrows between certain nodes. These links show how each skill feeds into the other skills. For example: woodcutting chops wood. You can use that wood to fletch arrows (fletching skill) and use those arrows to attack enemies (ranged and slayer skill). But wood can also be used to make fires (firemaking skill). You can use fire to cook the fish (cooking skill) you caught from the fishing skill. So this is also a visualization which shows how every skill in the game is interconnected with each other.

## The code

```html
<script>
    function generateChart(skillData) {
        const links = [
            { source: 18, target: 20 },
            { source: 18, target: 1 },
            { source: 18, target: 5 },
            { source: 18, target: 10 },
            { source: 18, target: 19 },
            { source: 18, target: 13 },
            { source: 14, target: 13 },

            { source: 16, target: 20 },
            { source: 20, target: 6 },

            { source: 6, target: 1 },
            { source: 6, target: 18 },

            { source: 0, target: 18 },
            { source: 0, target: 1 },
            { source: 0, target: 2 },
            { source: 0, target: 3 },

            { source: 10, target: 7 },
            { source: 11, target: 7 },
            { source: 8, target: 11 },
            { source: 8, target: 9 },
            { source: 8, target: 22 },

            { source: 9, target: 4 },
            { source: 4, target: 18 },
            { source: 12, target: 4 },
            { source: 21, target: 12 },
            { source: 19, target: 21 },
            { source: 17, target: 19 },
            { source: 19, target: 15 },
            { source: 19, target: 21 },
        ];
</script>
```

Here I create an array of objects with sources and targets which I can use to create links between nodes. Each number is the ID of a skill.

```html
<script>
        const nodes = skillData.map((d, i) => ({ 
            id: i, 
            level: d.level, 
            metric: d.metric, 
            rank: d.rank, 
            experience: d.experience,
            imagePath: d.imagePath 
        }));

        console.log(nodes);

        const simulation = d3.forceSimulation(nodes)
            .force('link', d3.forceLink(links).id(d => d.id).distance(150))
            .force("charge", d3.forceManyBody().strength(-170))
            .force("center", d3.forceCenter(500, 500));
</script>
```

With the const `nodes` I can change the JSON object I receive. I do this because I need to add an id for the links, but also an image for each skill.


```html
<script>
        const node = svg.selectAll("g")
            .data(nodes)
            .enter().append("g")
            .call(d3.drag()
                .on("start", (event, d) => dragstarted(event, d))
                .on("drag", (event, d) => dragged(event, d))
                .on("end", (event, d) => dragended(event, d))
            );

        function dragstarted(event, d) {
            if (!event.active) simulation.alphaTarget(0.3).restart();
            d.fx = d.x;
            d.fy = d.y;
        };

        function dragged(event, d) {
            d.fx = event.x;
            d.fy = event.y;
        };

        function dragended(event, d) {
            if (!event.active) simulation.alphaTarget(0);
            d.fx = null;
            d.fy = null;
        };
</script>
```

This code makes sure I can drag and drop each node whenever I please.

```html
<script>
        const sqrtScale = d3.scaleSqrt()
            .domain([0, d3.max(nodes, (d) => d.experience)])
            .range([5, 100]);

        const rankCol = d3.scaleLinear()
            .domain([0, d3.max(nodes, (d) => d.rank)])
            .range(['#7fde50', '#802c22']);

        node.append("circle")
            .attr('r', (d) => sqrtScale(d.experience))
            .attr('fill', (d) => rankCol(d.rank))
            .attr('visibility', 'visible')
            .on("mouseover", function() {
                d3.select(this.parentNode).selectAll('text').attr('visibility', 'visible')
                    .style("fill", "white")
                    .style('text-shadow', '.1em .1em .1em #000')

                d3.select(this)
                    .style('stroke', 'white')
                    .style('stroke-width', 2)
            })
            .on("mouseout", function() {
                d3.select(this.parentNode).selectAll('text').attr('visibility', 'hidden')
                    .style("fill", "#FFF1")
                    .style('text-shadow', 'none')

                d3.select(this)
                    .style('stroke', 'none')
            });

        node.append("image")
            .attr('xlink:href', (d) => d.imagePath)
            .attr('x', (d) => -sqrtScale(d.experience) / 2)
            .attr('y', (d) => -sqrtScale(d.experience) / 2)
            .attr('width', (d) => sqrtScale(d.experience))
            .attr('height', (d) => sqrtScale(d.experience))
            .style('image-rendering', 'crisp-edges')
            .style('filter', function(d) {
                if(d.level >= 99) {
                    return 'drop-shadow(0px 0px 1px yellow) drop-shadow(0px 0px 1px yellow) drop-shadow(0px 0px 1px yellow) drop-shadow(0px 0px 1px yellow)'
                } else {
                    return 'none'
                }
            })
            .on("mouseover", function() {
                d3.select(this.parentNode).selectAll('text').attr('visibility', 'visible')
                    .style("fill", "white")
                    .style('text-shadow', '.1em .1em .1em #000')

                d3.select(this.parentNode).select('circle')
                    .style('stroke', 'white')
                    .style('stroke-width', 2)
            })
            .on("mouseout", function() {
                d3.select(this.parentNode).selectAll('text').attr('visibility', 'hidden')
                    .style("fill", "#FFF1")
                    .style('text-shadow', 'none')

                d3.select(this.parentNode).select('circle')
                    .style('stroke', 'none')
            });

        node.append('text')
            .text((d) => `Skill: ${d.metric}`)
            .attr('dy', (d) => sqrtScale(d.experience) + 15)
            .attr('text-anchor', 'middle')
            .attr('fill', '#FFF1')
            .attr('visibility', 'hidden');

        node.append('text')
            .text((d) => `Level: ${d.level}`)
            .attr('dy', (d) => sqrtScale(d.experience) + 30)
            .attr('text-anchor', 'middle')
            .attr('fill', '#FFF1')
            .attr('visibility', 'hidden');

        node.append('text')
            .text((d) => `Rank: ${d.rank}`)
            .attr('dy', (d) => sqrtScale(d.experience) + 45)
            .attr('text-anchor', 'middle')
            .attr('fill', '#FFF1')
            .attr('visibility', 'hidden');
</script>
```
All the above code is everything you can see on the screen. The images, circles and tooltips. I use scales to make sure whatever account is being viewed, all the circles will stay a reasonable size as well as being proportionally correct. I also use an if statement for when a skill is 99.

So I feel like I'm mostly done here, but there are still a few things I would like to work on if possible:

Visualization:
* Add a legend
* Add a dropdown menu of players to choose from
* Tooltip in front of other circles

Code:
* Clean my code!! (double quotes to single, remove unnecessary div's, more comments etc.) Probably with the use of prettier.