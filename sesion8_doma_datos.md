Sesión 8 Más sobre doma (manejo) de datos
================
Kimberley Isabel Orozco Cornejo
2023-03-19

# Limpieza de nombres con janitor

En sesiones anteriores aprendimos que al seleccionar variables para un
conjunto de datos, hay que tener cuidado cuando los nombres tienen
espacios o caracteres especiales. Por ejemplo, suponga que estamos
trabajando con el conjunto de datos salud.

``` r
datos_salud <- read_excel("datos/salud.xlsx") # Lee los datos de excel y los carga a R
```

Los nombres de las columnas son

``` r
colnames(datos_salud)
```

    ## [1] "Codigo iso3"      "anio"             "edad 0-17"       
    ## [4] "edad 18-adelante"

Por lo tanto si queremos seleccionar solo la columna Codigo iso3 debemos
hacerlo colocando el nombre de la columna entre comillas:

``` r
datos_salud |> 
  select(`Codigo iso3`)
```

    ## # A tibble: 225 × 1
    ##    `Codigo iso3`
    ##    <chr>        
    ##  1 AFG          
    ##  2 ALB          
    ##  3 ALB          
    ##  4 ARG          
    ##  5 ARM          
    ##  6 ARM          
    ##  7 ARM          
    ##  8 AZE          
    ##  9 BGD          
    ## 10 BGD          
    ## # ℹ 215 more rows

Si tenemos que realizar muchas manipulaciones de datos, esto a veces
puede resultar tedioso. Una opción podría ser cambiar los nombres de las
columnas manualmente con rename, otra puede ser utilizar la función
clean_names de janitor de la siguiente manera:

``` r
datos_salud <- datos_salud |> 
  clean_names()
```

Ahora, los nombres de las columnas son automáticamente “limpiados” con
las recomendaciones para el lenguaje R:

``` r
colnames(datos_salud)
```

    ## [1] "codigo_iso3"      "anio"             "edad_0_17"       
    ## [4] "edad_18_adelante"

La función clean_names limpia los nombres de las columnas, colocándolos
en minúscula, y además utilizando \_ para concatenar palabras si la
columna tiene más de una.

Ahora, si queremos seleccionar la columna codigo_iso3 podemos hacerlo
así:

``` r
datos_salud |> 
  select(codigo_iso3)
```

    ## # A tibble: 225 × 1
    ##    codigo_iso3
    ##    <chr>      
    ##  1 AFG        
    ##  2 ALB        
    ##  3 ALB        
    ##  4 ARG        
    ##  5 ARM        
    ##  6 ARM        
    ##  7 ARM        
    ##  8 AZE        
    ##  9 BGD        
    ## 10 BGD        
    ## # ℹ 215 more rows

# Joins con dplyr

En ocasiones, necesitamos hacer uniones entre tablas para poder
enriquecer la información que queremos analizar. Para enriquecer datos
con información de otras tablas, contamos con los joins de la librería
dplyr.

Por ejemplo, suponga que a los datos_salud, usted les quiere añadir una
nueva columna que indique el nombre de los países. Usted cuenta con otro
conjunto de datos llamado informacion_paises en formato csv que contiene
los nombres de los países de acuerdo a sus codigos iso entre otra
información.

Ejercicio.

Cargue los datos de informacion_paises.csv:

``` r
informacion_paises <- read.csv("datos/informacion_paises.csv")
```

Visualice los datos que acaba de cargar:

``` r
View(informacion_paises)
```

Para añadir el nombre del país a datos salud vamos a utilizar un
left_join. Un left_join es una función que nos permite unir 2 conjuntos
de datos por medio de una llave común, conservando todos los datos del
conjunto de datos de la izquierda.

En este caso, al examinar informacion_paises, vemos que la columna que
tiene el codigo iso3 se llama iso3, entonces el cruce se hace así:

``` r
datos_salud_con_pais <- left_join(datos_salud, informacion_paises,
                                   by = c("codigo_iso3" = "iso3"))
```

Observe el conjunto de datos creado:

``` r
View(datos_salud_con_pais)
```

