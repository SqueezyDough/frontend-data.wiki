## Why zoom?
I added a zoom function to make it easier to navigate the network graph. Setting this up was really easy and I quickly found an example that added this functionality.

Source: [Zoom](https://bl.ocks.org/puzzler10/4438752bb93f45dc5ad5214efaa12e4a)

## Zoom handler
The zoom handler is an event that triggers when the user zooms on the network container.
```
// zoom functionality: https://bl.ocks.org/puzzler10/4438752bb93f45dc5ad5214efaa12e4a
const zoom_handler = d3.zoom()
   .on("zoom", zoom_actions);
```

## Zoom function
In the zoom function I add a transform attribute to the network container. This enable zooming.
```
//Zoom functions
function zoom_actions() {
   network.attr("transform", d3.event.transform)
}
```