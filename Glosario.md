## Glosario

| Concepto | Descripción       | Observaciones      |
|----------|-------------------|--------------------|
| UsuarioPlataforma |Representa el usuario que hace uso de la aplicación. Puede editar las características de un viajero, ademas de crearlo, eliminarlo etc.. Puede editar las características de una actividad, puede crearlas, cerrarlas e inclusive eliminarlas si no posee un gasto asociado. Puede generar cualquiera de los dos tipos de reportes. Puede agregar y relacionar los gastos de las actividades para posteriormente generar los reportes. |
|Viajero |__Clase__ que representa el usuario de las actividades. | |
|Actividad |__Clase__ que representa la accion en que participa(n) el(los) viajeros. | |
|Gasto |__Clase__ que representa el concepto de costeo económico llevado a cabo por un viajero como objeto de la ejecución de alguna actividad. | |
|Reporte |Representa el calculo de la plataforma que resume el balance económico de gastos de acuerdo al tipo de reporte solicitado | |
|tipoReporte |Representa los dos tipos posibles de reporte de gastos, ya sea por viajero o de compensación. | |
|Viajero-Actividad |Relaciona el viajero y las actividades en las que participa, un viajero puede ser asignado/participar de varias actividades y una actividad puede ser ejecutada por varios viajeros.  | |
|Viajero-Gasto |Relación de agregación que representa los gastos que son costeados por un viajero con motivo de su participación en una actividad, por tanto un viajero puede costear varios gastos y un gasto solo es generado por un único viajero. Un gasto no tiene sentido si un viajero es eliminado. | |
|Actividad-Gasto |Relaciona los gastos que ocurren por motivo de la ejecución de una actividad, una actividad puede tener 1 o más gastos, mientras que un gasto solo puede pertenecer a una actividad. Es una relación de agregación dado que un gasto no tiene sentido si una actividad es eliminada. | |