Welcome to the datafy wiki!


## Functionality & MVP

In datafy, users will be able to:
- [ ] Interact with each data object by clicking with their mouse.
- [ ] Be able to clearly read the data that is available on each circle
- [ ] Be able to click on the link to listen to the song on spotify once they have reaced the end of the data tree (user will have to login to their own spotify though).

The data objects will:
- [ ] Vary in size as follows: Monthly circles will be the same size, artist circles will vary in size based on their position on the chart for that week, song circles will vary in size based on the amount of streams the song received for that week.
- [ ] Vary in color 
- [ ] Each will circle will contain its relevant data that is clearly readable.
The main page will also include:
- [ ] A title and short explanation of the project.
- [ ] Links to my github and to the source of where I got my data (spotifycharts.com)

## Wireframes

This app will consist of a single screen with a svg displaying the objects in the center (wide screened), and a title and short explanation above it. The links to my github and the source data will be underneath the svg.

The svg will start out with 6 main circles and each click on a specific circle will allow that circle to shoot out smaller circles of relative size. All circles will have a single line connecting them back to their parent circle.

![example wire-frame](https://github.com/nmatison/datafy/blob/master/images/final-wire-frame.png)

## Implementation Timeline

### Over the weekend:
- [x] Grab all necessary data from Spotify Charts.
- [x] Repo and `github` setup. Have a temp `node.js` server setup for easier testing.
- [x] Play around with the csv data using `d3` and become accustomed to how it is used.
- [x] Begin researching more into `d3` and engaging in tutorials that will assist in leading me in the right direction.

### Day1:
- [x] Finish walking through `d3` tutorials/readings.
- [x] Have the overall `html` structure (Title, Description, svg, and Links) set up.
- [x] Start the implmentation of the `svg` with what was learned above. Get at least one parent circle rendering.
- [x] Get necessary data rendering on the parent circle.

### Day2:
- [x] Finish all of the parent circles
- [x] Get the `click handler` working properly to generate child circles.
- [x] Have children circle sizes(artist circles) display size based on their position on the charts.

### Day3:
- [x] Have the correct data displaying on each circle.
- [x] Already figured out the click handler and the sizing, so rinse and repeat for the songs circles (children of the artist circles)
- [x] Have song circles display size based on the percentage of streams they have of the total streams for all songs.

 ### Day4:
 - [x] Have the correct data displaying on 100% of circles
 - [x] Have everything properly styled on the `html` sheet.