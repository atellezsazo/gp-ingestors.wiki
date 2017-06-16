Los pasos para publicar son los siguientes:

1. En el repositorio de Endless y proyecto [endless-content-factory](https://github.com/endlessm/endless-content-factory) se debe subir el código en una rama con la siguiente estructura 

<pre>ID_Tarea_Phabricator/Nombre_del_sitio-Tarea 
T1234/Siglo21-ingestor2
</pre>

Nota: El commit debe indicar en ingles lo que incluye el cambio 
_Se debe tener cuidado con los espacios, identaciones_

**Recomendaciones relacionadas al código**
1. No se debe usar function() se debe usar arrow function => (En caso no se use el contexto this)
2. Debe ser cuidadoso en las variables, si no se usan no deben ser declaradas
3. Si las variables no cambian deben ser `const` 
4. Si las variables cambian se deben declararse como `let` 
5. Los promises deben incluir sentencias catch y en caso que se usen con resolve deben indicarse tambien el reject 
6. Los nombres de los ingestores debe ser: libingester-xxxxxxx
7. Las librerías y variables deben ir ordenadas de forma alfabética 
8. Las constantes globales van en mayusculas 


2. Luego de subir el commit se debe crear un Pull Request, indicando el nombre de la tarea en Phabricator en el nombre 

3. Agregar revisores a wgreenberg y syndacks y link de la tarea de phabricator 

4. El hatch generado sin errores debe ser subido a la plataforma para obtener Shard URL y Subscription ID 

Pasos en [Portal Soma](https://portal.dev-blue.soma.endless-cloud.com/applications/113#4)

1. Crear una aplicación (En caso que no exista) 

2. Crear una categoría con el nombre de lo que estamos subiendo _Nota: Debe especificarse el lenguaje en código ISO 639-1_ y llenar todos los campos obligatorios 

3. Dentro de la categoría se debe subir el **hatch** en la opción `Import hatch from tarball` 

4. Se debe esperar que el proceso se ingeste para obtener el Shard URL y Subscription ID

5. El Shard URL se obtiene desde `Distribution > Opción "PACK¨`

6. El Subscription ID se obtiene de `Distribution > view subscription` El valor se copia desde la URL 


En Phabricator:

1. Poner en Phabricator 

<pre>
Etiqueta del revisor PR: Link del PR @wgree...
Etiqueta del generador de Apps (Blog y News) @ugar... @tchx...
Subscription ID: xxxxx
Shard URL: xxxxxxx
</pre> 

2. Si la tarea tiene cambios solo se debe volver a comentar con el PR (si fuese nuevo) y el nuevo Shard URL 

3. Mover a test o code review 
