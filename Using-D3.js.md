## What is D3.js?
In short D3 (Data-Driven Documents or D3.js) is a javascript library that enables you to create dynamic data visualisations on the web. This is what they say on their website.

>3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.

Source: [d3js.org](https://d3js.org)

## Adding D3
To add d3 to your poject you need to include the library. You can add the entire library like this 
```
<script type="text/javascript" src="https://d3js.org/d3.v4.min.js"></script>
```

However you now load all the modules of d3. It is cleaner to only add what you need. D3 is entirely modular so you can include specific packages.
```
import { select, json, geoPath } from 'd3
```
Keep in mind that you need a bundler like web pack or rolup to make this work.

#### Versions
Take a look at the version you are using because some examples use older versions which will not be compatible with your functions.

## My experience with d3
### Finding examples
To create a d3 visualisation from scratch is very difficult to do. As an apprentice you basically always need to look for example from the community. There are plenty of examples to find for almost all basic chart types. To make it work though requires some basic d3 knowledge. Most examples use dummy data, so it is up to you to transform the data in the correct format.

### Transforming data
The charts I've worked with used a strict data pattern. This means you can;t change much about the structure. Transforming data is something you need to spend al lot of time on as the chart simply won't work without a good structure. I've struggled a bit with what I should do with vanilla javascript and what can be done with d3. Although I think I have some basic understanding, I think I need to work with d3 more to truly understand its capabilities.

### Altering the example
I ended up with having to use a lot of different examples before I had the basic structure that did what I wanted. It took about 5-6 tries to find the right example. Changing the example also took al lot of work. It is really important that you first understand the example and then fully understand the features you want to add, because otherwise you will break the whole thing.

### Updating the data
The update pattern in d3 is clearly the hardest thing to grasp. I've had many trials and error to get even to most basic pattern working. After that worked I tried to use merge. That didn't work at all and I've ultimately took a look at v5 update pattern. I've got some help to work on the latest update pattern in v5. That does work now but it is not used optimally. The pattern is clean but I still have some redundant code in my app.