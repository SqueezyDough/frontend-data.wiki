## Tooltip
Whenever you hover over a node, you'll see the label of that node. I've added handlers which react on hovers. Doing this is really easy as you only need to pass the data of that node and update the css to make the tooltip visible.
```
// node events
.on("mouseover", d => {
    return tooltip.style("visibility", "visible")
                    .text(d.label)
})
.on("mousemove", () => {
    // tt positioning: https://www.d3-graph-gallery.com/graph/interactivity_tooltip.html
    return tooltip.style("top", (event.pageY-10)+"px").style("left",(event.pageX+10)+"px")
})
.on("mouseout", () => {
    return tooltip.style("visibility", "hidden")
})
```

## Infobox
Whenever you update the nodes, you'll see the node url and label presented at the bottom of the screen. here I simply add the html to the page with the correct data.
```
on('click', d => {
    update(nodes, links, d)
    nodeInfo.html(`<span class="node-info__label">${d.label}</span> <a class="node-info__link" href=${d.id}       target=__blank>${d.id}</a>`)
    .style("display", "block")
})
```