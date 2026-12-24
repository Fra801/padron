# Registro de Personas (GitHub Pages + Firebase)

Sitio estático: un solo `index.html` que habla directo con Firestore. No depende de Apps Script ni de ningún servidor propio.

## Puesta en marcha

1. **Firebase**: la configuración (`firebaseConfig`) ya está en `index.html`.
2. **Autenticación**: Authentication > *Sign-in method* > habilitar **Google**.
3. **Dominio autorizado**: Authentication > Configuración > *Dominios autorizados* > agregar `fra801.github.io`.
4. **Reglas**: Firestore > Reglas. Pegar el contenido de `firestore.rules` y **Publicar**. Solo los mails de la lista pueden leer y escribir.
5. **GitHub Pages**: Settings > Pages > *Deploy from a branch* > `main` / `(root)`.

## Seguridad

La `apiKey` de Firebase en un sitio web **no es secreta**. Lo que protege los datos son las **reglas de Firestore** y el login con Google.

## Búsqueda

- **Principal**: por DNI (prefijo), con o sin puntos. El documento se guarda siempre sin puntos.
- **Avanzada**: apellido, nombre, apodo (por cómo empieza), calle y/o barrio (al menos uno; el barrio se escribe a mano o, con una localidad elegida, se elige de un desplegable), más edad desde/hasta, sexo (M/F) y localidad (desplegables) para acotar.
- **Calle**: si se eligió una **localidad**, la calle se elige de un desplegable alfabético con las calles de esa localidad y se busca exactamente esa calle (resultados ordenados por número). Sin localidad, se escribe y se busca por prefijo, así que hay que escribirla como empieza en la base (ej. `BELGRANO`); si se combina con apellido o nombre, busca el texto en cualquier parte del nombre de la calle.
- **Lista de calles**: se arma la primera vez que se elige cada localidad (~1 lectura por calle distinta) y queda guardada en `meta/calles_<localidad>`. Para rehacerla (por calles cambiadas o borradas), elegir la localidad y tocar **Actualizar calles**, debajo del desplegable. **Actualizar listas** también la rehace.
- Los datos se buscan en MAYÚSCULAS. Apellido, nombre, apodo y calle escrita se encuentran **con o sin acentos** (GARCIA y GARCÍA dan lo mismo).

## Datos y colección

Los datos están en la colección `padron` y el ID de cada documento es el **número de documento** (si un número está repetido entre personas distintas, el ID es `número_tipo_sexo`). Se va cargando con `migrar.py` (19.000 registros por día en el plan gratis). La app trabaja únicamente con lo que hay en `padron`; la colección vieja `personas` ya no se usa.

Campos: apellido, nombre, sexo, apodo, tipoDoc, numDoc, fnac, ffall, edad, barrio, sector, manzana, lote, modulo, escalera, calle, domNum, piso, domDepto, camino, parcela, casa, ruta, km, localidad, depto, provincia, apellidoPadre, nombresPadre, padreVive, apellidoMadre, nombresMadre, madreVive, apellidoHijo1…apellidoHijo10, nombresHijo1…nombresHijo10 (del 3 en adelante solo si tienen datos), profesion, telefono, obs, modalidad, apellidoConyuge, nombresConyuge, apellidoEx1…apellidoEx10, nombresEx1…nombresEx10 (los de ex cónyuges solo si tienen datos).

## Ficha

En la ficha **solo se muestran los campos que tienen datos** (y las secciones que tengan al menos uno). El *¿Vive?* del padre o de la madre no se muestra si no hay apellido ni nombre de esa persona. Al tocar *Editar* aparecen todos los campos para poder completarlos. Al crear un registro nuevo, el ID es el número de documento. En el domicilio, la localidad va primero al editar y, al mostrar el registro, al final (localidad, departamento, provincia).

## Listas desplegables

