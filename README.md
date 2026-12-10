# PIVOT

**A Cross-View Prior-Guided Sparse Query Framework for Cross-View Object Geo-Localization**

Xinwang Xiao, Bo Lv, and Yingying Zhu | Shenzhen University

Click an object in a ground-level or drone image, and PIVOT predicts its bounding box in a satellite image. The model uses the click to score candidate locations across the satellite view. A Transformer decoder then refines boxes initialized at the top-ranked locations.

```mermaid
flowchart TD
    Q["Ground or drone image + target click"] --> M["Cross-view response map"]
    S["Satellite image"] --> M
    M --> K["Top-K locations seed object queries and boxes"]
    K --> D["Transformer decoder refines the boxes"]
    D --> B["Target box in the satellite image"]
```

## Source code

comming soon
