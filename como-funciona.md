# Una misma ave en dos idiomas y en Python

[Volver a Pluma](README.es.md) · [English](how-it-works.md)

Si abres [esta ficha de Pluma](https://yeehawadvisory.com/plumaplot/#FP076) en español, verás *Barranquero andino*. Si un amigo abre el mismo enlace en inglés, verá *Andean Motmot*. Los dos verán la misma ilustración, el mismo nombre científico y los mismos siete colores.

Quería que, si te gustaban esos colores, pudieras usarlos en un gráfico. Podía copiar los siete códigos a mano. Pero si corregía un color en la guía, ¿cómo iba a encontrar todos los lugares donde lo había usado?

## Busca el barranquero en Python

El código `FP076` al final del enlace es el identificador permanente del ave en el catálogo. Una vez que hayas [instalado PlumaPlot 0.6.0](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/README.md#install-with-conda), prueba con el código y los dos nombres.

```python
import plumaplot as pp

colores = pp.palette("FP076")
es = "Barranquero andino"
en = "Andean Motmot"
assert pp.palette(es) == colores
assert pp.palette(en) == colores
print(*colores)
print(pp.accent("FP076"))
```

```text
#102E56 #055C92 #027B9E #079BAA #54B1A5 #81C69E #F2D798
#AC2234
```

La guía y la biblioteca de Python toman los colores de un mismo catálogo. Comparé las 150 aves de la guía con las de PlumaPlot 0.6.0 usando el código de cada ave. Los 1.050 colores coincidieron en el mismo orden. Si dos colores cambian de lugar, esta prueba lo detecta. Contarlos no bastaría.

## Por qué el rojo va aparte

Ordené los siete colores para que los valores más altos se vieran más claros.

En una escala de claridad que va de 0 para el negro a 100 para el blanco, el segundo azul mide **37**, el dorado claro **87** y el rojo del iris **38**. Si pusiera el rojo después del dorado, el valor más alto se vería casi tan oscuro como el segundo más bajo. Por eso uso el rojo para destacar un dato.

Esas cifras son valores redondeados de claridad CIELAB, calculados a partir de los colores del gráfico. En [las pruebas publicadas](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/plumaplot/seven.csv#L77), cada paso fue más claro que el anterior tanto en la escala original como en [cinco simulaciones de diferencias en la visión del color](https://github.com/yeehawadvisory/plumaplot/blob/v0.6.0/benchmarks/README.md). Las simulaciones permiten detectar si se invierte el orden. Para saber qué tan bien se interpreta el gráfico hay que probarlo con personas.

## ¿Y si el ave todavía no está en la guía?

Puedes guardar un ave sin identificar en [Mi diario](https://yeehawadvisory.com/plumaplot/#diario). Si pides ayuda, Pluma envía una copia de la foto y la ciudad o región que decidas compartir. Tus notas quedan en tu dispositivo. La aplicación guarda un código privado para consultar la respuesta sin que tengas que abrir una cuenta ni dar tu correo. Conserva la foto original. Si borras los datos de la aplicación, puedes perder el diario y el código.

Si la especie falta en la guía, puedo contar las solicitudes sin incluir fotos ni ubicaciones en el catálogo. Cada ave nueva de Pluma recibe siete colores. Para incluir una escala en PlumaPlot, evalúo por separado qué aporta frente a las que ya existen.

¿Tus clientes tienen que saber el nombre exacto de algo para encontrarlo en tu catálogo? [Cuéntame cómo lo llaman y dónde se pierden al buscarlo.](https://yeehawadvisory.com/contact)

Federico Rubiano · [Abrir Pluma](https://yeehawadvisory.com/plumaplot/)
