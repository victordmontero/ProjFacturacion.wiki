###Este proyecto consta de otros dos proyectos:

- __ProjFacturario ->__ Que contiene los formularios y la lógica del programa.
- __.DAL->__ Que contiene los metodos de acceso a datos y los modelos.

En el **ProjFacturario** los formularios se agregaran Paquete de Formularios y estos deben de estar nombrados con la convencion **PascalCase** y con el prefijo **_Frm_**. Ejemplo: `FrmCliente`

En el **.DAL** se creara el acceso a datos utilizando el _patron repositorio_. Este patron desliga el codigo para acceso a datos de las demas capas (proyectos).

En la carpeta `docs` se puede encontrar los diagramas y documentacion del proyecto.
En la carpeta `db` se puede encontrar el script de la base de datos.

Para hacer cualquier modificacion al proyecto se debe crear un branch con su nombre.

Por ejemplo:

`git branch VictorDev`

Para mas documentacion aqui algunos materiales de ayuda:

[Pro Git (EN)](https://mega.nz/#!HtRGgADB!ohqt2tT2ZT44KVVfRsZEdyOWKsjuynjk2g7fwFf_UbM)