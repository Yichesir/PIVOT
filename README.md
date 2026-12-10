# PIVOT: A Cross-View Prior-Guided Sparse Query Framework for Cross-View Object Geo-Localization

Xinwang Xiao, Bo Lv, and Yingying Zhu | Shenzhen University

Given a click on an object in a ground-level or drone image, PIVOT predicts a bounding box around the same object in a satellite image. It scores satellite locations by how well they match the clicked object, then uses the top-K locations to initialize object queries and candidate boxes. A Transformer decoder refines these boxes. During training, a prior alignment loss encourages high scores on the target.

## Results

| Benchmark | Test Acc@0.50 |
| --- | ---: |
| CVOGL (ground to satellite) | 56.83% |
| CVOGL (drone to satellite) | 75.54% |
| VIGOR-Building | 70.27% |

## Source code

comming soon
