---
schema_version: 1
uid: 01M02EX5BS013ZFHP6SJ9D3132
titre: Matplotlib
aliases:
- Mathplotlib
- Visualisation de données avec Matplotlib
- Graphiques Python avec Matplotlib
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- visualisation
- matplotlib
- data-science
resume: 'Complete course on Matplotlib: Figure/Axes/Artist model, object-oriented API, common plots, layout, styles, colors, annotations, vector and raster export, notebooks, performance, accessibility, and NumPy/Pandas integration.'
niveau: intermediaire
prerequis:
- '[[Python]]'
- '[[Numpy]]'
- '[[Pandas]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2025-05-16
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BSTDSSEEXSQKCPRPGY
empreinte_source: ad2ef8287e2ab1a7aa09a176b1bcb897
---
# Matplotlib

> [!abstract] Objectives
> By the end of this course, we should be able to create readable and reproducible Matplotlib graphs, choose between the `pyplot` interface and the explicit `Figure`/`Axes` interface, organize multiple subplots, master colors, legends, and annotations, and correctly export the result as PNG, SVG, or PDF.

See also: [[Python]], [[Numpy]], [[Pandas]], [[Machine Learning]], [[Google Colab]], [[Anaconda]].

> [!important] Reference version
> This course aligns with **Matplotlib 3.11.x**. Matplotlib remains a relatively stable library: most concepts presented here are valid across multiple 3.x generations.

# 1. What is Matplotlib?

Matplotlib is the historical scientific visualization library of the Python ecosystem.

It enables the creation of:

- curves;
- scatter plots;
- histograms;
- bar charts;
- heatmaps;
- statistical plots;
- image visualizations;
- multi-panel figures;
- vector graphics for publication;
- animations;
- interactive visualizations depending on the backend used.

Matplotlib is often used directly, but it also serves as a rendering layer for other libraries.

For example:

```text
NumPy / Pandas / SciPy / scikit-learn
               │
               ▼
           Matplotlib
               │
      ┌────────┼────────┐
      ▼        ▼        ▼
     PNG      SVG      PDF
```

# 2. The Essential Mental Model: Figure, Axes, and Artist

The most common confusion for beginners comes from the term `Axes`.

In Matplotlib:

- a **Figure** represents the complete figure;
- an **Axes** represents a plotting area;
- curves, text, legends, ticks, rectangles, images, etc., are **Artists**.

Mental model:

```text
Figure
├── Axes 1
│   ├── Line2D
│   ├── Text
│   ├── Legend
│   ├── XAxis
│   └── YAxis
└── Axes 2
    ├── Image
    └── Colorbar
```

> [!tip]
> In Matplotlib terminology, `Axes` is singular when referring to an object of type `matplotlib.axes.Axes`.

# 3. Installation

With `pip`:

```bash
python -m pip install matplotlib
```

With a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install matplotlib numpy pandas
```

Verify the version:

```python
import matplotlib

print(matplotlib.__version__)
```

# 4. Two Interfaces: Implicit and Explicit

Matplotlib historically offers two usage styles.

## 4.1 Implicit `pyplot` Interface

```python
import matplotlib.pyplot as plt

plt.plot([1, 2, 3], [2, 4, 9])
plt.xlabel("x")
plt.ylabel("y")
plt.title("Exemple")
plt.show()
```

This syntax is concise and convenient for:

- quick exploration;
- notebooks;
- simple examples;
- disposable plots.

However, `pyplot` partially operates on the concept of **current figure and axes**.

On more complex figures, this can make the code less explicit.

## 4.2 Explicit Object-Oriented Interface

For reusable code, we generally prefer:

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.plot([1, 2, 3], [2, 4, 9])
ax.set_xlabel("x")
ax.set_ylabel("y")
ax.set_title("Exemple")
plt.show()
```

Here:

```text
fig = la Figure
ax  = l'Axes
```

The code is easier to:

- encapsulate in a function;
- test;
- modify;
- compose;
- read;
- maintain.

> [!important] Recommended convention
> For courses, internal libraries, production scripts, and reusable functions, we prefer the explicit interface `fig, ax = plt.subplots()`.

# 5. First Proper Graph

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 200)
y = np.sin(x)

fig, ax = plt.subplots(layout="constrained")
ax.plot(x, y, label="sin(x)")
ax.set(
    title="Fonction sinus",
    xlabel="x (radians)",
    ylabel="amplitude",
)
ax.legend()
ax.grid(True, alpha=0.3)

plt.show()
```

We already see several good practices:

1. data separated from rendering;
2. explicit interface;
3. titles and units;
4. legend only when it adds value;
5. subtle grid;
6. automatic layout management.

# 6. `plt.show()`

In a standard script:

```python
plt.show()
```

opens or displays the figure depending on the active backend.

In many notebooks, display is automatic at the end of a cell.

It remains useful to understand the distinction between:

```python
fig, ax = plt.subplots()
```

which **constructs** a figure, and:

```python
plt.show()
```

which requests its **display**.

# 7. Plotting a Curve with `plot()`

```python
fig, ax = plt.subplots()
ax.plot(x, y)
```

Example with multiple series:

```python
x = np.linspace(0, 10, 300)

fig, ax = plt.subplots(layout="constrained")
ax.plot(x, np.sin(x), label="sin")
ax.plot(x, np.cos(x), label="cos")
ax.legend()
```

## 7.1 Line Styles

```python
ax.plot(x, y, linestyle="--")
```

Common values:

```text
-   ligne continue
--  tirets
-.  tiret-point
:   pointillés
```

## 7.2 Markers

```python
ax.plot(x, y, marker="o")
```

For few points, markers can help show that the data is discrete.

For thousands of points, they can instead overload the figure.

# 8. Scatter Plot: `scatter()`

```python
rng = np.random.default_rng(42)
x = rng.normal(size=300)
y = 0.6 * x + rng.normal(scale=0.7, size=300)

