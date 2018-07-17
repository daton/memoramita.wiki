## Algoritmo de Knuth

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
