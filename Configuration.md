# Configuration

GRating Rebalancer is configured from the plugin customization dialog. The dialog is organized into Main, Series, and Distribution tabs.

## Main Tab

![Main tab configured before running](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/main-pre_run_start.png)

### Output

Required. Choose the custom column that receives the raw library percentile from `0.0` to `100.0`.

### Rating Type

Controls the optional Rating value format:

- Percentile
- Decimal
- User-defined range
- Star rating

### Rating

Optional. Choose a destination field for the shaped Rating value.

If the selected Rating field is a Calibre rating-type column, GRating Rebalancer locks Rating type to Star rating because that is the only compatible output for that field.

### Mapping Scope

Choose whether locked maps are shared globally or stored separately per Calibre library.

### Locked Map

Use this row to lock, unlock, or rebuild the rating-to-percentile map.

![Main tab with locked map](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/main-map_locked.png)

## Series Tab

The Series tab controls series-position correction.

![Series tab with mapped data](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/series-mapped.png)

## Distribution Tab

The Distribution tab controls the optional Rating field shape.

![Uniform distribution](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/distribution-uniform.png)
