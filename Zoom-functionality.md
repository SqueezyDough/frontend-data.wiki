## Zoom handler
```
// zoom functionality: https://bl.ocks.org/puzzler10/4438752bb93f45dc5ad5214efaa12e4a
const zoom_handler = d3.zoom()
   .on("zoom", zoom_actions);
```

## Zoom function
```
//Zoom functions
function zoom_actions() {
   network.attr("transform", d3.event.transform)
}
```