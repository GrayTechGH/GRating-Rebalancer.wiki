# Distribution Options

Distribution settings affect only the optional Rating field. The raw Output percentile remains on the direct `0.0-100.0` scale.

## Uniform

Keeps values close to their calculated percentile.

![Uniform distribution](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/distribution-uniform.png)

## Bell Curve

Compresses values toward a configurable peak.

![Centered bell curve](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/distribution-bell_curve_center.png)

The peak can be shifted when you want the shaped Rating field to lean higher or lower.

![Right-shifted bell curve](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/distribution-bell_curve_right.png)

## Positive Skew

Pushes more values toward the higher end.

![Positive skew distribution](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/distribution-positive_skew.png)

## J-Curve

Creates a more selective, top-heavy scale.

![J-Curve distribution](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/distribution-j_curve.png)
