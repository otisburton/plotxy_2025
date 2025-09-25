---

# **plotxy**

Configurable 2D XY Scatter Plot Tool
Author: Leonard Kramer, Bastion Technologies
Version: 0.1.0 (2025-06-14)

---

## **Overview**

`plotxy` is a command-line utility that generates **customizable 2D scatter plots** from CSV data using a **YAML or JSON configuration file**.

It is designed for speed and simplicity: all plot settings—including axis mapping, filtering, thresholds, and styling—are defined entirely in a configuration file. You run it like any other UNIX tool, without needing to type `python` manually.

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

First, ensure the script is executable:

```bash
chmod +x plotxy
```

Run the tool:

```bash
./plotxy bubble.yaml
```

To inspect metadata from a generated PNG:

```bash
./plotxy --show-metadata plot.png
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

See comments in `plotxy` for all available configuration options.

---

## **Example Data**

* `bubble.csv` – Example CSV data file
* `bubble.yaml` – Corresponding configuration file

Running:

```bash
./plotxy bubble.yaml
```

will generate `_bubble.png` in the same directory.

---

The image in _bubble.png when rendered appears:

![Example Plot](./_bubble.png)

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
├─ plotxy          # Main plotting script (executable)
├─ bubble.yaml     # Example configuration
├─ bubble.csv      # Example data
├─ README.md
└─ .gitignore
```

---

## **License**

Internal use – Bastion Technologies (adjust if you want an open-source license).

---