fig, ax = plt.subplots(layout="constrained")
ax.scatter(x, y, alpha=0.6)
ax.set(xlabel="x", ylabel="y", title="Nuage de points")
```

Transparency helps perceive dense areas:

```python
alpha=0.3
```

To color points based on a third variable:

```python
score = x**2 + y**2

fig, ax = plt.subplots(layout="constrained")
sc = ax.scatter(x, y, c=score, cmap="viridis")
fig.colorbar(sc, ax=ax, label="score")
```

# 9. Bar Charts

```python
categories = ["A", "B", "C"]
values = [12, 18, 9]

fig, ax = plt.subplots(layout="constrained")
ax.bar(categories, values)
ax.set_ylabel("Valeur")
```

Horizontal bars:

```python
ax.barh(categories, values)
```

> [!warning]
> A bar chart typically represents categories. For a continuous numerical distribution, we prefer a histogram.

# 10. Histograms

```python
rng = np.random.default_rng(42)
data = rng.normal(loc=10, scale=2, size=5000)

fig, ax = plt.subplots(layout="constrained")
ax.hist(data, bins=40)
ax.set(xlabel="Valeur", ylabel="Effectif")
```

The number of bins strongly influences the appearance of the result.

Therefore, we should not choose `bins` solely to obtain a "pretty" figure.

We can also request a density:

```python
ax.hist(data, bins=40, density=True)
```

# 11. Boxplots and Violin Plots

Boxplot:

```python
fig, ax = plt.subplots(layout="constrained")
ax.boxplot([group_a, group_b, group_c], tick_labels=["A", "B", "C"])
```

Violin plot:

```python
fig, ax = plt.subplots(layout="constrained")
ax.violinplot([group_a, group_b, group_c], showmedians=True)
```

These plots summarize a distribution, but they do not always replace the observation of raw data.

# 12. Error Bars and Uncertainty

```python
x = np.arange(5)
y = np.array([10, 12, 9, 15, 14])
err = np.array([1.2, 0.8, 1.4, 1.0, 0.7])

fig, ax = plt.subplots(layout="constrained")
ax.errorbar(x, y, yerr=err, marker="o", capsize=4)
```

Always specify in the legend or text what the uncertainty represents:

- standard deviation;
- standard error;
- confidence interval;
- range;
- instrument uncertainty.

# 13. Multiple Subplots

```python
fig, axes = plt.subplots(
    nrows=2,
    ncols=2,
    figsize=(10, 7),
    layout="constrained",
)
```

`axes` is then a NumPy array of `Axes` objects.

```python
axes[0, 0].plot(x, y1)
axes[0, 1].scatter(x2, y2)
axes[1, 0].hist(values)
axes[1, 1].bar(labels, counts)
```

## 13.1 Sharing Axes

```python
fig, axes = plt.subplots(2, 1, sharex=True, layout="constrained")
```

This is particularly useful for aligned time series.

# 14. `subplot_mosaic()`

For a semantic layout:

```python
fig, axd = plt.subplot_mosaic(
    [
        ["main", "main"],
        ["left", "right"],
    ],
    layout="constrained",
)

axd["main"].plot(x, y)
axd["left"].hist(a)
axd["right"].hist(b)
```

This approach avoids indices of the form:

```python
axes[1, 0]
```

when the composition becomes complex.

# 15. `layout="constrained"`

For new figures, a robust approach is to create the figure with:

```python
fig, ax = plt.subplots(layout="constrained")
```

or:

```python
fig = plt.figure(layout="constrained")
```

The engine attempts to avoid collisions between:

- titles;
- labels;
- legends;
- colorbars;
- subplots.

The old function:

```python
plt.tight_layout()
```

remains useful in existing code, but `constrained` is often a better starting point for new complex figures.

# 16. Figure Size

```python
fig, ax = plt.subplots(figsize=(8, 5))
```

Size has historically been expressed in inches.

Raster resolution then depends on DPI.

Example:

```text
8 pouces × 5 pouces × 150 dpi
→ 1200 × 750 pixels
```

# 17. Titles, Labels, and Units

```python
ax.set_title("Température au cours du temps")
ax.set_xlabel("Temps (h)")
ax.set_ylabel("Température (°C)")
```

Or in a grouped manner:

```python
ax.set(
    title="Température au cours du temps",
    xlabel="Temps (h)",
    ylabel="Température (°C)",
)
```

> [!tip]
> A relevant unit in the label is often more useful than additional precision in the title.

# 18. Legends

```python
ax.plot(x, y1, label="Mesure")
ax.plot(x, y2, label="Modèle")
ax.legend()
```

A legend is useful when multiple series need to be identified.

It is unnecessary if the figure contains only a single obvious series already described by the axes.

Explicit position:

```python
ax.legend(loc="upper right")
```

# 19. Annotations

```python
ax.annotate(
    "maximum",
    xy=(x_max, y_max),
    xytext=(x_max + 1, y_max + 2),
    arrowprops={"arrowstyle": "->"},
)
```

An annotation should help the reader see an important fact, not simply repeat the data.

# 20. Reference Lines and Areas

Horizontal line:

```python
ax.axhline(0, linestyle="--", alpha=0.5)
```

Vertical line:

```python
ax.axvline(threshold, linestyle="--", alpha=0.5)
```

Area:

```python
ax.axvspan(start, end, alpha=0.15)
```

Interval around a curve:

```python
ax.fill_between(x, lower, upper, alpha=0.2)
```

# 21. Logarithmic Scales

```python
ax.set_yscale("log")
```

or:

```python
ax.semilogy(x, y)
```

Note: A logarithmic scale changes the perception of distances.

This should be clearly indicated.

# 22. Axis Limits

```python
ax.set_xlim(0, 100)
ax.set_ylim(-1, 1)
```

Avoid deliberately truncating an axis to exaggerate a variation without explanation.

On a bar chart, a non-zero origin can be particularly misleading.

# 23. Ticks and Formatting

```python
from matplotlib.ticker import PercentFormatter

ax.yaxis.set_major_formatter(PercentFormatter(xmax=1))
```

For a custom format:

```python
from matplotlib.ticker import FuncFormatter

