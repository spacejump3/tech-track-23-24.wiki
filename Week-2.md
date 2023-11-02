# Concept research and ideas
It is the beginning of week 2 and it's time to start thinking about what kind of visualization I want to create. It is important to me that I choose a subject I'm interested in, because I will get extremely bored if I don't. This is why my first instincts are doing something related to games or aviation. Of course it's also important that I choose something that is doable within 5 weeks. It's not smart to bite more than I can chew. I will conduct some research and see if I can find anything interesting/doable.

## Initial research
First thing I did was look up some API's from the github public API list these are the most interesting ones I could find:
* <a href='https://thespacedevs.com/'>Launch library</a> - Previous and upcoming space launches
* <a href='http://www.omdbapi.com/'>Open movie database</a> - Movie information
* <a href='https://developer.schiphol.nl/login'>Schiphol Airport</a> - Flight information, gate changes, delays etc.
* <a href='https://www.ns.nl/reisinformatie/ns-api'>NS API</a> - Train station list, departure times, delays, malfunctions etc.
* <a href='https://dev.twitch.tv/docs/api/'>Twitch API</a> - Twitch streamer information
* <a href='https://docs.wiseoldman.net/'>Wise Old Man</a> - Old School Runescape player information, player types, records.

## Dataset findings
Here are some datasets I found from CBS:
* <a href='https://opendata.cbs.nl/statline/portal.html?_la=nl&_catalog=CBS&tableId=37296ned&_theme=61'>Population in the Netherlands</a>
* <a href='https://opendata.cbs.nl/statline/portal.html?_la=nl&_catalog=CBS&tableId=83676NED&_theme=182'>Spendings</a>
* <a href='https://opendata.cbs.nl/statline/#/CBS/nl/dataset/03753/table?ts=1698787394290'>Education</a>

## Interesting visualizations

### Who's in your wallet?
<a href='https://pudding.cool/2022/04/banknotes/'>![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/0471ea90-7f0f-4b58-ae6a-0883c7bd6fbf)</a>
What I like about this one is that it's a visually pleasing and nice experience. It's not super interactive, but you do get lost in the story and interesting tidbits along the way.

### A month of citibike
<a href='https://projects.newyorker.com/story/citi-bike.html'>![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/9062c7e6-c9bd-488c-96cc-29c824f2c5f6)</a>
I enjoy the simplicity of this visualization and the multiple options you have. It's very clear and overall a nice visualization.

### Visual guide to EuroVision
<a href='https://www.reuters.com/graphics/MUSIC-EUROVISION/dwpkdykkzvm/'>![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/31a98f2b-90e6-4acc-bb18-fc29a98daea9)</a>
I like how creative this one is. Interactivity wise it's quite simple but still very effective.

## Final concept idea
So, after some thought I decided I want to work on the Wise Old Man API. If you forgot, it's the API which shows a LOT of information about Oldschool Runescape players. On the image below you can see how I fetched the API and used my account. I have circled the properties I want to use in my visualization

![image](https://github.com/spacejump3/tech-track-23-24/assets/112871518/72a426a9-ad98-4580-9e42-b264b74124b7)

So in simple language: I want to make a visualization showing a username, account type and levels (how much experience points an account has per skill). 

### The idea
To create this visualization, I want to use the sortable bar chart from D3. I will make a bar for every skill in the game (there are 23 skills!). The y axis goes from 0 to 99 (99 is the max level a skill can be). So the idea is that you have a search bar. You can search any username and it will create a bar chart that corresponds to that players account. I would also like to add tooltips which can show extra information about a specific skill (like the exact exp and rank). I would also love to add filtering options so that you won't always have to see all 23 skills at once. So I could divide the filtering options between four options: all skills, combat, utility and gathering.

![Untitled](https://github.com/spacejump3/tech-track-23-24/assets/112871518/dd3971a0-ed15-45a8-961a-071f0a5a305c)

I have a bunch more idea's like giving each bar a different color depending on how close you are to the next level, and adding different icons if you have reached level 99 in certain skills. But those features will have to wait. It's important to me that I can get the core design working first. After that I can add a bunch of stuff to make it more complete.
