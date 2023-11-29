# Overview

Here is the final result! I've been struggling with making something, but I'm happy with this result! In the end I made a force directed graph which wasn't something on my mind at all until the final two weeks. I'm glad I changed my mind on what I wanted to make and I'm happy it worked out pretty good. Read more to see some explanations on how it works!

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/1e776ed1-569e-46e5-9006-911ac5416335)

## Visualization explained

This dataviz visualizes an Old School RuneScape account. You can type any account in (provided their total level is high enough) and you can see it visualized on this web app. You will see every single skill in the game represented as a node. Each of these skills will have different images, radii and colors depending on each level. They are also linked together and each link has an arrow pointing to another skill. The way this works is that every skill is in some way linked to another skill. Take for example the skill woodcutting. Woodcutting is used to get logs. Logs can be burned with the firemaking skill. You can cook fish using burned logs with the fishing and cooking skill. But logs are also used with the fletching skill to create arrows. Arrows are used in the ranging skill. The ranging skill can be used to level up the slayer skill etc etc. All these links show how each skill is interconnected and how they feed off each other. Lets go into some specifics:

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/e044d73d-33c7-48d4-b1e7-5ff18c5e705f)

You can search for a name yourself or use the drop down menu to check out some players. I made this drop down menu since not everybody knows a Runescape player. I specifically chose four which show a diverse range of account builds. One player in particular is even fully maxed out!

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/d67535d6-db54-4e54-a840-7df7d66ffb42)

When a player reaches 99 in a skill, the icon gets a yellow glow. 99 is the highest level a skill can go. However, you CAN still gain experience points past 99. For this reason I based the circle size on experience instead of level. This gives a far more accurate representation of the differences between levels. For reference: reaching level 92 means you are halfway to 99 in terms of experience (6.517.253 out of 13.034.431 experience). And experience will still gain up until 200.000.000. This is how the graph looks like if a player reaches 200.000.000 experience in every single skill:

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/1486058a-d9c2-4039-992c-c0bec6f57df9)

Normally I would fix this using scales and such, but I actually like what this says about this player: this player went so far as to go 15x the experience you normally get, which already takes an average of 150 hours for each skill. He went way to far and this visualization being this cluttered and full just shows exactly that. Since I like that it shows how these player are, and the fact that this type of account is exceedingly rare (48 accounts are maxed out like this as of now) I decided to leave it like this.

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/1bb6a443-19f0-4590-a293-2e7d6755fb36)

Hovering over a node gives specific info about that skill. It gives the name, experience and rank. The ranking is also visualized as a color on the circles. The higher the rank, the more green. The colors are based on the specific account which is being visualized. So if you have a red circle, it means it's low COMPARED to the rest of your skills.




## Code explained
```html
<script>
    import * as d3 from 'd3';

    const formData = { name: '' };

    // Fetch API data
    async function getData(name) {
        const response = await fetch(
            `https://api.wiseoldman.net/v2/players/${name}`
        );
        return await response.json();
    }

    // Fetch data on button press
    async function handleSubmit() {
        let data = await getData(formData.name);
        let skillData = Object.values(data.latestSnapshot.data.skills);

        skillData.shift(); // Remove the first datapoint

        // add imagePath to each node
        skillData = skillData.map((d, i) => ({
            ...d,
            imagePath: `/img/${i}.png`,
        }));

        generateChart(skillData);
    }
</script>
```

This first part is all about getting the data from the API. The variable ```formData``` is used so that the name that I type in the textfield is going to be added to the API url. In this way I can search for more than one player

```html
<script>
        const nodes = skillData.map((d, i) => ({
            id: i,
            level: d.level,
            metric: d.metric,
            rank: d.rank,
            experience: d.experience,
            imagePath: d.imagePath,
        }));
</script>
```

Here I create a variable ```nodes```. I change the data of the original JSON file to add an ID and images. I will use this later for my visualization.

```html
<script>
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

        const simulation = d3
            .forceSimulation(nodes)
            .force('link', d3.forceLink(links).id((d) => d.id).distance(150))
            .force('charge', d3.forceManyBody().strength(-170))
            .force('center', d3.forceCenter(500, 500));

        const svg = d3.select('svg');

        // remove svg if new chart is generated
        svg.selectAll('*').remove();
</script>
```

With this code I start actually creating the visualization. In particular, I'm making a force directed graph. With these three forces (link, charge center) I build the foundation of the force directed graph. With link I can select the variable I made called ```links```. These use the ID's of each datapoint to say which links should target which. With charge I can adjust the strength of each node. Should they repel or attract each other? With center I define where the center of gravity is. And x and y values are based on my svg width and height. And at last I have a small line of code which removes the svg if the ```generateChart()``` function is called. This makes sure that the graphs don't get stack each time the function is called.

```html
<script>
        // link styling
        const link = svg
            .selectAll('line')
            .data(links)
            .enter()
            .append('line')
            .attr('stroke', '#FFF2')
            .attr('stroke-width', 2)
            .attr('marker-end', 'url(#end)');

        // adding arrows
        svg.append('defs')
            .selectAll('marker')
            .data(['end'])
            .enter()
            .append('marker')
            .attr('id', (d) => d)
            .attr('viewBox', '0 -5 10 10')
            .attr('refX', 50) // Controls the distance from the end of the line to the arrowhead
            .attr('refY', 0) // Controls the vertical offset
            .attr('markerWidth', 6)
            .attr('markerHeight', 6)
            .attr('orient', 'auto')
            .attr('fill', 'grey')
            .append('path')
            .attr('d', 'M0,-5L10,0L0,5');