ax.yaxis.set_major_formatter(
    FuncFormatter(lambda value, pos: f"{value / 1_000_000:.1f} M")
)
```

# 24. Dates

Matplotlib can work with `datetime` objects.

```python
import pandas as pd
import matplotlib.dates as mdates

index = pd.date_range("2026-01-01", periods=100, freq="D")
values = np.cumsum(rng.normal(size=100))

fig, ax = plt.subplots(layout="constrained")
ax.plot(index, values)

locator = mdates.AutoDateLocator()
ax.xaxis.set_major_locator(locator)
ax.xaxis.set_major_formatter(mdates.ConciseDateFormatter(locator))
```

# 25. Colors

A color can be specified in several ways:

```python
color="black"
color="#336699"
color=(0.2, 0.4, 0.6)
```

For a single series, do not add different colors point by point without meaningful significance.

# 26. Colormaps

For a quantitative variable:

```python
cmap="viridis"
```

Other families:

```text
séquentielles   : viridis, plasma, inferno, magma, cividis
Divergentes     : coolwarm, RdBu, PiYG
Cycliques       : twilight
```

The choice should depend on the data structure.

## 26.1 Sequential Variable

Example: temperature from 0 to 100.

Use a sequential palette.

## 26.2 Diverging Variable

Example: variation around zero.

Use a diverging palette with an explicit center.

```python
from matplotlib.colors import TwoSlopeNorm

norm = TwoSlopeNorm(vmin=-10, vcenter=0, vmax=20)
```

# 27. Colorbar

```python
fig, ax = plt.subplots(layout="constrained")
image = ax.imshow(matrix, cmap="viridis")
fig.colorbar(image, ax=ax, label="Intensité")
```

The colorbar is part of the graph's semantics.

Do not forget it when color encodes a value.

# 28. Color Accessibility

Do not encode important information **only** by color.

Combine if necessary:

- colors;
- markers;
- line styles;
- annotations;
- direct labels.

Example:

```python
ax.plot(x, y_a, linestyle="-", marker="o", label="A")
ax.plot(x, y_b, linestyle="--", marker="s", label="B")
```

This remains interpretable:

- in grayscale;
- for some color perception deficits;
- on mediocre printouts.

# 29. Global Styles

List the styles:

```python
import matplotlib.pyplot as plt

print(plt.style.available)
```

Apply a style:

```python
plt.style.use("ggplot")
```

To avoid modifying the entire process:

```python
with plt.style.context("ggplot"):
    fig, ax = plt.subplots()
    ax.plot(x, y)
```

# 30. `rcParams`

Matplotlib has a comprehensive configuration system.

```python
import matplotlib as mpl

mpl.rcParams["figure.figsize"] = (8, 5)
mpl.rcParams["axes.grid"] = True
```

For a project, it's preferable to centralize visual choices rather than repeating the same arguments in each plot.

# 31. `matplotlibrc` File

Parameters can be defined in a `matplotlibrc` file.

Examples:

```text
figure.figsize: 8, 5
axes.grid: True
savefig.format: svg
```

Inspect the location:

```python
import matplotlib

print(matplotlib.matplotlib_fname())
print(matplotlib.get_configdir())
```

# 32. Visualizing a Matrix with `imshow()`

```python
matrix = rng.normal(size=(20, 30))

fig, ax = plt.subplots(layout="constrained")
im = ax.imshow(matrix, cmap="viridis", aspect="auto")
fig.colorbar(im, ax=ax)
```

`imshow()` represents a matrix as an image.

This is not always semantically equivalent to a heat map with annotations.

# 33. Image Coordinates

By default, the origin of an image can be surprising when reasoning in Cartesian coordinates.

You can specify:

```python
ax.imshow(matrix, origin="lower")
```

Or provide the actual extent:

```python
ax.imshow(
    matrix,
    extent=(xmin, xmax, ymin, ymax),
    origin="lower",
    aspect="auto",
)
```

# 34. `pcolormesh()`

For a mesh associated with physical coordinates:

```python
fig, ax = plt.subplots(layout="constrained")
mesh = ax.pcolormesh(x_edges, y_edges, z, shading="auto", cmap="viridis")
fig.colorbar(mesh, ax=ax)
```

# 35. Contours

```python
fig, ax = plt.subplots(layout="constrained")
cs = ax.contour(X, Y, Z)
ax.clabel(cs)
```

Filled contours:

```python
ax.contourf(X, Y, Z, levels=20, cmap="viridis")
```

# 36. Polar Plots

```python
fig, ax = plt.subplots(subplot_kw={"projection": "polar"})
ax.plot(theta, radius)
```

Use a polar projection when it genuinely corresponds to the phenomenon: angle, phase, direction, cyclic seasonality, etc.

# 37. 3D Plots

```python
fig = plt.figure(layout="constrained")
ax = fig.add_subplot(projection="3d")
ax.plot_surface(X, Y, Z)
```

> [!warning]
> A 3D plot is often harder to read than a good 2D visualization. Do not use it solely for a spectacular effect.

# 38. Dual Y-Axes: Use with Caution

```python
fig, ax1 = plt.subplots(layout="constrained")
ax2 = ax1.twinx()
```

Two scales on the same figure can easily produce misleading visual relationships.

Preferably:

- aligned subplots;
- normalization;
- a common index;
- an explicitly annotated plot.

# 39. Secondary Axis with Transformation

When a true mathematical relationship exists between two units:

```python
def c_to_f(c):
    return c * 9 / 5 + 32


def f_to_c(f):
    return (f - 32) * 5 / 9

secax = ax.secondary_yaxis("right", functions=(c_to_f, f_to_c))
secax.set_ylabel("Température (°F)")
```

This is more rigorous than an arbitrary `twinx()`.

# 40. Mathematical Text

Matplotlib has its own MathText engine.

```python
ax.set_title(r"$f(x)=\sin(2\pi x)$")
```

An external LaTeX environment is not necessary for these common expressions.

# 41. Fonts

```python
import matplotlib as mpl

