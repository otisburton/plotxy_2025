---

# **plotxy**

Configurable 2D XY Scatter Plot Tool
Author: Leonard Kramer, Bastion Technologies
Version: 0.1.0 (2025-06-14)

---

## **Overview**

`plotxy` is a Python-based plotting utility that generates **customizable 2D scatter plots** from CSV data using a **YAML or JSON configuration file**.

It is designed for flexibility, enabling you to quickly visualize mission data or other tabular datasets with minimal manual coding.
All plot settings—including axis mapping, filtering, threshold lines, styling, and highlighting—are defined entirely in a configuration file.

---

## **Features**

* Load data from one or multiple CSV sources
* Configure:

  * X/Y axis variables, labels, scales, and limits
  * Multiple Y variables on the same plot
  * Filters on column values (exact match or logical expressions)
  * Highlight groups or "bins" with custom color, marker, and size
  * Threshold lines (horizontal or vertical)
  * Optional second Y-axis with conversion formula
  * Custom figure frame position and aspect ratio
* Embedded metadata in output PNGs (software version, config file, timestamp)
* Simple command-line interface

---

## **Usage**

Run the script:

```bash
./plotxy.py bubble.yaml
```

Or with Python explicitly:

```bash
python plotxy.py bubble.yaml
```

To inspect metadata from a generated PNG:

```bash
plotxy.py --show-metadata plot.png
```

---

## **Configuration File Format**

Example (`bubble.yaml`):

```yaml
Plot2D:
  source: bubble.csv
  title: Bubble Dimension
  x:
    csvvar: MET(d)
    label: Mission Elapsed Time (days)
    lim: [0, 10]
  y:
    csvvar: SIZE(km)
    label: Largest Eclipse Bubble Axis (km)
    lim: [0, 1000]
  threshold:
    x: 9.19
    color: gray
    linewidth: 2
    linestyle: "--"
```

See comments in `plotxy.py` for all available configuration options.

---

## **Example Data**

* `bubble.csv` – Example CSV data file
* `bubble.yaml` – Corresponding configuration file

Running:

```bash
plotxy.py bubble.yaml
```

will generate `_bubble.png` in the same directory.

---

## **Dependencies**

* Python 3.8+
* pandas
* matplotlib
* PyYAML
* Pillow
* numpy

Install (if needed):

```bash
pip install pandas matplotlib pyyaml pillow numpy
```

---

## **Repository Structure**

```
plotxy/
├─ plotxy.py        # Main plotting script
├─ bubble.yaml      # Example configuration
├─ bubble.csv       # Example data
├─ README.md
└─ .gitignore
```

---

## **License**

Internal use – Bastion Technologies (adjust if you want an open-source license).

---