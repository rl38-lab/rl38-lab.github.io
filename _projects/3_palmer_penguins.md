---
name: "Three Penguins, Three Islands"
tools: [Python, Altair, vega-lite]
image: assets/pngs/fp3_penguins.png
description: An interactive look at the penguins of Palmer Station, Antarctica, and how their neighborhood is changing. By Gordon Xu and Yunhua Lu.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# Three Penguins, Three Islands: What Palmer Station's Penguins Tell Us About a Changing Antarctica

**By Gordon Xu and Yunhua Lu** (IS 445 Final Project, Group 18)

Palmer Station is a small American research base on Anvers Island, on the west side of the Antarctic Peninsula. Three kinds of penguins nest on the rocky islands around it: the Adélie, the Chinstrap and the Gentoo. They look alike at first glance. All three are black and white, all three belong to the same group of "brush-tailed" penguins, and all three hunt in the same cold water.

Between 2007 and 2009, Dr. Kristen Gorman and the Palmer Station Long-Term Ecological Research (LTER) team caught 344 adult penguins on three islands, Biscoe, Dream and Torgersen, and measured each one: how long its flippers were, how long and how deep its bill was, and how much it weighed. In this article we use those measurements to get to know the three species. Then we step back and look at decades of penguin counts, which show that the neighborhood these penguins live in is changing fast.

## Meet the neighbors

<vegachart schema-url="{{ site.baseurl }}/assets/json/fp3_dashboard.json" style="width: 100%"></vegachart>

**How to use this chart:** the grid on the left shows how many penguins were measured for each species on each island. Darker squares mean more penguins. Click any square, and the chart on the right will show only those penguins. Double-click the grid to bring everyone back. On the right, each dot is one penguin: the farther right a dot is, the longer its flippers, and the higher it is, the heavier the bird. Hover over a dot to see that penguin's details.

Two things stand out. First, bigger penguins have longer flippers. That is true across the whole chart and inside each species. Second, the Gentoo (green squares) is clearly the largest of the three. The typical Gentoo in this sample weighs about 5,000 grams (11 pounds) and has flippers about 216 mm long, while the typical Adélie and Chinstrap both weigh about 3,700 grams. Try clicking Gentoo on Biscoe, and then Adélie on Biscoe: the two groups barely overlap, even though they nest on the same island.

The grid also shows who lives where. In this sample, Gentoos were only measured on Biscoe and Chinstraps only on Dream, while Adélies were measured on all three islands. This reflects the nests the researchers chose to study, not a complete map of where each species lives, but it is a useful reminder: if you compare islands, you are also comparing species.

*Why the chart looks this way:* a scatterplot is the clearest way to show how two measurements move together. We gave each species its own color and its own shape (circle, triangle, square), so the chart still works for readers with color blindness. The colors come from the Okabe-Ito palette, which was designed to stay distinct for the most common types of color blindness, and we use the same three colors for the three species on the whole page. The grid uses a single blue that gets darker as the count goes up, because the counts only run from low to high and have no meaningful middle.

## A trend that flips

Size is not the only thing that separates the species. Their bills differ too, and the bills hide a small statistical trap.

<vegachart schema-url="{{ site.baseurl }}/assets/json/fp3_bill_trend.json" style="width: 100%"></vegachart>

**How to use this chart:** each dot is one penguin, with bill length across the bottom and bill depth (how tall the bill is) up the side. Use the buttons under the chart to switch between one trend line for all penguins and one line for each species. Click a species in the legend to fade the other two.

With one line for everyone, the line slopes down, as if penguins with longer bills had shallower bills. Now switch to one line per species: all three lines slope up. Inside every species, a longer bill goes with a deeper bill. Both pictures use exactly the same dots. The single line points the wrong way because the Gentoos, in the lower right, have long but slender bills, and they pull the overall line down. Statisticians call this Simpson's paradox. For us it is the reason we always look at the species separately, and the reason the three species should not be lumped together when we ask how penguins are doing.

## The neighborhood is changing

The measurements above are a snapshot of a few hundred birds. Palmer LTER scientists have also been counting how many pairs of each species nest near the station, in some cases since the 1970s. Those counts tell a very different story about the three species.

<vegachart schema-url="{{ site.baseurl }}/assets/json/fp3_species_totals.json" style="width: 100%"></vegachart>

Each panel shows one species, and each has its own scale, because the numbers are so different in size. Adélie pairs are counted in thousands, while Gentoo pairs started in the tens. Hover over any dot to see the exact count for that year. Counts were not made every year before 1989, so some dots are far apart.

Near Palmer Station, Adélie breeding pairs fell from 15,202 in 1975 to 3,393 in 2006. Over the same years, the other two species moved in. Chinstraps went from 10 pairs in 1976 to 245 in 2006. Gentoos were first counted in 1993, with just 14 pairs, and reached 977 pairs by 2006. The Palmer LTER describes the Adélie as one of only two penguin species that truly depend on sea ice, while Chinstraps and Gentoos are species from farther north that are now settling in the area. In other words, the biggest penguin on our first chart is the one that is gaining ground, and the Adélie, the only species in our sample found on all three islands, is the one disappearing.