mpl.rcParams["font.family"] = "sans-serif"
```

For plots intended to be shared, verify:

- font availability;
- SVG/PDF rendering;
- accented characters;
- mathematical symbols;
- font license.

# 42. Exporting a Figure

With the explicit interface:

```python
fig.savefig("figure.png")
```

The format is generally inferred from the extension.

```python
fig.savefig("figure.svg")
fig.savefig("figure.pdf")
```

# 43. PNG, SVG, or PDF?

## 43.1 PNG

Raster.

Appropriate for:

- web screenshots;
- messaging;
- figures containing many pixels;
- maximum compatibility.

## 43.2 SVG

Vector for graphical primitives.

Appropriate for:

- web;
- documentation;
- diagrams and curves;
- zooming without pixelation of vector elements.

## 43.3 PDF

Vector when objects allow it.

Appropriate for:

- publications;
- reports;
- printing;
- integration into a PDF/LaTeX document.

> [!important]
> An SVG or PDF output does not imply that **everything** is vectorized. An image or explicitly rasterized artist may remain raster within a vector container.

# 44. The Historical Trick from the Course: SVG in Notebooks

The original note covered only this idea, which is still useful.

In an environment using `matplotlib-inline`:

```python
from matplotlib_inline.backend_inline import set_matplotlib_formats

set_matplotlib_formats("svg")
```

This requires inline SVG display of figures.

Alternative in IPython/Jupyter:

```python
%config InlineBackend.figure_format = 'svg'
```

> [!note]
> This configuration concerns the **inline rendering of the notebook**. To explicitly create an SVG file, use `fig.savefig("figure.svg")` instead.

# 45. Explicit SVG Export

```python
fig, ax = plt.subplots(layout="constrained")
ax.plot(x, y)

fig.savefig(
    "courbe.svg",
    metadata={
        "Title": "Courbe expérimentale",
        "Creator": "Matplotlib",
    },
)
```

The SVG backend also allows storing certain metadata in the file.

# 46. DPI: Understanding What Actually Changes

For a PNG:

```python
fig.savefig("figure.png", dpi=200)
```

The DPI directly influences the number of pixels.

For an SVG composed of vector primitives, increasing the DPI does not improve the vector lines themselves.

The DPI remains relevant for rasterized parts or included images.

# 47. `bbox_inches="tight"`

```python
fig.savefig("figure.svg", bbox_inches="tight")
```

This can reduce the margins around the figure.

However, with modern layout engines, we should test the result rather than automatically combining multiple layout mechanisms.

# 48. Transparent background

```python
fig.savefig("figure.svg", transparent=True)
```

Useful for integrating the figure on a variable background.

We should then verify that:

- the text remains readable;
- the lines do not depend on a white background;
- the grid does not become too visible.

# 49. Text in SVGs

Matplotlib allows controlling how fonts are rendered in SVGs via `svg.fonttype`.

By default, Matplotlib can convert glyphs into paths to improve rendering portability.

To keep text as SVG text:

```python
import matplotlib as mpl

mpl.rcParams["svg.fonttype"] = "none"
```

This sometimes facilitates:

- editing the SVG;
- searching for text;
- accessibility.

However, this requires that the necessary font be available at rendering time.

# 50. Selective rasterization

For a cloud of several hundred thousand points, an SVG can become very large.

We can keep axes and text in vector format while rasterizing a heavy collection:

```python
fig, ax = plt.subplots(layout="constrained")
ax.scatter(x, y, s=2, rasterized=True)
fig.savefig("scatter.pdf", dpi=200)
```

Conceptual result:

```text
PDF/SVG
├── textes       vectoriels
├── axes         vectoriels
├── légende      vectorielle
└── scatter      rasterisé
```

This is often an excellent compromise for scientific publication.

# 51. Integration with NumPy

Matplotlib naturally accepts NumPy arrays.

```python
x = np.linspace(0, 1, 1000)
y = np.exp(-5 * x) * np.cos(30 * x)

fig, ax = plt.subplots(layout="constrained")
ax.plot(x, y)
```

Ideally, separate:

```text
calcul NumPy
     │
     ▼
visualisation Matplotlib
```

# 52. Integration with Pandas

Pandas can plot using Matplotlib:

```python
ax = df.plot(x="date", y="temperature")
```

For more control:

```python
fig, ax = plt.subplots(layout="constrained")
ax.plot(df["date"], df["temperature"])
```

Or reuse an `Axes`:

```python
fig, ax = plt.subplots(layout="constrained")
df.plot(x="date", y="temperature", ax=ax)
ax.set_title("Température")
```

# 53. Missing values

Depending on the type of plot, `NaN` values can disrupt or alter the rendering.

Example:

```python
values = np.array([1, 2, np.nan, 4, 5])
```

Before plotting, consider what a missing value actually means:

- absence of measurement;
- zero;
- censored data;
- acquisition error;
- period outside the domain.

Do not automatically replace a `NaN` with zero just to get a continuous curve.

# 54. Categories

```python
labels = ["Linux", "Windows", "macOS"]
values = [55, 30, 15]

