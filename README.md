npm run dev



# Herramienta de Diagramado UML Web

Una aplicación web para crear, guardar y gestionar proyectos de diagramas UML. La aplicación permite a los usuarios registrarse, iniciar sesión y trabajar en un lienzo interactivo para diseñar sus diagramas.

## Características Principales

-   **Autenticación de Usuarios:** Sistema completo de registro e inicio de sesión.
-   **Gestión de Proyectos:** Crear, ver y administrar múltiples proyectos de diagramado.
-   **Lienzo Interactivo:** Una pizarra en tiempo real para dibujar diagramas UML (Clases y Relaciones).
-   **Persistencia de Datos:** Los proyectos y diagramas se guardan en una base de datos MySQL.
-   **Generación de Código:** Conversión de diagramas UML a código Spring Boot (Java).
-   **Colaboración en Tiempo Real:** Uso de Socket.IO para permitir la edición simultánea de diagramas.
-   **Integración con Gemini:** Generación de diagramas a partir de descripciones en lenguaje natural e imágenes.

## Tecnologías Utilizadas

-   **Backend:** Node.js, Express.js
-   **Frontend:** EJS (Embedded JavaScript templates)
-   **Base de Datos:** MySQL
-   **Autenticación:** bcryptjs, express-session
-   **Comunicación en Tiempo Real:** Socket.IO
-   **Desarrollo:** nodemon

## Esquema de la Base de Datos

Se utilizan dos tablas principales: `users` para la gestión de usuarios y `proyecto` para almacenar los diagramas.

```sql
-- Tabla de usuarios
CREATE TABLE `users` (
    `id` int NOT NULL AUTO_INCREMENT,
    `user` varchar(255) NOT NULL,
    `name` varchar(255) NOT NULL,
    `rol` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
    `pass` varchar(255) NOT NULL,
    PRIMARY KEY (`id`)
);

-- Tabla de proyectos
CREATE TABLE `proyecto` (
    `id` int NOT NULL AUTO_INCREMENT,
    `name` varchar(50) NOT NULL,
    `link` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
    `user_id` int NOT NULL,
    `objetos` json DEFAULT NULL,
    PRIMARY KEY (`id`),
    FOREIGN KEY (`user_id`) REFERENCES `users`(`id`)
);
```

## Instalación y Puesta en Marcha

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/JorgeLuisTorrezGarcia/Diagram-To-SpringBoot.git
    ```
2.  **Instalar dependencias:**
    ```bash
    npm install
    ```
3.  **Configurar variables de entorno:**
    Crear una carpeta env y dentro el archivo `.env` en la raíz del proyecto y añadir las credenciales de la base de datos:
    ```
    DB_HOST=localhost
    DB_USER=root
    DB_PASSWORD=tu_contraseña
    DB_DATABASE=nombre_de_la_bd

    GEMINI_API_KEY=
    ```
4.  **Ejecutar la aplicación:**
    ```bash
    npm run dev
    ```
    La aplicación estará disponible en `http://localhost:3000`.

## Manual de Usuario

A continuación se muestra el flujo de uso de la aplicación.

### 1. Inicio de Sesión
Página principal donde el usuario puede ingresar sus credenciales.

![Login](img/login.png)

### 2. Vista de Proyectos
Una vez iniciada la sesión, el usuario ve la lista de sus proyectos existentes y puede crear uno nuevo.

![Proyectos](img/proyectos.png)

### 3. Lienzo de Diagramado
Al crear o seleccionar un proyecto, se accede a la pizarra interactiva para dibujar.

![Lienzo](img/lienzo.png)

### 4. MANUAL DE USUARIO
Nombre del proyecto

![Manual 1](img/manual1.png)


![Manual 2](img/manual2.png)


![Manual 3](img/manual3.png)


![Manual 4](img/manual4.png)


![Manual 5](img/manual5.png)


![Manual 6](img/manual6.png)


![Manual 7](img/manual7.png)

