## **LISTA DE ENDPOINTS**


| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/reports` | Obtener todos los reportes |
| `GET` | `/reports/{id}` | Obtener reporte con ID |
| `POST` | `/reports` |  crear nuevo reporte |
| `DELETE` | `/reports/{id}` | Eliminar reporte con ID |
| `PUT` | `/reports/{id}` | Actualizar reporte con ID |


## LISTA DE CONTROLADORES

- **getReports**
    - Obtiene todos los reportes de la base de datos
    - Retorna una lista de reportes
<br/>
- **getReportById**
    - Obtiene y retorna un reporte por su ID
    - Retorna los datos del reporte
<br/>
- **createReport**
    - Crea un reporte y lo guarda en la base de datos
    - Retorna el reporte creado o un mensaje de confirmación
<br/>
- **deleteReport**
    - Eliminar un reporte por su ID 
    - Retorna un mensaje de confirmación
<br/>
- **updateReport**
    - Actualiza un reporte por su ID
    - Retorna el reporte actualizado o un mensaje de confirmación