fig, ax = plt.subplots(layout="constrained")
ax.bar(labels, values)
```

If labels are long:

```python
ax.tick_params(axis="x", labelrotation=30)
```

But a `barh()` is often more readable.

# 55. Stacked plots

```python
ax.bar(x, a, label="A")
ax.bar(x, b, bottom=a, label="B")
```

A stack allows observing a composition, but makes internal comparisons more difficult for series that do not share a common base.

# 56. Pie charts: limited use

Matplotlib can produce:

```python
ax.pie(values, labels=labels)
```

However, a bar chart is often more precise for comparing quantities.

Reserve pie charts for simple compositions where the sum to 100% is truly the main message.

# 57. Cumulative curves

```python
ax.stackplot(x, y1, y2, y3, labels=["A", "B", "C"])
```

Useful for showing a composition evolution.

As with stacked bars, comparing intermediate layers remains difficult.

# 58. `step()` and discrete time data

```python
ax.step(t, state, where="post")
```

Appropriate for:

- states;
- commands;
- quantities remaining constant between events;
- digital signals.

# 59. `stem()`

```python
ax.stem(x, y)
```

Useful for discrete values, for example in signal processing.

# 60. Grid

```python
ax.grid(True, alpha=0.25)
```

A grid should guide the reader without dominating the data.

A black, thick, and complete grid can distract attention from the main signal.

# 61. Spines

The borders of an `Axes` are called `spines`.

```python
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)
```

However, do not remove elements just to follow a graphical trend: readability is the primary criterion.

# 62. Direct labels

Instead of a large legend, it can be more readable to write the name directly next to each curve.

```python
ax.text(x[-1], y1[-1], "Série A")
```

This approach works particularly well with few series.

# 63. Visual order and `zorder`

```python
ax.scatter(x, y, zorder=3)
ax.grid(zorder=0)
```

The higher the `zorder`, the more the artist is drawn on top.

# 64. Transparency and `alpha`

```python
ax.scatter(x, y, alpha=0.25)
```

Transparency is useful for overlays but can also create visually difficult-to-interpret colors.

# 65. Clipping

Artists are generally limited to their drawing area.

Some elements can be placed outside the Axes.

Understanding clipping becomes useful when:

- an annotation disappears;
- a legend exits the figure;
- a region is intentionally drawn outside the frame.

# 66. Coordinate Systems

Matplotlib has several coordinate systems.

An annotation can be positioned:

- in data coordinates;
- relative to the Axes;
- relative to the Figure;
- in pixels/points via certain transformations.

Example with Axes-relative coordinates:

```python
ax.text(
    0.02,
    0.98,
    "(a)",
    transform=ax.transAxes,
    va="top",
)
```

Here:

```text
(0, 0) = bas gauche de l'Axes
(1, 1) = haut droite de l'Axes
```

# 67. Reusable Plotting Function

A good visualization function can accept an `Axes`.

```python
def plot_signal(ax, x, y, *, label=None):
    ax.plot(x, y, label=label)
    ax.set_xlabel("Temps (s)")
    ax.set_ylabel("Amplitude")
    return ax
```

Then:

```python
fig, ax = plt.subplots(layout="constrained")
plot_signal(ax, x, y, label="mesure")
ax.legend()
```

This approach is much more composable than a function that always creates its own figure and immediately calls `plt.show()`.

# 68. Do Not Call `show()` in a Library Function

Avoid in a reusable function:

```python
def make_plot(data):
    plt.plot(data)
    plt.show()
```

Better:

```python
def plot_data(ax, data):
    ax.plot(data)
    return ax
```

The calling code then decides:

```python
plt.show()
```

or:

```python
fig.savefig("result.svg")
```

# 69. Close Figures in Batch Processing

When a script creates thousands of figures:

```python
for item in items:
    fig, ax = plt.subplots()
    ax.plot(item.x, item.y)
    fig.savefig(item.path)
    plt.close(fig)
```

Otherwise, figures remain referenced and memory consumption can increase.

# 70. Backends

Matplotlib separates the figure model from the rendering engine and interactive interface.

We can roughly distinguish:

- interactive backends;
- non-interactive backends;
- raster backends;
- vector backends.

Examples of formats:

```text
Agg  → PNG raster
SVG  → SVG vectoriel
PDF  → PDF
PGF  → intégration LaTeX
```

# 71. Headless Script

On a server or in a CI, we can simply save figures without a graphical interface.

Example:

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.plot([1, 2, 3])
fig.savefig("report.svg")
```

In most modern environments, Matplotlib automatically selects an appropriate backend for the context.

Avoid forcing a global backend without reason.

# 72. Jupyter

In Jupyter, the inline backend is common.

The old magic:

```python
%matplotlib inline
```

is still known, but modern environments often automatically configure display.

The key point is to distinguish:

```text
backend d'affichage du notebook
          ≠
format d'export du fichier
```

# 73. Inline SVG in Jupyter

Python version:

```python
from matplotlib_inline.backend_inline import set_matplotlib_formats

set_matplotlib_formats("svg")
```

To request multiple representations:

```python
set_matplotlib_formats("png", "svg")
```

Depending on the frontend, an appropriate representation may be used.

# 74. Interaction in Notebooks

Depending on the environment, additional interactive backends may allow:

- zoom;
- pan;
- dynamic updates;
- widgets.

Availability depends on the frontend and installed packages.

Do not assume that an interactive notebook will work identically in:

- JupyterLab;
- VS Code;
- Google Colab;
- embedded browser;
- static HTML export.

# 75. Animations

Principle:

```python
from matplotlib.animation import FuncAnimation
```

Conceptual example:

```python
fig, ax = plt.subplots()
line, = ax.plot([], [])


def update(frame):
    line.set_data(x[:frame], y[:frame])
    return (line,)

anim = FuncAnimation(fig, update, frames=len(x), interval=30)
```

Video or GIF export may depend on external tools such as FFmpeg or Pillow.

# 76. Performance: Avoid Unnecessary Redrawing

For an animation or interactive interface, modifying an existing artist can be much more efficient than completely recreating the plot.

```python
line.set_ydata(new_y)
```

rather than:

```python
ax.clear()
ax.plot(x, new_y)
```

on each update.

# 77. Very Large Datasets

Plotting ten million points is not always useful.

Before rendering a massive series, consider:

- aggregation;
- decimation;
- sampling;
- 2D histogram;
- hexbin;
- rasterization;
- multi-resolution visualization.

# 78. `hexbin()`

For an extremely dense cloud:

```python
fig, ax = plt.subplots(layout="constrained")
hb = ax.hexbin(x, y, gridsize=60, mincnt=1)
fig.colorbar(hb, ax=ax, label="Nombre de points")
```

This can reveal density better than an overloaded `scatter`.

# 79. Subsample for Exploration

```python
idx = rng.choice(len(x), size=20_000, replace=False)
ax.scatter(x[idx], y[idx], s=2, alpha=0.3)
```

For a final analysis, clearly indicate if the plot shows a sample and by what method it was obtained.

# 80. Reproducibility

