## Algoritmo de Knuth
También conocido como algoritmo de Fisher-Yates, es un algoritmo muy usado en los juegos de azar para mezclar cartas.
El sentido de este algoritmo es sacar elementos de un arreglo e ir acomodándolos en otro arreglo hasta dejarlo vacío.

```
int[] BarajearArreglo(int[] numeros)
    {
        int[] arregloInterno = numeros.Clone() as int[];
        for(int i=0; i < arregloInterno.Length; i++)
        {
            int temporal = arregloInterno[i];
            int r = Random.Range(i, arregloInterno.Length);
            arregloInterno[i] = arregloInterno[r];
            arregloInterno[r] = temporal;
        }
        return arregloInterno;
    }
```
