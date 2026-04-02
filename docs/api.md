## **LISTA DE ENDPOINTS**


##### **REPORTES** 
| Método | Ruta | Descripción | acceso |
| :--- | :--- | :--- | :--- |
| `GET` | `/reports` | Obtener todos los reportes | usuario |
| `GET` | `/reports/{id}` | Obtener reporte con ID | usuario |
| `POST` | `/reports` |  crear nuevo reporte | usuario |
| `DELETE` | `/reports/{id}` | Eliminar reporte con ID | admin |
| `PUT` | `/reports/{id}` | Actualizar reporte con ID | admin |

<br/>

##### FILTRAR REPORTES

El endpoint `/reports` permite aplicar filtros opcionales mediante query parameters:

| Método | Ruta |
| :--- | :--- | 
| `GET` | `/reports?type=(baches, basura, alumbrado público, etc.)` |
| `GET` | `/reports?state=(pendiente, en_proceso, resuelto)` |
| `GET` | `/reports?sort=date` |

<br/>

##### **USUARIOS**
| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `POST` | `/auth/login` | Inicia sesion |
| `POST` | `/auth/register` | Crea un usuario |





## LISTA DE CONTROLADORES

##### REPORTES

- **getReports `(/reports)`**
    - Obtener todos los reportes (con filtros opcionales)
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
<br/>

##### USUARIOS

- **register**
    - Valida datos del usuario (user, contraseña)
    - Hashea la contraseña
    - Guarda el usuario en la base de datos
    - Retorna confirmación de registro
<br/>

- **login**
    - Verifica credenciales del usuario
    - Genera un token de autenticación (JWT)
    - Retorna el token
<br/>