For random examples:

```python
rng = np.random.default_rng(42)
```

For a publication or pipeline:

- Fix versions;
- Fix relevant seeds;
- Version code;
- Version data or their hashes;
- Save parameters;
- Specify units;
- Automatically export figures.

# 81. Do Not Confuse Graphical Reproducibility with Scientific Reproducibility

An identical figure does not guarantee that:

- the data are correct;
- the statistical method is correct;
- the model is valid;
- the conclusion is justified.

Matplotlib renders graphical objects; it does not validate scientific analysis.

# 82. Visualization and Machine Learning

With [[Machine Learning]], Matplotlib is often used to examine:

- distributions;
- ROC/PR curves;
- confusion matrices;
- errors;
- residuals;
- variable importance;
- learning curves;
- calibration;
- drift.

However, a plot should not be built from the final test set to constantly guide model selection choices.

Otherwise, we indirectly reintroduce information leakage into the experimental process.

# 83. Confusion Matrix

Manual example:

```python
fig, ax = plt.subplots(layout="constrained")
im = ax.imshow(confusion_matrix, cmap="Blues")
fig.colorbar(im, ax=ax)
```

With scikit-learn, dedicated display objects also exist.

Prefer them when they correctly encode the semantic meaning of the plot.

# 84. ROC Curve: Do Not Forget the Context

An ROC curve can be useful but may become visually overly optimistic when classes are extremely imbalanced.

A precision-recall curve may then be more informative.

Matplotlib's role here is to render the curve; the choice of metric depends on the problem.

# 85. Testing a Visualization Function

Tests can include:

- number of lines;
- labels;
- title;
- limits;
- presence of a legend;
- certain Artists.

Example:

```python
def test_plot_signal():
    fig, ax = plt.subplots()
    plot_signal(ax, [0, 1], [2, 3])

    assert ax.get_xlabel() == "Temps (s)"
    assert ax.get_ylabel() == "Amplitude"
    assert len(ax.lines) == 1

    plt.close(fig)
```

# 86. Image Tests

For a graphical library, an image test can compare a rendered output to a reference image.

These tests are powerful but sensitive to:

- Matplotlib versions;
- fonts;
- backend;
- operating system;
- anti-aliasing;
- rendering parameters.

They should be used with a well-managed infrastructure.

# 87. Automatically Save Figures in a Report

Possible structure:

```text
project/
├── data/
├── src/
├── notebooks/
├── reports/
│   └── figures/
└── pyproject.toml
```

Then:

```python
from pathlib import Path

FIGURES = Path("reports/figures")
FIGURES.mkdir(parents=True, exist_ok=True)

fig.savefig(FIGURES / "distribution.svg")
```

# 88. Stable File Naming

Prefer:

```text
confusion-matrix-test.svg
latency-p95-by-region.svg
revenue-monthly-2026.svg
```

over:

```text
figure1.svg
final2.svg
graph_bon_v3_definitif.svg
```

# 89. Export Metadata

For SVG:

```python
fig.savefig(
    "figure.svg",
    metadata={
        "Title": "Latence par région",
        "Description": "Mesure P95 sur la période de test",
        "Creator": "Python / Matplotlib",
    },
)
```

The actually supported fields depend on the backend and format.

# 90. LaTeX Integration: PDF or PGF

For a scientific document, a PDF export is often sufficient:

```python
fig.savefig("figure.pdf")
```

Matplotlib also offers a PGF backend for advanced integration with LaTeX.

However, it requires a functional LaTeX chain and increases build complexity.

Only use it if this level of integration is genuinely necessary.

# 91. SVG and Git

SVGs are textual, so theoretically versionable with Git.

But an automatically generated SVG may contain:

- many paths;
- identifiers;
- many rendering details.

Git comparison may not be readable.

Generally, version:

1. code;
2. data or their references;
3. environment;
4. optionally, necessary exports for publication.

# 92. Determinism of SVGs

Some identifiers generated in SVGs may vary.

Matplotlib exposes a parameter:

```python
import matplotlib as mpl

mpl.rcParams["svg.hashsalt"] = "project-v1"
```

This can be useful when seeking a more stable rendering in certain automated workflows.

# 93. Images in SVG

An SVG file can include raster images.

The parameter:

```text
svg.image_inline
```

controls whether raster data is embedded directly in the SVG.

This affects:

- file size;
- portability;
- external dependencies.

# 94. Pitfalls of Vector Export

A vector export can become enormous if we place:

- a million markers;
- a highly detailed map;
- thousands of polygons;
- text converted to paths;
- a dense, non-rasterized cloud.

In these cases:

```python
rasterized=True
```

may be preferable on heavy artists.

# 95. Do not call `plt.savefig()` too late

In some historical workflows:

```python
plt.show()
plt.savefig("figure.png")
```

may yield surprises depending on the backend and figure management.

With the explicit API, the practice is clear:

```python
fig.savefig("figure.svg")
plt.show()
```

The handle `fig` explicitly refers to the object to save.

# 96. Current figure: why it can become dangerous

Fragile code:

```python
plt.figure()
plt.plot(x1, y1)

plt.figure()
plt.plot(x2, y2)

plt.savefig("result.svg")
```

Which figure is saved?

The currently active figure.

Explicit version:

```python
fig1, ax1 = plt.subplots()
ax1.plot(x1, y1)

fig2, ax2 = plt.subplots()
ax2.plot(x2, y2)

fig1.savefig("result-1.svg")
fig2.savefig("result-2.svg")
```

No ambiguity.

# 97. Example: publication-ready function

```python
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np


def plot_measurement(x, y, *, output: Path | None = None):
    fig, ax = plt.subplots(figsize=(7, 4), layout="constrained")

    ax.plot(x, y, linewidth=1.5)
    ax.set(
        title="Mesure expérimentale",
        xlabel="Temps (s)",
        ylabel="Amplitude (V)",
    )
    ax.grid(True, alpha=0.25)

    if output is not None:
        fig.savefig(output)

    return fig, ax


x = np.linspace(0, 1, 500)
y = np.sin(2 * np.pi * 10 * x)

fig, ax = plot_measurement(x, y, output=Path("measurement.svg"))
plt.show()
```

