# One bird, several names

[Back to Pluma](README.md) · [Español](como-funciona.md)

The [Andean Motmot](https://yeehawadvisory.com/plumaplot/#FP076) is known in Colombia as the *barranquero andino*. Its scientific name is *Momotus aequatorialis*. Pluma and [PlumaPlot](https://github.com/yeehawadvisory/plumaplot) use the same ID for this bird, `FP076`.

## The motmot in Python

[Explore the palette](https://yeehawadvisory.github.io/plumaplot/#FP076) or use the bird’s ID, English name, Spanish name or scientific name in Python.

```python
import plumaplot as pp

colors = pp.palette("FP076")
assert pp.palette("Barranquero andino") == colors
assert pp.palette("Andean Motmot") == colors
assert pp.palette("Momotus aequatorialis") == colors
print(*colors)
print(pp.accent("FP076"))
```

```text
#102E56 #055C92 #027B9E #079BAA #54B1A5 #81C69E #F2D798
#AC2234
```

Accents and capitalization are optional. If you remember only part of the name, `pp.search("motmot")` returns matching catalog entries. Use `pp.names("FP076")` to see which common names select this palette.

## Why the red sits outside the scale

The higher the value on this scale, the lighter the color. On a lightness scale of 0 for black to 100 for white, the second blue measures **37**, the pale gold **87** and the red iris **38**. Putting the red after the gold would make the highest value look almost as dark as the second lowest.

These are rounded CIELAB lightness values for the chart colors. In the [published measurements for the motmot](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/plumaplot/seven.csv#L77), each step got lighter in the original scale and in [five simulations of color vision differences](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/benchmarks/README.md).

## What if I don’t know the bird’s name?

Save the photo in [My diary](https://yeehawadvisory.com/plumaplot/#diario). If you ask for help, **Send** shares a copy and the city or region you choose to include. Your notes stay on your device. Pluma uses a private receipt to retrieve the reply without an email address or an account. Clearing the app’s data can erase the diary and the receipt, so keep your original photos.

If we identify a species missing from the guide, I can count requests for it without putting anyone’s photo or location in the catalog. Each bird in Pluma gets seven colors. I add a palette to PlumaPlot only when it offers a useful choice for a chart that the existing collection doesn’t cover.

Federico Rubiano · [Open Pluma](https://yeehawadvisory.com/plumaplot/)