Acá es importante ver que debe tener cuidado al hacer los joins, pues el
resultado contendrá todas las columnas de ambas tablas. Una buen técnica
es primero elegir las columnas que queremos conservar y luego hacer el
join.

Por ejemplo:

``` r
informacion_paises_iso3 <- informacion_paises |> 
  select(nombre, iso3)
```

Ahora sí, hacemos el join:

``` r
nuevos_datos_salud_con_pais <- left_join(datos_salud, informacion_paises_iso3,
                                   by = c("codigo_iso3" = "iso3"))
```

Si queremos reacomodar el orden de las columnas, podemos usar otra
función de dplyr llamada relocate:

``` r
datos_salud_con_pais_ordenado <- nuevos_datos_salud_con_pais |> 
  relocate(nombre, 
           codigo_iso3, 
           anio, 
           edad_0_17, 
           edad_18_adelante)
```

Práctica

1.  Elimine la columna codigo_iso3 del dataset
    datos_salud_con_paises_ordenado.

``` r
datos_salud_paises_ordenado_iso3 <- datos_salud_con_pais_ordenado |> 
  select(-codigo_iso3)
```

2.  Suponga que ahora usted quiere añadir la columna llamada name y
    phone_code de cada país al dataset que obtuvo en el punto anterior.
    Escriba el código correspondiente para lograr esto:

``` r
nombre_phone_name <- informacion_paises |> 
  select(nombre, name, phone_code)

nuevos_datos_salud_con_name_phone <- left_join(datos_salud_paises_ordenado_iso3,nombre_phone_name, 
                                               by = "nombre")
```

3.  Ordene los datos de acuerdo a la columna año en orden ascendente.

``` r
datos_salud_paises_ordenado_iso3 |> 
  arrange(anio)
```

    ## # A tibble: 225 × 4
    ##    nombre    anio edad_0_17 edad_18_adelante
    ##    <chr>    <dbl>     <dbl> <chr>           
    ##  1 Armenia   2000        93 87              
    ##  2 Camboya   2000        10 13              
    ##  3 Colombia  2000        87 86              
    ##  4 Egipto    2000        54 54              
    ##  5 Etiopía   2000         5 5               
    ##  6 Gabón     2000        86 87              
    ##  7 Haití     2000        26 31              
    ##  8 Malawi    2000        53 55              
    ##  9 Namibia   2000        75 74              
    ## 10 Perú      2000        57 58              
    ## # ℹ 215 more rows

4.  Obtenga el promedio de personas con edad menor o igual a 17 que
    fueron diagnosticadas por año.

# Manejo de NAs con tidyr

Utilzaremos este sencillo conjunto de datos de ejemplo

``` r
datos_ficticios <- tibble(id = c(254, 254, 254, 369, 369, 369, 147, 147, 147),
                          sitio = c("NORTE", "SUR", "ESTE", "NORTE", "SUR",
                                    "ESTE", "NORTE", NA, "ESTE"),
                          valor = c(2500, NA, 1000, NA, 3700, 800, 4200, 2500, NA)
)
```

Para filtrar los registros que son NA para alguna columna, podemos
hacerlo de la siguiente manera.

``` r
datos_na <- datos_ficticios |> 
  filter(is.na(valor)) # Filtra en donde valor sea na
```

La expresión anterior filtra los registros donde la columna valor es NA.

Si queremos dejar solamente aquellas filas en donde no haya ningún NA,
podemos usar la función drop_na()

``` r
datos_ficticios_sin_na <- datos_ficticios |> 
  drop_na()
```

Si quisiéramos reemplace todos los NA con algún valor, podemos hacerlo
usando la función replace_na() de tidyr. Por ejemplo:

``` r
datos_ficticios_sin_na <- datos_ficticios |> 
  mutate(valor = replace_na(valor, 0))
```

Práctica

1.  Filtre datos_ficticios para obtener solo aquellas filas en donde la
    columna sitio sea NA.

2.  Filtre datos_ficticios para obtener solo aquellas filas en donde la
    columna sitio no sea NA.

3.  Escriba el código para que en los campos en donde sitio sea NA,
    aparezca la palabra “Sin información”.
