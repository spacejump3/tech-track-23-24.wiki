# Monday - barchart
Today we started using D3 and started with making a barchart. There are many D3 concepts which we went through. Most importantly selections and joins, which we were able to use to create a simple barchart.
```html
<script>
    let data = [30, 40, 10, 20, 60];

    d3.select('#barChart')
        .selectAll('rect')
        .data(data)
        .join('rect')
        .attr('x', (d,i) => (i*60))
        .attr('width', 50)
        .attr('y', (d) => (300 - d*5))
        .attr('height', (d) => (d*5))
        .text('h');
    })
</script>
```
![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/884755f3-1386-4d50-ab69-6456426924ce)


# Tuesday exercises
Today we had to do a small course on D3. It was definitely nice for practice, but I didn't feel like I really got super into it. At a certain point I started to not get how some stuff works and just ended up peeking at the solution instead of logically solving it myself. I definitely still have some trouble understanding how some of this D3 stuff works.

```html
<body>
  <script>
    const dataset = [12, 31, 22, 17, 25, 18, 29, 14, 9];

    const w = 500;
    const h = 100;

    const svg = d3.select("body")
                  .append("svg")
                  .attr("width", w)
                  .attr("height", h);

    svg.selectAll("rect")
       .data(dataset)
       .enter()
       .append("rect")
       .attr("x", (d, i) => i * 30)
       .attr("y", (d, i) => h - 3 * d )
 
       .attr("width", 25)
       .attr("height", (d, i) => 3 * d);
  </script>
</body>
```

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/f3ea1c84-438a-4349-89aa-c89eeef2c826)

# Wednesday - scales
Today we learned about scales. This is very handy (especially for my concept as well), so it was extremely valuable learning about this. Here I created a better version of the barchart using linear scales and a color scale. I also added an axis.

```html
<script>
    let data = [30, 40, 10, 20, 60];

    const dataLinearScale = d3.scaleLinear()
        .domain([0, 99])
        .range([0, 400])

    const dataColorLinearScale = d3.scaleLinear()
        .domain([0, 99])
        .range(['yellow', 'red'])

    let axis = d3.axisBottom(dataLinearScale)

    d3.select('#bottomAxis')
        .call(axis)

    d3.select('#barChart')
        .selectAll('rect')
        .data(data)
        .join('rect')
        .attr('y', (d,i) => (i*60))
        .attr('height', 50)
        .attr('width', d => dataLinearScale(d))
        .attr('fill', d => dataColorLinearScale(d))
    })
</script>
```

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/82a8e882-5372-4963-8f28-9d5d5af22ff1)

# Thursday
Today I was supposed to create a barchart using my own data, but sadly it didn't work. I'm able to log my data perfectly fine, but once I try to add it in a barchart I can't see anything. So this is definitely a point where I'll need some help to get it working properly

```html
<script>
    import { onMount } from 'svelte';
    import * as d3 from 'd3';

    onMount(async () => {
        d3.json('https://api.wiseoldman.net/v2/players/gloopt').then((d) => {
                console.log(d);
            });
    });
</script>

<h2>eindopdracht component</h2>

<svg width=1000>
    <g class='chart'></g>
</svg>
```

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/b0e39d50-1e52-4b6d-97a0-f672d1ac5fd3)
