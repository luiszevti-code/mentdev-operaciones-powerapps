# Gestor de Servicios y Cotizaciones

Aplicación de lienzo en Power Apps para que un cliente pueda explorar el catálogo de servicios de MentDev y solicitar una cotización. Los servicios se leen de una lista de SharePoint y cada solicitud queda registrada en otra.

## Flujo de uso

1. El usuario busca y selecciona un servicio en el **catálogo**; ve su categoría, tiempo estimado, precio base y descripción.
2. Pulsa **Solicitar Cotización**: la app abre el formulario con el servicio y el presupuesto ya precargados.
3. Completa su nombre y correo (y notas, si desea) y pulsa **Enviar Cotización**.
4. La app valida los datos y guarda la solicitud en la lista `MentDev_Cotizaciones`.

## Capturas

### Catálogo de servicios
![Catálogo de servicios](capturas/01-catalogo-servicios.png)

### Formulario de solicitud
El servicio de interés y el presupuesto estimado se rellenan automáticamente al elegir el servicio en el catálogo.

![Formulario de solicitud de cotización](capturas/02-formulario-solicitar-cotizacion.png)

### Datos en SharePoint
![Lista MentDev_Servicios](capturas/03-lista-servicios.png)

![Lista MentDev_Cotizaciones](capturas/04-lista-cotizaciones.png)

> Los registros de `MentDev_Cotizaciones` son datos de ejemplo. La columna de correo está difuminada.

## Modelo de datos

**`MentDev_Servicios`**

| Columna | Tipo | Descripción |
|---|---|---|
| Servicio (Title) | Texto | Nombre del servicio |
| Categoria | Elección | Engineering Solutions, AI & Data Intelligence, Sports Tech, Neurotech, etc. |
| PrecioBase | Moneda | Precio base en soles (S/) |
| TiempoEstimado | Texto | Por ejemplo, "3 a 4 semanas" |
| Descripcion | Varias líneas de texto | Detalle del servicio |

**`MentDev_Cotizaciones`**

| Columna | Tipo | Descripción |
|---|---|---|
| Cliente (Title) | Texto | Nombre del cliente |
| Correo | Texto | Correo de contacto |
| ServicioInteres | Texto o elección | Servicio solicitado |
| PresupuestoEstimado | Moneda | Presupuesto precargado desde el catálogo |
| Estado | Elección | Pendiente, En Revisión, Aprobado |
| NotasAdicionales | Varias líneas de texto | Comentarios del cliente |

## Lógica principal (Power Fx)

> Las fórmulas usan `;` como separador de argumentos y `;;` entre instrucciones, según la configuración regional en español de Power Apps.

### Solicitar Cotización (botón del catálogo)

```powerfx
NewForm(Form3);;
Set(ServicioSeleccionado; RecordsGallery1.Selected);;
Navigate(Screen_Cotizacion; ScreenTransition.Cover)
```

- `NewForm` deja el formulario limpio, en modo de nuevo registro.
- `Set` guarda el servicio elegido en la galería en la variable global `ServicioSeleccionado`, que usa el formulario para precargar el servicio y el presupuesto.
- `Navigate` lleva al usuario a la pantalla del formulario con una transición de cobertura.

### Enviar Cotización

```powerfx
If(
  IsBlank(Form3.Updates.Title) || !IsMatch(Form3.Updates.Correo; Match.Email);
  Notify("Completa tu nombre y un correo válido."; NotificationType.Error);
  SubmitForm(Form3)
)
```

Valida que el nombre no esté vacío y que el correo tenga un formato válido. Si falla, muestra un aviso de error y no guarda nada. Si pasa la validación, envía el formulario a SharePoint.

### Volver al catálogo

```powerfx
Back()
```

## Posibles mejoras

- Confirmación visual tras enviar (`OnSuccess` del formulario) y limpieza del formulario.
- Flujo de Power Automate que notifique cada nueva solicitud por correo.
- Vista de seguimiento para cambiar el estado de las cotizaciones.