El formulario (alta y edición) ofrece desplegables de **tipo de documento, localidad, departamento y provincia**, con los valores que ya existen en la base. Las búsquedas usan la misma lista de localidades. La edad va de 0 a 110, y "Edad hasta" arranca un año después de "Edad desde".

Se guardan en el documento `meta/filtros` (`localidades`, `departamentos`, `provincias`, `tiposDoc`) y se generan desde la propia app: la primera vez que faltan se arman solas, y después, en *Búsqueda avanzada*, tocar **Actualizar listas** cuando aparezcan valores nuevos en la base. Cuesta aproximadamente una lectura por valor distinto, no por persona.

Al elegir la **localidad** en el formulario se completan solos el **departamento** y la **provincia**, con los que ya tienen otras personas de esa localidad en la base (se pueden cambiar a mano).

En el formulario, con una localidad elegida, el **barrio** es un desplegable con los barrios de esa localidad, con la opción **Agregar otro barrio**. La lista se arma la primera vez (~1 lectura por barrio distinto), queda en `meta/barrios_<localidad>` y se rehace con **Actualizar barrios**.

La **modalidad delictiva** es un desplegable con las modalidades habituales y la opción **Agregar otra modalidad**; las agregadas quedan en `meta/modalidades`.

Si una persona ya tiene un valor que no figura en la lista, la ficha lo conserva al editar. En un registro nuevo hay que elegir el tipo de documento.

## Índices de Firestore

Al buscar con una localidad elegida, Firebase pide un índice compuesto (apellido + localidad, nombre + localidad, apodo + localidad, calle + localidad y barrio + localidad). La app muestra un botón **Crear índice**: confirmarlo y esperar 1–2 minutos. Es un paso único.

## Ordenar direcciones

Al pie de la app. **Exportar** baja los domicilios de toda la localidad (agrupados, sin nombres ni DNI). **Aplicar correcciones** toma un archivo `{ localidad, reglas: [{ si, poner }] }`, muestra el antes y el después, descarga una copia y recién modifica al confirmar. **Deshacer con una copia** restaura esos valores.

Lo leído se guarda en el navegador: si se agota el cupo diario de lecturas (50.000 en el plan gratis), al tocar de nuevo el botón sigue donde quedó. Se aplican hasta 19.500 cambios por vez; el resto, otro día con el mismo archivo.

Los archivos exportados y las copias no se suben a este repositorio (es público). Cada cambio es una escritura de Firestore (20.000 por día en el plan gratis, compartidas con `migrar.py`).

## Vínculos familiares

Padre, madre, cónyuge, hijos y ex cónyuges tienen un campo **DNI**. Al escribirlo se busca en el padrón y se completan apellido y nombre. El registro guarda esos DNI (`dniPadre`, `dniMadre`, `dniConyuge`, `dniHijo1…10`, `dniEx1…10`) y la lista `vinculos`. Al abrir la ficha de una persona se consultan los registros que la tienen en `vinculos` y se muestran junto con los cargados en la ficha, bajo Padres, Cónyuge, Ex cónyuges o Hijos/as; Para padres e hijos no se escribe nada en el registro del familiar. Cónyuge y ex cónyuges sí se guardan en los dos registros: al guardar uno se completa (o se quita) en el otro, sin pisar a un cónyuge distinto ya cargado; si la otra persona se crea después, los trae al crearla. En la ficha esos DNI no se muestran: aparece **Ver ficha** solo si el familiar está en el padrón (si todavía no está, se enlaza solo cuando se cree su registro).


## Fallecidos

Las personas con fecha de fallecimiento se muestran con el nombre en color bordó (ficha, resultados y familiares). Con fecha de fallecimiento aparece el campo **Modo de fallecimiento** (desplegable: infarto, ACV, varios cánceres, neumonía, COVID-19, insuficiencias, enfermedad (otra), muerte natural, accidente de tránsito, accidente laboral, accidente doméstico, homicidio, suicidio, ahogamiento, incendio, sobredosis, se desconoce, otro). Si se borra la fecha, el modo se borra al guardar.