# 98. Separate calculation, plotting, and I/O

Simple architecture:

```text
load_data()
    │
    ▼
compute_metrics()
    │
    ▼
plot_metrics(ax, data)
    │
    ├──► show
    └──► savefig
```

This facilitates:
- testing;
- CI;
- notebooks;
- batch exports;
- reuse.

# 99. Project style

Example of centralized style:

```python
PLOT_STYLE = {
    "figure.figsize": (8, 5),
    "axes.grid": True,
    "grid.alpha": 0.25,
    "axes.spines.top": False,
    "axes.spines.right": False,
}
```

Local usage:

```python
import matplotlib as mpl

with mpl.rc_context(PLOT_STYLE):
    fig, ax = plt.subplots(layout="constrained")
    ax.plot(x, y)
```

# 100. `rc_context()`

`rc_context()` is particularly useful in library code:

```python
import matplotlib as mpl

with mpl.rc_context({"font.size": 11}):
    fig, ax = plt.subplots()
```

Upon exiting the block, the previous global parameters are restored.

# 101. Screen figures and print figures

The same chart may need to be adapted to its medium.

Screen:
- readable size;
- appropriate contrast;
- sufficient line width.

Print:
- grayscale test;
- embedded or available fonts;
- correct physical dimensions;
- relevant PDF/SVG export.

# 102. Responsive web: limitations of fixed SVG

An SVG is vector-based, but Matplotlib's layout remains built for a specific size.

The fact that it can be resized in a browser does not mean that:
- text reflows;
- the legend changes position;
- the number of ticks dynamically adapts.

For a truly responsive and interactive web visualization, a dedicated web tool may be more appropriate.

# 103. When to use Matplotlib?

Matplotlib excels at:
- science;
- engineering;
- data science;
- reports;
- static exports;
- precisely controlled figures;
- Python automation.

# 104. When to choose another tool?

Consider another tool if the primary need is:
| Need | Possible tool |
|---|---|
| rich web interaction | Plotly, Bokeh, Altair/Vega-Lite |
| high-level statistics | seaborn |
| quick plots from DataFrame | Pandas |
| web dashboards | Plotly/Dash, Panel, Streamlit |
| architecture diagrams | Mermaid, PlantUML, D2 |
| declarative publication | Altair/Vega-Lite |

This does not mean Matplotlib is incapable of these tasks, but that another abstraction may be more productive.

# 105. Matplotlib and seaborn

Seaborn relies heavily on Matplotlib for rendering.

Even if we use seaborn, knowing:
- `Figure`;
- `Axes`;
- labels;
- legends;
- savefig;
- layout;

remains extremely useful.

# 106. Matplotlib and Pandas

`DataFrame.plot()` defaults to Matplotlib in many use cases.

The return is typically an `Axes`, which we can continue to customize:

```python
ax = df.plot(x="date", y="value")
ax.set_title("Évolution")
```

# 107. Matplotlib and scikit-learn

Many `Display` objects in scikit-learn can create or use Matplotlib `Axes`.

Conceptual example:

```python
fig, ax = plt.subplots()
SomeDisplay.from_estimator(model, X, y, ax=ax)
```

This allows integrating ML visualizations into a larger composition.

# 108. Principles of honest visualization

A figure should not only be aesthetically pleasing.

Check:
- appropriate axes;
- units;
- scale;
- period;
- missing categories;
- uncertainty;
- sample size;
- aggregation;
- metric definition;
- data source.

# 109. Avoid visual cherry-picking

A figure can be mathematically correct but misleading if it shows only:

- the best period;
- the favorable subgroup;
- an interval chosen after observation;
- a scale designed to exaggerate an effect.

The problem is then not Matplotlib, but the design of the analysis.

# 110. Avoid Over-Decorating

Avoid:

- unnecessary shadows;
- meaningless gradients;
- 3D effects;
- markers everywhere;
- fifteen colors for a single series;
- redundant legends;
- decorative backgrounds.

The chart should maximize understanding, not the number of drawn elements.

# 111. Example: Before / After

Overloaded version:

```python
plt.plot(x, y, marker="o", color="red")
plt.grid(True, color="black", linewidth=2)
plt.title("SUPER GRAPHIQUE !!!")
```

Simpler version:

```python
fig, ax = plt.subplots(layout="constrained")
ax.plot(x, y)
ax.set(title="Évolution de la latence", xlabel="Temps (min)", ylabel="Latence (ms)")
ax.grid(True, alpha=0.25)
```

# 112. Checklist Before Publication

Before publishing a figure, verify:

- [ ] the chart answers a clear question;
- [ ] axis units are indicated;
- [ ] series are identifiable;
- [ ] the palette is appropriate;
- [ ] the rendering remains readable in grayscale if necessary;
- [ ] text sizes are sufficient;
- [ ] axis limits do not mislead;
- [ ] missing values are handled consciously;
- [ ] uncertainty is defined;
- [ ] the figure is reproducible;
- [ ] the correct export format was chosen;
- [ ] an SVG/PDF has not become excessively large;
- [ ] sensitive data is not accidentally exposed.

# 113. Common Pitfalls

## 113.1 Do Everything with `plt.*`

Possible, but quickly becomes hard to maintain.

Prefer:

```python
fig, ax = plt.subplots()
```

## 113.2 Confusing `Figure` and `Axes`

```text
Figure = page complète
Axes   = zone de tracé
```

## 113.3 Forgetting Units

```python
ax.set_ylabel("Température")
```

is less precise than:

```python
ax.set_ylabel("Température (°C)")
```

## 113.4 Using SVG for Millions of Points

The file can explode in size.

Rasterize heavy collections.

## 113.5 Setting `dpi=1200` on an SVG Thinking It Improves Lines

SVG primitives are vector-based.

DPI mainly affects rasterized elements.

## 113.6 Using `twinx()` to Artificially Create Correlation

Two Y-axes allow aligning almost any curves by adjusting scales.

