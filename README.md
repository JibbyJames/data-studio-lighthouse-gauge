# data-studio-lighthouse-gauge

A community visualisation for Google Data Studio in the style of the site speed auditing tool Lighthouse gauges.

![alt text](cover.png "Lighthouse Gauge")

## How to Add to a Report

To use in Data Studio, click the "Community visualisations and components" button in the top bar, then the "+ Explore more" button:

![alt text](community-vis-button.png "Community visualisations and components button.")

The Community Gallery will then appear. The Lighthouse Gauge is listed here; click the card to add this chart type to the report.

![alt text](community-gallery.png "Lighthouse Gauge card in the Community Gallery.")

## How to Use

The three range values can be set by metric values which change depending on the data source, or set as static values in the Style tab which the gauge defaults to if no metric values are used. If range values overlap, the range which was evaluated first will be the colour that is shown (ranges are evaluated in the following order: low, mid, high).

The range colours are configurable, as is the font size and font family. The background can be hidden, line thickness increased, and switch between rounded or flat edges. The starting point, arc length, and progress direction can also all be changed. This can all be done in the Style tab of the visualisation.

A publicly accessible Data Studio dashboard has been created to explain how to configure the Lighthouse Gauge visualisation here: https://datastudio.google.com/reporting/bf0d5276-af97-4c9f-8bbe-068edbf79cbd

## Examples

While the default styling matches what is shown in Lighthouse reports, the configuration options available make it possible to create many different styles of gauges:

![alt text](example-1.png "Fitness trackers")

![alt text](example-2.png "Thick bars")

![alt text](example-3.png "Partial gauge")