# Finding the Andean motmot by either name

[Back to Pluma](README.md) · [Español](como-funciona.md)

The [same page in Pluma](https://yeehawadvisory.com/plumaplot/#FP076) says *Andean Motmot* in English and *Barranquero andino* in Spanish. In either language, the link ends in `FP076`. That’s the permanent number for *Momotus aequatorialis* in the catalog.

I wanted someone who liked the colors in the guide to be able to use them in a chart. Keeping a second copy of the colors in Python would mean making each correction twice. The guide and [PlumaPlot](https://github.com/yeehawadvisory/plumaplot) both read from the same catalog instead.

## The motmot in Python

With PlumaPlot installed, either name returns the same seven colors as `FP076`.

```python
import plumaplot as pp

colors = pp.palette("FP076")
assert pp.palette("Barranquero andino") == colors
assert pp.palette("Andean Motmot") == colors
print(*colors)
print(pp.accent("FP076"))
```

```text
#102E56 #055C92 #027B9E #079BAA #54B1A5 #81C69E #F2D798
#AC2234
```

I compared the 150 birds in Pluma with PlumaPlot 0.6.0 by catalog number. All 1,050 colors matched in the same order.

## Why the red sits outside the scale

The higher the value on this scale, the lighter the color. On a lightness scale of 0 for black to 100 for white, the second blue measures **37**, the pale gold **87** and the red iris **38**. Putting the red after the gold would make the highest value look almost as dark as the second lowest.

These are rounded CIELAB lightness values for the chart colors. In the [published measurements for the motmot](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/plumaplot/seven.csv#L77), each step got lighter in the original scale and in [five simulations of color vision differences](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/benchmarks/README.md). Only a test with readers can tell us how accurately they read a chart.

## What if I don’t know the bird’s name?

Save the photo in [My diary](https://yeehawadvisory.com/plumaplot/#diario). If you ask for help, **Send** shares a copy and the city or region you choose to include. Your notes stay on your device. Pluma uses a private receipt to retrieve the reply without an email address or an account. Clearing the app’s data can erase the diary and the receipt, so keep your original photos.

If we identify a species missing from the guide, I can count requests for it without putting anyone’s photo or location in the catalog. Each bird in Pluma gets seven colors. I add a palette to PlumaPlot only when it offers a useful choice for a chart that the existing collection doesn’t cover.

If your customers and your catalog use different names for the same item, [send me an example](https://yeehawadvisory.com/contact).

Federico Rubiano · [Open Pluma](https://yeehawadvisory.com/plumaplot/)
