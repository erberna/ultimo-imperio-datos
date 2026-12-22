# EL ÚLTIMO IMPERIO — datos históricos

Este repositorio contiene el catálogo histórico del juego: las unidades, las
habilidades, los escenarios, las campañas, los mapas, la cronología y el
glosario, con sus fuentes y fechas.

El juego lleva una copia de estos datos dentro del binario para funcionar sin
conexión, pero el catálogo es un documento vivo: corregir una fecha o añadir
una fuente no debería exigir una versión nueva del juego. Por eso el juego
descarga este archivo al arrancar y, si no puede o el archivo no es válido,
sigue con la copia que lleva dentro.

## Cómo lo consume el juego

- La URL por defecto es
  `https://raw.githubusercontent.com/erberna/ultimo-imperio-datos/main/datos_juego.json`.
- Se puede cambiar con `--datos <url>` o con la variable
  `ULTIMO_IMPERIO_DATOS_URL`.
- El juego guarda una copia en disco un día y compara la versión del
  catálogo: un archivo con una versión que el juego no entiende se rechaza y
  se usa la copia local.

## Estructura

- `datos_juego.json`: el catálogo completo en un solo archivo.
- `historial.json`: quién publicó cada versión y cuándo.

## Publicar un cambio

El catálogo se genera desde el repositorio del juego:

```bash
python3 herramientas/publicar_datos.py --repo ../ultimo-imperio-datos
```

El flujo automático de este repositorio vuelve a generarlo cada noche, de
modo que una corrección en el juego llega aquí sin tocar nada a mano.
