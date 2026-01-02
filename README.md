# datawarehouse
This project focuses on designing and implementing a relational data warehouse using publicly available Netflix catalog data. The raw dataset is ingested and processed through a Python-based ETL pipeline, where data is cleaned, normalized, and transformed into a star schema optimized for analytical queries.

# data profiling

En esta parte analizamos la data para sacar conclusiones en base a filas columnas , consistencia , acuracy de la data y cantidad de nulls.
creamos reportes en donde mostraremos las columnas criticas y las derivables.

el csv cuenta con 8807 filas y 12 coulmnas.
![alt text](image.png)

 0   show_id       8807 non-null   object
 1   type          8807 non-null   object
 2   title         8807 non-null   object
 3   director      6173 non-null   object
 4   cast          7982 non-null   object
 5   country       7976 non-null   object
 6   date_added    8797 non-null   object
 7   release_year  8807 non-null   int64 
 8   rating        8803 non-null   object
 9   duration      8804 non-null   object
 10  listed_in     8807 non-null   object
 11  description   8807 non-null   object

 columnas que no se encontraron datos nulos: show_id, type, title, release_year, listed_in, description