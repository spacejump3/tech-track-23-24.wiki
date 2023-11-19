# Monday - Working asynchronously
Today we learned about working asynchronously in javascript. Normally code in JS gets executed from top to bottom. With asynchronous programming however, you can decide yourself when code gets executed. This is extremely useful for things like calling API's. This is because you always have to make sure your data has been received before you do anything with it. There are a couple ways of asynchronous programming:

## Callbacks
Async callbacks are functions that are specified as arguments when calling a function which will start executing code in the background. After the background code is finished running, it will call the callback function.

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/26dc5279-15b6-468a-8680-d6318a7b1dae)

This however, is not the best way to program. Well it is fine, but it's all handwritten by yourself and can get messy real quick. This is why there are functions that are made specifically to clean these lines of code up. The first one will be 'promises'.

## Promises
A promise object represents the completion or failure of an asynchronous operation and its resulting value. So a promise can either fail or succeed and nothing in between. Here's what a promise function can look like:

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/fac79674-67e7-4493-883a-c0d980e99815)

As you can see, the `.then` method allows code to be run exactly when you want it, regardless of where the function is written in the file.

## Async await
Async await is just a bit more cleaner version of promises. The function knows how to expect the possibility of the await keyword being used to invoke asynchronous code. It's a bit easier to read and write compared to promises.

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/76a28a9d-f57f-401e-8490-c094009eba3b)

# Thursday - Endproject progress

This week I was able to create a search bar. So now you are able to look up every player and see the statistics of their account.

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/bc77c21b-f9cf-41f1-8918-2fcba83144e6)

I also came across an issue which made it so that when you search for another user, the new chart would stack on top of the old one. A quick `svg.selectAll('*').remove();` makes sure the previous chart gets removed.

## API call
```js
<script>
    let formData = { name: 'gloopt' };

    // Fetch API data
    async function getData(name) {
      const response = await fetch(
        `https://api.wiseoldman.net/v2/players/${name}`
      );
      return await response.json();
    };
</script>
```

Normally at `let formData = { name: 'gloopt' };` the name would be empty, but since I have to check my chart often I like to have a preset username in there for quick use.

## Search bar code
```html
<html>
    <form on:submit={handleSubmit}>
        <label for='name'>Enter username</label>
        <input type='text' placeholder='First username...' id='name' bind:value={formData.name} />
        <input type='text' placeholder='Second username...' />
        <button type='submit'>Compare</button>
    </form>
</html>
```

Using `bind:value={formData.name}` I can type anything inside the text field and once I submit, it will be added to the API url.

## Barchart code
```js
<script>
    function generateChart(skillData) {
        const width = 800, height = 300;
        const margin = { top: 30, right: 30, bottom: 30, left: 30 };

        const svg = d3.select('svg')
        .attr('width', width)
        .attr('height', height);

        svg.selectAll('*').remove(); // remove the previous chart before creating a new chart

        const xScale = d3.scaleBand()
        .domain(['attack', 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22])
        .range([0, width - (margin.left + margin.right)]);

        const yScale = d3.scaleLinear()
        .domain([1, 99])
        .range([height - (margin.top + margin.bottom) * 2, 0]);

        svg.append('g')
        .attr('transform', 'translate('+ margin.top + ',' + margin.left +')')
        .selectAll('rect')
        .data(skillData)
        .enter()
        .append('rect')
            .attr('x', function(d, i) {
            return xScale(i);
            })
            .attr('y', function(d, i) {
            return yScale(d.level);
            })
            .attr('width', xScale.bandwidth())
            .attr('height', function(d, i) { 
            return height - (margin.top + margin.bottom) - yScale(d.level); 
            })
            .attr('fill', 'brown')
            .style('stroke', 'black')
            .style('stroke-width', 1);

        svg.append('g')
        .attr('transform', 'translate('+ margin.left +','+ (height - margin.top) +')')
        .call(d3.axisBottom(xScale)); 

        svg.append('g')
        .attr('transform', 'translate('+ margin.left +','+ margin.top +')')
        .call(d3.axisLeft(yScale));
    };
</script>
```

Obviously there's some cleaning up to do, especially at the `xScale` domain with all the numbers.

## Some thoughts...
I've been struggling a lot to get the basics done and we're already approaching week 5. My initial plan was to create a grouped barchart which shows stats from two players so you can compare both of them. But I'm worrying a bit I will get in time problems. I've already struggled with creating a single barchart, but now I have to make it grouped, which can cause some problems of its own. So my plan for now is to change the course of my project a small bit. I want to make a chart that is more interesting than a bar chart, and quicker to develop. Here's a quick mockup of an idea I had:

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/9a95542f-37d8-4240-8985-47a33f20c324)

So there would be one account showing every skill. The bigger the circle, the bigger the level. The color represents the ranking. Green being top 10k, yellow top 50k, orange top 100k and red >100k. If a skill is maxed it will get a bigger outline. And finally, you can hover over any of these circles to get specific info on that skill. Changing the player would show the circles animating to the right sizes.

I'm not 100% committed to doing this instead of the grouped barchart, but I'm REALLY considering it. This really does seem like a more interesting chart AND it's easier to make.


# Friday - Storytelling and GSAP
This friday we talked about storytelling and how to incorporate it into our projects. Specifically animation could help a lot with conveying a message. We also took a quick look at the GSAP library. GSAP offers a way to create incredible motion graphics for your webpage. I haven't touched it yet, but it's definitely something I want to try out!