</script>
```

These two d3 chains are for the links. The upper one is the actual link itself, the lower one are the arrows in between. I want to add the arrows in particular because it actually shows which node is the source and which is the target. 


```html
<script>
        const sqrtScale = d3
        .scaleSqrt()
        .domain([0, d3.max(nodes, (d) => d.experience)])
        .range([5, 100]);

        const rankCol = d3
            .scaleLinear()
            .domain([0, d3.max(nodes, (d) => d.rank)])
            .range(['#7fde50', '#802c22']);
</script>
```

These are two scales I'm using. The first one makes sure the circles are appropriately scaled. I use a domain from 0 to whatever the max experience a player has. The range is from 5 to 100 so the circles won't get too big.

The second one is about the ranking. Here basically the same thing happens, except this time I'm using a color range from green to red.

```html
<script>
        const node = svg
            .selectAll('g')
            .data(nodes)
            .enter()
            .append('g')
            .call(
                d3
                    .drag()
                    .on('start', (event, d) => dragstarted(event, d))
                    .on('drag', (event, d) => dragged(event, d))
                    .on('end', (event, d) => dragended(event, d))
            );
</script>
```

This is the code for the nodes / circles. I add a group so I can keep adding stuff to it whenever I need. I also call the drag function which will be explained later...

```html
<script>
        node.append('circle')
            .attr('r', (d) => sqrtScale(d.experience))
            .attr('fill', (d) => rankCol(d.rank))
            .attr('visibility', 'visible')
            .on('mouseover', function () {
                d3.select(this.parentNode)
                    .selectAll('text')
                    .attr('visibility', 'visible')
                    .style('fill', 'white')
                    .style('text-shadow', '.1em .1em .1em #000');

                d3.select(this)
                    .style('stroke', 'white')
                    .style('stroke-width', 2);
            })
            .on('mouseout', function () {
                d3.select(this.parentNode)
                    .selectAll('text')
                    .attr('visibility', 'hidden')
                    .style('fill', '#FFF1')
                    .style('text-shadow', 'none');

                d3.select(this).style('stroke', 'none');
            });

        node.append('image')
            .attr('xlink:href', (d) => d.imagePath)
            .attr('x', (d) => -sqrtScale(d.experience) / 2)
            .attr('y', (d) => -sqrtScale(d.experience) / 2)
            .attr('width', (d) => sqrtScale(d.experience))
            .attr('height', (d) => sqrtScale(d.experience))
            .style('image-rendering', 'crisp-edges')
            .style('filter', function (d) {
                if (d.level >= 99) {
                    return 'drop-shadow(0px 0px 1px yellow) drop-shadow(0px 0px 1px yellow) drop-shadow(0px 0px 1px yellow) drop-shadow(0px 0px 1px yellow)';
                } else {
                    return 'none';
                }
            })
            .on('mouseover', function () {
                d3.select(this.parentNode)
                    .selectAll('text')
                    .attr('visibility', 'visible')
                    .style('fill', 'white')
                    .style('text-shadow', '.1em .1em .1em #000');

                d3.select(this.parentNode)
                    .select('circle')
                    .style('stroke', 'white')
                    .style('stroke-width', 2);
            })
            .on('mouseout', function () {
                d3.select(this.parentNode)
                    .selectAll('text')
                    .attr('visibility', 'hidden')
                    .style('fill', '#FFF1')
                    .style('text-shadow', 'none');

                d3.select(this.parentNode)
                    .select('circle')
                    .style('stroke', 'none');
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

All this code is adding onto the node variable. I add the circles, images and the tooltips. I use a couple small formula's as well too keep everything center regardless of size. When a skill has a level of 99, I make sure the image has a glow. When I hover over a node, the text becomes visible and a stroke appears on the circles.

```html
<script>
        simulation.on('tick', function () {
            link.attr('x1', (d) => d.source.x)
                .attr('y1', (d) => d.source.y)
                .attr('x2', (d) => d.target.x)
                .attr('y2', (d) => d.target.y);

            node.attr('cx', (d) => d.x).attr('cy', (d) => d.y);

            node.attr('transform', (d) => `translate(${d.x},${d.y})`);
        });
</script>
```

This code makes sure the positions of the links and node are where they are supposed to be at each iteration (tick) of the simulation.

```html
<script>
        function dragstarted(event, d) {
            if (!event.active) simulation.alphaTarget(0.3).restart();
            d.fx = d.x;
            d.fy = d.y;
        }

        function dragged(event, d) {
            d.fx = event.x;
            d.fy = event.y;
        }

        function dragended(event, d) {
            if (!event.active) simulation.alphaTarget(0);
            d.fx = null;
            d.fy = null;
        }
</script>
```

These three functions makes sure every part of the drag interaction (starting, dragging and stopping) works as intended. ```dragstarted``` is called when you start clicking and dragging a node. ```dragged``` keeps getting called while your still dragging a node, continuously updating the position of the node depending on where you drag it. ```dragended``` gets called when the mouse is released. It stops the forces and thus stops the updating of positions.