## Zooming in on the Adélies

<vegachart schema-url="{{ site.baseurl }}/assets/json/fp3_adelie_islands.json" style="width: 100%"></vegachart>

**How to use this chart:** each line is one island near Palmer Station, and each dot is that island's yearly count of Adélie breeding pairs. Click an island name in the legend to highlight it, and hover over a dot to see the count. The tan band marks the 2007–2009 seasons, when the penguins in our first two charts were measured.

Torgersen, one of the three islands in our main dataset, had 3,016 Adélie pairs in 1991 and only 22 in 2017. Across all five islands the count fell from 6,689 pairs to 140, a drop of about 98%. Litchfield Island reached zero in 2007. Reporting on Palmer LTER's work at the time, the Antarctic Sun described it as the first time an entire Adélie colony in the study area had gone extinct. So the 51 Adélies measured on Torgersen in 2007–2009 came from a colony of only about 210 to 250 pairs, a small part of what had nested there sixteen years earlier.

*Why the chart looks this way:* a line chart is the natural choice for counts over time. The islands are categories with no order, so each gets its own color. We kept these colors different from the three species colors used above, because every line here is the same species.

## What this means

Put together, the charts tell one story. The three penguins of Palmer Station share the same islands and the same water, but they are not interchangeable: they differ in size and in the shape of their bills, and lumping them together can give the wrong answer. They are also not doing equally well. In the decades before and after these penguins were measured, the Adélie, the species that depends on sea ice, has nearly disappeared from the islands around the station, while the larger Gentoo and the Chinstrap have moved in.

Our data cannot tell us *why* this is happening. We did not test any causes ourselves, and the measurements cover only three seasons. The Palmer LTER program studies these questions with many more kinds of data, including sea ice, krill and weather, and the sources below are a good place to read more.

## Sources

All four charts on this page were made by our group in Python with Altair. The code that loads the data and builds each chart is in our analysis notebook (see "The Analysis" button below).

**Main dataset (charts 1 and 2):**

- Gorman, K. B., Williams, T. D., & Fraser, W. R. (2014). Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins (genus *Pygoscelis*). *PLoS ONE, 9*(3), e90081. [https://doi.org/10.1371/journal.pone.0090081](https://doi.org/10.1371/journal.pone.0090081)
- Horst, A. M., Hill, A. P., & Gorman, K. B. (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data* (Version 0.1.0). [https://allisonhorst.github.io/palmerpenguins/](https://allisonhorst.github.io/palmerpenguins/). Data file used: [penguins.csv](https://github.com/allisonhorst/palmerpenguins/blob/v0.1.0/inst/extdata/penguins.csv). Released under CC0.

**Contextual datasets (charts 3 and 4):**

- Palmer Station Antarctica LTER, & Fraser, W. *Annual counts of penguin breeding pairs near Palmer Station, Antarctica, 1970–2006.* Palmer LTER data server. [Dataset page](https://pallter-data.marine.rutgers.edu/erddap/info/PenguinCountsAnnualTotals/index.html), [CSV download](https://pallter-data.marine.rutgers.edu/erddap/tabledap/PenguinCountsAnnualTotals.csv).
- Palmer Station Antarctica LTER, & Fraser, W. *Adélie penguin area-wide breeding population census, 1991–present.* Environmental Data Initiative. [https://doi.org/10.6073/pasta/89dd52217ca37e3a72a67f7a9bc3c82e](https://doi.org/10.6073/pasta/89dd52217ca37e3a72a67f7a9bc3c82e). [Dataset page](https://pallter-data.marine.rutgers.edu/erddap/info/AdeliePenguinCensus/index.html), [CSV download](https://pallter-data.marine.rutgers.edu/erddap/tabledap/AdeliePenguinCensus.csv).

Both Palmer LTER datasets are shared under the [LTER Network Data Access Policy](https://lternet.edu/data-access-policy/), which asks users to cite the data.

**Further reading:**

- The Antarctic Sun. (2008, March 28). *Local extinction: Adélie penguins disappearing from Palmer LTER study area.* [https://antarcticsun.usap.gov/science/1391](https://antarcticsun.usap.gov/science/1391)
- Palmer Station Antarctica LTER: [https://pal.lternet.edu/](https://pal.lternet.edu/)

## The Data and The Analysis

<div class="left">
{% include elements/button.html link="https://github.com/allisonhorst/palmerpenguins/blob/v0.1.0/inst/extdata/penguins.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/rl38-lab/rl38-lab.github.io/blob/main/python_notebooks/fp3_palmer_penguins.ipynb" text="The Analysis" %}
</div>