### EJEMPLO DE JSON DE UN DIAGRAMA
```json
{
  "classes": [
    {
      "id": "_zjhgfi5ob",
      "name": "Cliente",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "nombre",
          "type": "String"
        },
        {
          "name": "apellido",
          "type": "String"
        },
        {
          "name": "email",
          "type": "String"
        },
        {
          "name": "telefono",
          "type": "String"
        },
        {
          "name": "direccion",
          "type": "String"
        },
        {
          "name": "fechaRegistro",
          "type": "LocalDateTime"
        }
      ]
    },
    {
      "id": "_kuzfmyfeb",
      "name": "Producto",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "nombre",
          "type": "String"
        },
        {
          "name": "descripcion",
          "type": "String"
        },
        {
          "name": "precio",
          "type": "BigDecimal"
        },
        {
          "name": "stock",
          "type": "Integer"
        },
        {
          "name": "categoria",
          "type": "String"
        }
      ]
    },
    {
      "id": "_bipn1hclf",
      "name": "Venta",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "fechaVenta",
          "type": "LocalDateTime"
        },
        {
          "name": "total",
          "type": "BigDecimal"
        },
        {
          "name": "estado",
          "type": "String"
        }
      ]
    },
    {
      "id": "_6k6n7yx90",
      "name": "DetalleVenta",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "cantidad",
          "type": "Integer"
        },
        {
          "name": "precioUnitario",
          "type": "BigDecimal"
        },
        {
          "name": "subtotal",
          "type": "BigDecimal"
        }
      ]
    },
    {
      "id": "_jos28e89f",
      "name": "Usuario",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "nombreUsuario",
          "type": "String"
        },
        {
          "name": "password",
          "type": "String"
        },
        {
          "name": "rol",
          "type": "String"
        },
        {
          "name": "email",
          "type": "String"
        }
      ]
    },
    {
      "id": "_1wnnw86wh",
      "name": "Pago",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "monto",
          "type": "BigDecimal"
        },
        {
          "name": "fechaPago",
          "type": "LocalDateTime"
        },
        {
          "name": "metodoPago",
          "type": "String"
        },
        {
          "name": "estado",
          "type": "String"
        },
        {
          "name": "numeroTransaccion",
          "type": "String"
        }
      ]
    },
    {
      "id": "_evkh8k0fg",
      "name": "Prestamo",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "fechaPrestamo",
          "type": "LocalDateTime"
        },
        {
          "name": "fechaDevolucionEstimada",
          "type": "LocalDateTime"
        },
        {
          "name": "fechaDevolucionReal",
          "type": "LocalDateTime"
        },
        {
          "name": "monto",
          "type": "BigDecimal"
        },
        {
          "name": "estado",
          "type": "String"
        }
      ]
    },
    {
      "id": "_cmfv47hpn",
      "name": "DetallePrestamo",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "cantidad",
          "type": "Integer"
        }
      ]
    },
    {
      "id": "_sp9zrnihb",
      "name": "PagoPrestamo",
      "attributes": [
        {
          "name": "id",
          "type": "Long"
        },
        {
          "name": "monto",
          "type": "BigDecimal"
        },
        {
          "name": "fechaPago",
          "type": "LocalDateTime"
        },
        {
          "name": "estado",
          "type": "String"
        }
      ]
    }
  ],
  "relationships": [
    {
      "id": "_a4kyajzzx",
      "sourceId": "_zjhgfi5ob",
      "targetId": "_bipn1hclf",
      "type": "one_to_many"
    },
    {
      "id": "_hk2w4gvku",
      "sourceId": "_bipn1hclf",
      "targetId": "_6k6n7yx90",
      "type": "one_to_many"
    },
    {
      "id": "_d8z6almkn",
      "sourceId": "_kuzfmyfeb",
      "targetId": "_6k6n7yx90",
      "type": "one_to_many"
    },
    {
      "id": "_mvaxcgvga",
      "sourceId": "_jos28e89f",
      "targetId": "_bipn1hclf",
      "type": "one_to_many"
    },
    {
      "id": "_jaxyb5zbp",
      "sourceId": "_bipn1hclf",
      "targetId": "_1wnnw86wh",
      "type": "one_to_many"
    },
    {
      "id": "_b24tn552s",
      "sourceId": "_zjhgfi5ob",
      "targetId": "_evkh8k0fg",
      "type": "one_to_many"
    },
    {
      "id": "_h63m8rj2h",
      "sourceId": "_evkh8k0fg",
      "targetId": "_cmfv47hpn",
      "type": "one_to_many"
    },
    {
      "id": "_fa3lkcz4e",
      "sourceId": "_kuzfmyfeb",
      "targetId": "_cmfv47hpn",
      "type": "one_to_many"
    },
    {
      "id": "_sxj0swdhl",
      "sourceId": "_evkh8k0fg",
      "targetId": "_sp9zrnihb",
      "type": "one_to_many"
    },
    {
      "id": "_qipxyr3b1",
      "sourceId": "_jos28e89f",
      "targetId": "_evkh8k0fg",
      "type": "one_to_many"
    }
  ]
}
```