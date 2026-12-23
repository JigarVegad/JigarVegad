<p align="center">
  <img src="assets/board.svg" width="100%" alt="Animated departure board. Line 1, Traffic light detection: arrived. Line 2, transit-diagnostics: boarding. Line 3, Lane detection: scheduled. Line 4, Vehicle detection: scheduled. A car waits at a traffic light and drives on when it turns green.">
</p>

I'm working towards becoming an AI engineer for intelligent transportation systems, and my goal is AI for automated
driving. I'm learning computer vision and machine learning by building small, real projects.

## Line 1: Traffic light detection

Finds red, yellow and green signals in photos with classical computer vision: HSV colour masks, contour shape and
brightness, with no trained model.

`Python` `OpenCV` `NumPy`

**[See the code and results](https://github.com/JigarVegad/traffic-light-detection-opencv)**

<a href="https://github.com/JigarVegad/traffic-light-detection-opencv"><img src="https://raw.githubusercontent.com/JigarVegad/traffic-light-detection-opencv/HEAD/results/Image1.png" width="420" alt="Result image from the traffic light detector"></a>

## Line 2: transit-diagnostics

Checks public transport timetables: how often a bus is really scheduled, where the long gaps are, and which rows of
the data prove it. Tried on real schedules from Portland and Hamburg.

`Python` `Polars` `pytest` `GitHub Actions`

In private beta. The code will be linked here when it is public.

## Next departures

- Lane detection
- Vehicle detection
- Going deeper into machine learning and deep learning
