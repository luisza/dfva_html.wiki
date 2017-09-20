# Comunicación de aplicaciones con el componente de navegadores

Para comunicarse con el cliente web se requieren 3 vistas:

* Una de autenticación
* Una de Firma
* Una de estado de Firma

La vista de estado de firma es utilizada tanto en firma como autenticación y utiliza el identificador de transacción provisto por el FVA-BCCR.

## Respuesta a la recepción de peticiones de firma y autenticación

Las vistas que respondan a las peticiones de firma y autenticación varían dependiendo del framework y lenguaje de programación por lo que no son incluidas en este repositorio, pero pueden hacer uso de los clientes provistos en DFVA para obtener los datos necesarios.

**data-url** Corresponde al atributo del botón donde se especifica la vista que para tramitar estas solicitudes.

Las vistas que respondan a peticiones deberán realizarlo en JSON.

Un ejemplo de petición exitosa es:

```javascript
{
  'FueExitosaLaSolicitud': True,
  'TiempoMaximoDeFirmaEnSegundos': 240,
  'TiempoDeEsperaParaConsultarLaFirmaEnSegundos': 2,
  'CodigoDeVerificacion': '07329B',
  'IdDeLaSolicitud': 2,
  'DebeMostrarElError': False,
  'DescripcionDelError': '',

}
```

En caso de que un error ocurra se tendrá una respuesta como esta.

```javascript
{
  'FueExitosaLaSolicitud': False,
  'TiempoMaximoDeFirmaEnSegundos': 240,
  'TiempoDeEsperaParaConsultarLaFirmaEnSegundos': 2,
  'CodigoDeVerificacion': '',
  'IdDeLaSolicitud': 2,
  'DebeMostrarElError': True,
  'DescripcionDelError': 'Mensaje a mostrar al usuario',

}
```

Nótese que, cuando *FueExitosaLaSolicitud* es False, *DebeMostrarElError* debe ser True y un mensaje debe enviarse en *DescripcionDelError* para mostrarse al usuario.
 