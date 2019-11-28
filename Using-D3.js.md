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
