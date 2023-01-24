This guide will introduce you to creating your own visualizations using the Vega Lite WordPress Plugin.

## Introduction

Once installed and active, the plugin registers a "Data Visualization" block. This can be entered by typing `/visualization` in the block editor,

<img width="583" alt="image" src="https://user-images.githubusercontent.com/442115/214203543-c675b6be-213c-40b7-9a81-eed0592e355c.png">

or by selecting the block in the Add Block menu

<img width="234" alt="image" src="https://user-images.githubusercontent.com/442115/214203631-34d5a2b9-71d1-4b8e-91d3-cdf7d35bfb60.png">

Once on the page, you will see a basic bar chart.

<img width="791" alt="image" src="https://user-images.githubusercontent.com/442115/214203702-353b7ac9-743b-469d-8d20-7de4f649095b.png">

This view has four main regions:

1. At top, the chart preview, which will reflect changes to the chart schema and the sidebar controls
2. Below the chart preview, a Chart Specification tab, which shows the [Vega Lite chart specification](https://vega.github.io/vega-lite/#example) used to render the graphic
3. A second tab for Data, which can be used to upload and manage per-post CSV datasets
4. A sidebar with dropdown controls to change chart properties

In this guide we will walk through swapping out the data source for the chart and building a responsive graphic based on the uploaded dataset.

## Loading Data

Vega and Vega Lite can use other formats than CSV for data upload, such as JSON or  content, but CSV is often the most convenient format because of the ease with which it can be exported from spreadsheet tools. As an example of the basic Vega Lite data process, see [this guide to exploring data](https://vega.github.io/vega-lite/tutorials/explore.html) from the Vega documentation site—we will be following a similar process, but encapsulating it within WordPress.

First, copy this dataset here: click this expander below to reveal the CSV content, then copy that entire text area to your computer's clipboard.

<details>
<summary>GapMinder data</summary>

```csv
country,income,health,population
Afghanistan,1925,57.63,32526562
Albania,10620,76,2896679
Algeria,13434,76.5,39666519
Andorra,46577,84.1,70473
Angola,7615,61,25021974
Antigua and Barbuda,21049,75.2,91818
Argentina,17344,76.2,43416755
Armenia,7763,74.4,3017712
Australia,44056,81.8,23968973
Austria,44401,81,8544586
Azerbaijan,16986,72.9,9753968
Bahamas,22818,72.3,388019
Bahrain,44138,79.2,1377237
Bangladesh,3161,70.1,160995642
Barbados,12984,75.8,284215
Belarus,17415,70.4,9495826
Belgium,41240,80.4,11299192
Belize,8501,70,359287
Benin,1830,65.5,10879829
Bhutan,7983,70.2,774830
Bolivia,6295,72.3,10724705
Bosnia and Herzegovina,9833,77.9,3810416
Botswana,17196,66.4,2262485
Brazil,15441,75.6,207847528
Brunei,73003,78.7,423188
Bulgaria,16371,74.9,7149787
Burkina Faso,1654,62.8,18105570
Burundi,777,60.4,11178921
Cambodia,3267,68.4,15577899
Cameroon,2897,59.5,23344179
Canada,43294,81.7,35939927
Cape Verde,6514,74.6,520502
Central African Republic,599,53.8,4900274
Chad,2191,57.7,14037472
Chile,22465,79.3,17948141
China,13334,76.9,1376048943
Colombia,12761,75.8,48228704
Comoros,1472,64.1,788474
"Congo, Dem. Rep.",809,58.3,77266814
"Congo, Rep.",6220,61.9,4620330
Costa Rica,14132,80,4807850
Cote d'Ivoire,3491,60.33,22701556
Croatia,20260,78,4240317
Cuba,21291,78.5,11389562
Cyprus,29797,82.6,1165300
Czech Republic,29437,78.6,10543186
Denmark,43495,80.1,5669081
Djibouti,3139,64.63,887861
Dominica,10503,74.6,72680
Dominican Republic,12837,73.8,10528391
Ecuador,10996,75.2,16144363
Egypt,11031,71.3,91508084
El Salvador,7776,74.1,6126583
Equatorial Guinea,31087,60.63,845060
Eritrea,1129,62.9,5227791
Estonia,26812,76.8,1312558
Ethiopia,1520,63.6,99390750
Fiji,7925,66.3,892145
Finland,38923,80.8,5503457
France,37599,81.9,64395345
Gabon,18627,60.53,1725292
Gambia,1644,65.1,1990924
Georgia,7474,73.3,3999812
Germany,44053,81.1,80688545
Ghana,4099,65.5,27409893
Greece,25430,79.8,10954617
Grenada,11593,71.7,106825
Guatemala,7279,73.1,16342897
Guinea,1225,60.8,12608590
Guinea-Bissau,1386,53.4,1844325
Guyana,6816,64.4,767085
Haiti,1710,65.3,10711067
Honduras,4270,72.4,8075060
Hungary,24200,76.2,9855023
Iceland,42182,82.8,329425
India,5903,66.8,1311050527
Indonesia,10504,70.9,257563815
Iran,15573,78.5,79109272
Iraq,14646,72.1,36423395
Ireland,47758,80.4,4688465
Israel,31590,82.4,8064036
Italy,33297,82.1,59797685
Jamaica,8606,75.5,2793335
Japan,36162,83.5,126573481
Jordan,11752,78.3,7594547
Kazakhstan,23468,68.2,17625226
Kenya,2898,66.63,46050302
Kiribati,1824,62.4,112423
Kuwait,82633,80.7,3892115
Kyrgyz Republic,3245,69,5939962
Lao,5212,66.4,6802023
Latvia,23282,75.7,1970503
Lebanon,17050,78.5,5850743
Lesotho,2598,48.5,2135022
Liberia,958,63.9,4503438
Libya,17261,76.2,6278438
Lithuania,26665,75.4,2878405
Luxembourg,88314,81.1,567110
"Macedonia, FYR",12547,77,2078453
Madagascar,1400,64.7,24235390
Malawi,799,60.22,17215232
Malaysia,24320,75.1,30331007
Maldives,14408,79.5,363657
Mali,1684,57.6,17599694
Malta,30265,82.1,418670
Marshall Islands,3661,65.1,52993
Mauritania,3877,65.7,4067564
Mauritius,18350,73.9,1273212
Mexico,16850,74.5,127017224
"Micronesia, Fed. Sts.",3510,67,104460
Moldova,4896,72.7,4068897
Mongolia,11819,65.3,2959134
Montenegro,14833,75.8,625781
Morocco,7319,74.7,34377511
Mozambique,1176,56.4,27977863
Myanmar,4012,67.9,53897154
Namibia,10040,61,2458830
Nepal,2352,71.2,28513700
Netherlands,45784,80.6,16924929
New Zealand,34186,80.6,4528526
Nicaragua,4712,76.8,6082032
Niger,943,62.2,19899120
Nigeria,5727,61.33,182201962
North Korea,1390,71.4,25155317
Norway,64304,81.6,5210967
Oman,48226,75.7,4490541
Pakistan,4743,66.5,188924874
Panama,20485,78.2,3929141
Papua New Guinea,2529,60.6,7619321
Paraguay,8219,73.9,6639123
Peru,11903,77.5,31376670
Philippines,6876,70.2,100699395
Poland,24787,77.3,38611794
Portugal,26437,79.8,10349803
Qatar,132877,82,2235355
Romania,19203,76.8,19511324
Russia,23038,73.13,143456918
Rwanda,1549,66.53,11609666
Samoa,5558,72.2,193228
Sao Tome and Principe,3003,68.8,190344
Saudi Arabia,52469,78.1,31540372
Senegal,2251,66.1,15129273
Serbia,12908,78.1,8850975
Seychelles,25684,73.7,96471
Sierra Leone,2085,58.5,6453184
Singapore,80794,82.1,5603740
Slovak Republic,27204,76.4,5426258
Slovenia,28550,80.2,2067526
Solomon Islands,2047,64.1,583591
Somalia,624,58.7,10787104
South Africa,12509,63.72,54490406
South Korea,34644,80.7,50293439
South Sudan,3047,58,12339812
Spain,32979,81.7,46121699
Sri Lanka,10624,76.5,20715010
St. Lucia,9997,74.5,184999
St. Vincent and the Grenadines,10435,72.9,109462
Sudan,3975,69.5,40234882
Suriname,17125,70.5,542975
Swaziland,6095,51.5,1286970
Sweden,44892,82,9779426
Switzerland,56118,82.9,8298663
Syria,4637,70.26,18502413
Tajikistan,2582,71,8481855
Tanzania,2571,63.43,53470420
Thailand,14512,75.1,67959359
Timor-Leste,2086,72.4,1184765
Togo,1433,64.23,7304578
Tonga,5069,70.5,106170
Trinidad and Tobago,30113,71.4,1360088
Tunisia,11126,77.3,11253554
Turkey,19360,76.5,78665830
Turkmenistan,15865,67.9,5373502
Uganda,1680,60.8,39032383
Ukraine,8449,72.1,44823765
United Arab Emirates,60749,76.6,9156963
United Kingdom,38225,81.4,64715810
United States,53354,79.1,321773631
Uruguay,20438,77.3,3431555
Uzbekistan,5598,70.1,29893488
Vanuatu,2912,65,264652
Venezuela,15753,75.8,31108083
Vietnam,5623,76.5,93447601
West Bank and Gaza,4319,75.2,4668466
Yemen,3887,67.6,26832215
Zambia,4034,58.96,16211767
Zimbabwe,1801,60.01,15602751
```

</details>

This dataset is an export of statistics collected by the [Gapminder Foundation](https://en.wikipedia.org/wiki/Gapminder_Foundation), a common chart building demo dataset. Once you have copied the CSV contents, return to the WordPress Editor and switch to the "Data" tab.

Within the Data tab, you will see a dropdown for selecting datasets which currently reads "inline data". (It is possible to build a Vega chart using JSON data that is stored within the chart spec itself, and this is a very viable option for small graphics, but to re-use data across charts the most efficient approach is currently to store the data as a CSV dataset.)

To add our dataset, click "New Dataset",

<img width="509" alt="image" src="https://user-images.githubusercontent.com/442115/214205136-8fa5d1c6-e9cd-4a2d-8302-770745a9a291.png">

and then give it the name "gapminder". Click "Save", then paste the contents of the CSV into the text field:

<img width="497" alt="image" src="https://user-images.githubusercontent.com/442115/214205261-292ae795-5637-4f71-91a7-db513b19dfd5.png">

Once you hit "Save dataset" at the bottom of the page, this dataset will be stored in WordPress and the chart will be updated to use this CSV as its data source.

## Building the chart

<img width="788" alt="image" src="https://user-images.githubusercontent.com/442115/214205881-b5380cfd-9917-4ce5-8b2e-217506efd481.png">

You should now see something like this. A list of countries is not a particularly useful chart, but if we turn our attention to the sidebar, we can see why the chart appears this way: the "country" dimension in the data has been selected as the X, the Y, _and_ the Color parameter.

> Note that the values available in the sidebar, and the flexibility of the charts you can create, are impacted by the formatting of your data.

Let's try something that's more likely to yield insight: use the dropdowns to switch the X field to "health," and the Y field to "income."

<img width="655" alt="image" src="https://user-images.githubusercontent.com/442115/214206174-111c9bce-2aae-4690-bb9f-823ef4ccdbbb.png">

Now we can begin to see correlations between the values in our dataset. It's a little small, though, so click and drag on one of those blue dots to expand the dimensions of the chart graphic.

<img width="629" alt="image" src="https://user-images.githubusercontent.com/442115/214206377-77079a93-1067-4243-adf9-94f93818e10f.png">

Because the values of the data for each country overlap somewhat, the bar chart format is causing some data to be hidden behind other country's bars. Let's swap to a different graphic format, and change this bar chart to become a Scatterplot. A Scatterplot is an X/Y chart with a Circle or Point mark type, which you can also select in the sidebar:

<img width="253" alt="image" src="https://user-images.githubusercontent.com/442115/214206522-0a0ab78c-c665-450c-9ea7-84f565251848.png">

That's better! The lower-income data is no longer hidden behind the higher-income countries.

<img width="914" alt="image" src="https://user-images.githubusercontent.com/442115/214206562-d98da4f0-b505-4c9e-9171-a55c6432b872.png">

> This is a good opportunity to note that Vega charts support interactivity, including but not limited to descriptive tooltips. If you hover over a data point, you should be able to see information about that line in your dataset:
> <img width="201" alt="image" src="https://user-images.githubusercontent.com/442115/214206664-e8c46ef3-3e84-4cc3-8d6e-b762ac6bbc19.png">

Depending on your data, how many records or data points you need to represent, and what type of chart you want to create, you may be able to completely build your desired chart using sidebar controls. However, we also have the ability to directly [edit the Vega Lite specification](https://vega.github.io/vega-lite/tutorials/getting_started.html#encoding-data-with-marks) to further customize what we see in the chart.

To try this, switch back to the Chart Specification view.

<img width="930" alt="image" src="https://user-images.githubusercontent.com/442115/214206991-d984e153-7ece-49f3-a2e6-b4fef2911e8f.png">

Within the "Encoding" section, add this JSON below "color" object:

```json
"size": {"field": "population", "type": "quantitative"}
```

The editor can be a bit finicky to work with. This will be improved in future versions of the plugin. If it isn't letting you type or paste, add a `,` comma after one of the objects and try again. If it worked, it should end up looking like this:

<img width="650" alt="image" src="https://user-images.githubusercontent.com/442115/214207251-f64a2032-c58b-464c-b69a-688c19ace78f.png">

Which we can already see has added some dynamism to our chart:

<img width="171" alt="image" src="https://user-images.githubusercontent.com/442115/214207294-379c9b66-9ece-45c9-8dce-a5bcff706612.png">

However, the scales need to be adjusted a bit. We can get the meaning of our chart even if our X scale doesn't start at 0, so let's [configure the scale](https://vega.github.io/vega-lite/docs/scale.html) and [axis](https://vega.github.io/vega-lite/docs/axis.html) encodings:

```json
      "scale": {
        "zero": false
      },
      "axis": {
        "minExtent": 30
      }
```

<img width="644" alt="image" src="https://user-images.githubusercontent.com/442115/214207554-700ae912-9efc-48e4-8a2e-29b82b8f08fe.png">

Then, switch the Y axis to a logarithmic scale

```json
      "scale": {"type": "log"}
```
<img width="647" alt="image" src="https://user-images.githubusercontent.com/442115/214207833-88a56736-5236-4b57-a918-5c3ddaaffec0.png">

The spread of values in the chart is now much easier to see, and fewer circles overlap.

<img width="296" alt="image" src="https://user-images.githubusercontent.com/442115/214207873-185a1e67-8a67-4dcb-91a3-d0a3bffcbe92.png">

Finally, in this _particular_ case, our country legend is not serving us well. There are too many countries in the dataset to be able to easily list them all in a legend, and the tooltips serve a similar purpose. If we add

```json
      "legend": false
```
to the "color" encoding, the Color scale will be removed and Vega will render the (more useful) population size scale instead.

<img width="640" alt="image" src="https://user-images.githubusercontent.com/442115/214208099-e07bb7d0-a4e6-4691-888c-64f6170e19b2.png">

## Responsive Variations

If we publish our chart now, it will be usable on desktop devices, but more difficult to read on Mobile (especially without the easy tooltips from using a mouse). We can convert this chart into a responsive chart variation by clicking on the "line graph" icon in the WordPress block's upper-left corner, and selecting "Transform to Responsive Visualization Container":

<img width="507" alt="image" src="https://user-images.githubusercontent.com/442115/214208309-8ace0286-fe4c-457d-a3eb-d8635427ff4a.png">

The responsive visualization container is a special block which wraps a data visualization and permits alternative visualizations to display depending on how much space is available.

<img width="679" alt="image" src="https://user-images.githubusercontent.com/442115/214208389-af150276-176f-4461-b0e6-c5de06712f73.png">

Click "Add visualization size variant", and then specify the min-width for this new variant will be 500 (pixels). This means that the wider-screen version will display only if there are least 500 pixels of space available.

<img width="454" alt="image" src="https://user-images.githubusercontent.com/442115/214208519-21590def-1a8f-4493-9f0d-87f27838ba19.png">

Now you can swap between visualization variants by using the accordion sections. Switch back to the "Displays below 500px" version, and click the chart to re-open the specification editor. We are going to adapt this version for narrow-screen use.

<img width="650" alt="image" src="https://user-images.githubusercontent.com/442115/214208672-7eddaf2c-eb68-4ecc-a4bf-90c34da4b11b.png">

First, use the resize handles to make this chart tall and narrow (portrait format instead of landscape).

<img width="287" alt="image" src="https://user-images.githubusercontent.com/442115/214208753-93bebb58-34d9-487e-b4ca-e8fd542ba171.png">

Next, we'll customize the Population [legend properties](https://vega.github.io/vega-lite/docs/legend.html#properties) to move that legend below the graphic. We'll add a "legend" object with these two properties:

<img width="391" alt="image" src="https://user-images.githubusercontent.com/442115/214208878-d47c6170-11bc-404d-849e-231aae467688.png">

> Note: Depending on what customizations are most commonly needed, this plugin can be expanded to provide more powerful customization controls both in the sidebar and alongside the rendered graph. A "swap legend position" control is one such UI improvement which could be added if needed.

<img width="257" alt="image" src="https://user-images.githubusercontent.com/442115/214209003-286c23be-931c-4fcd-9c2e-e8e36990905d.png">

Closer! Let's also swap the X and Y axis to change the direction of the data, somewhat. Because we have customized the encodings manually, the easiest way to do that now is to swap the "x" for the "y" within the spec JSON—if we had not customized the graphic specification, you could also use the dropdowns.

<img width="248" alt="image" src="https://user-images.githubusercontent.com/442115/214209295-8f4f6313-35e0-4b06-8e5f-1267d112f6b2.png">

This could be further improved to provide a strong small-screen experience, but at this point in the guide we are realizing that our target dataset (despite how classic a "hello world" of visualization Gapminder has been) might have been a little ambitious for a getting-started tutorial. Nevertheless, let's save and publish our visualization at this stage.

![chart resizing](https://user-images.githubusercontent.com/442115/214209659-9f1eb5cf-5ccc-4e8e-8bb1-56edc6cb8477.gif)

When viewed on the frontend, the chart will re-render the appropriate version based on the available space.