## 113.7 Forgetting `plt.close(fig)` in a Batch

Risk of unnecessary memory consumption.

## 113.8 Accidentally Saving the "Current Figure"

Prefer:

```python
fig.savefig(...)
```

# 114. Troubleshooting

## 114.1 `ModuleNotFoundError: No module named 'matplotlib'`

```bash
python -m pip install matplotlib
```

Verify that `pip` corresponds to the same Python:

```bash
python -m pip --version
python --version
```

## 114.2 A Window Does Not Open

If we are on a server or CI, this may be normal.

Save directly instead:

```python
fig.savefig("figure.svg")
```

## 114.3 Text Is Cut Off

Create the figure with:

```python
layout="constrained"
```

Then verify the final result.

## 114.4 The Legend Covers Data

Try:

```python
ax.legend(loc="best")
```

or explicitly choose a more suitable position.

## 114.5 The SVG Is Enormous

Identify artists containing many elements and use:

```python
rasterized=True
```

## 114.6 Accents or Glyphs Are Missing

Check the used font and its Unicode coverage.

## 114.7 The Chart Does Not Look Like the Notebook on Another Machine

Check:

- Matplotlib version;
- style;
- fonts;
- backend;
- `rcParams`;
- DPI;
- Jupyter environment.

# 115. Lab 1 — Clean Curve

Create a figure showing:

```text
y = sin(x)
y = cos(x)
```

Constraints:

- explicit interface;
- title;
- labels;
- legend;
- light grid;
- SVG export.

Skeleton:

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 500)

fig, ax = plt.subplots(layout="constrained")

# TODO

fig.savefig("trigo.svg")
```

# 116. Lab 2 — Four Panels

Create:

```text
┌────────────┬────────────┐
│ courbe     │ scatter    │
├────────────┼────────────┤
│ histogramme│ heatmap    │
└────────────┴────────────┘
```

Use:

```python
plt.subplots(2, 2, layout="constrained")
```

# 117. Lab 3 — Hybrid Publication

Create a cloud of 500,000 points.

Goal:

- export to PDF;
- keep text and axes vectorized;
- rasterize only the point cloud.

Hint:

```python
ax.scatter(..., rasterized=True)
```

Compare the size with a fully vectorized PDF.

# 118. Lab 4 — Pandas

From a `DataFrame`:

```text
date, region, latency_ms
```

Create:

1. daily median by region;
2. a multi-series chart;
3. direct labels or a clear legend;
4. an SVG export;
5. a PNG export at 150 DPI.

# 119. Lab 5 — Misleading Chart

Create a bar chart diagram with the Y-axis starting at 95 instead of 0.

Compare with a honest version.

Explain why the first figure gives a misleading visual impression.

# 120. Lab 6 — reusable function

Write:

```python
def plot_latency(ax, frame):
    ...
```

The function must not:

- create a `Figure`;
- call `plt.show()`;
- save a file.

It must only draw on the received `Axes`.

# 121. Review Questions

1. What is the difference between `Figure` and `Axes`?
2. Why is an explicit interface preferable for a reusable function?
3. What is the difference between displaying SVG in Jupyter and `fig.savefig("x.svg")`?
4. Why does `dpi=600` not improve a vector SVG line?
5. In what case would you rasterize part of a PDF?
6. Why is a colorbar indispensable when color encodes a quantitative value?
7. What risk does a second Y-axis pose?
8. Why close figures in a batch processing workflow?
9. What benefit does `layout="constrained"` offer?
10. Why can a technically correct graph still be misleading?

# 122. Cheat Sheet

Create a figure:

```python
fig, ax = plt.subplots(layout="constrained")
```

Plot a curve:

```python
ax.plot(x, y)
```

Scatter plot:

```python
ax.scatter(x, y)
```

Bar chart:

```python
ax.bar(labels, values)
```

Histogram:

```python
ax.hist(values, bins=30)
```

Title and axes:

```python
ax.set(title="Titre", xlabel="x", ylabel="y")
```

Legend:

```python
ax.legend()
```

Grid:

```python
ax.grid(True, alpha=0.25)
```

Subplots:

```python
fig, axes = plt.subplots(2, 2, layout="constrained")
```

Colorbar:

```python
fig.colorbar(mappable, ax=ax)
```

Export:

```python
fig.savefig("figure.svg")
fig.savefig("figure.pdf")
fig.savefig("figure.png", dpi=150)
```

Close:

```python
plt.close(fig)
```

Inline SVG:

```python
from matplotlib_inline.backend_inline import set_matplotlib_formats
set_matplotlib_formats("svg")
```

# 123. Summary

Matplotlib becomes simpler when we adopt the right mental model:

```text
Figure
  └── Axes
       └── Artists
```

For maintainable code:

```python
fig, ax = plt.subplots(layout="constrained")
```

is generally a better starting point than accumulating implicit `plt.*` calls.

A good graph should be:

- correct;
- readable;
- reproducible;
- honest;
- appropriate for the final output medium.

And for export:

```text
PNG → raster, très compatible
SVG → vectoriel, web/documentation
PDF → publication/impression
```

The SVG display trick that was the old tip remains valid, but it only represents a small part of the modern Matplotlib workflow.

# 124. References

Official Matplotlib documentation:

- https://matplotlib.org/stable/
- https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html
- https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.savefig.html
- https://matplotlib.org/stable/users/explain/figure/api_interfaces.html
- https://matplotlib.org/stable/users/explain/axes/constrainedlayout_guide.html
- https://matplotlib.org/stable/users/explain/customizing.html
- https://matplotlib.org/stable/users/explain/colors/colormaps.html
- https://matplotlib.org/stable/api/backend_svg_api.html
- https://matplotlib.org/stable/gallery/misc/rasterization_demo.html

`matplotlib-inline` documentation:

- https://github.com/ipython/matplotlib-inline

Historical reference preserved from the original sheet: newsletter "Rod - Mon Shot de Data Science", 02/19/2025, "The secret to stunningly high-quality Matplotlib graphs".
