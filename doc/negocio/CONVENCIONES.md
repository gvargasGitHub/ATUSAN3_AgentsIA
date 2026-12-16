# Convenciones del proyecto APIs App Vendedor

Última actualización: 2026-12-16.

## 1. Alcance

Este documento contiene las convenciones propias de las APIs desarrollado con ATUSAN 3. Su ubicación dentro del proyecto es `doc/negocio/CONVENCIONES.md`.

Las especificaciones del framework se mantienen en sus archivos correspondientes. Las convenciones del proyecto se documentan aquí, sin incorporarlas al archivo `STACK.md` del framework.

Este documento se actualizará conforme se acuerden nuevas convenciones. No sustituye las reglas funcionales ni el esquema de la base de datos.

## 2. Generación de código

- La aplicación del portal es `[nombre_app]`; su código se ubica en `app/[nombre_app]`.
- Utilizar la API pública y los componentes existentes de ATUSAN 3, tomando como referencia el código disponible del framework y de la aplicación.
- Mantener consistencia entre las rutas, los Servicios, los modelos y los procedimientos invocados.

## 3. Respuestas de los Servicios

Para errores y advertencias, utilizar `$this->response->warning()`.

Utilizar `$this->response->status()` en el código generado para los Servicios.

Cuando una validación impida continuar, emitir la advertencia y finalizar la ejecución del método con `return`:

```php
if ($condicionInvalida) {
    $this->response->warning('Mensaje de validación.');
    return;
}
```

Las respuestas exitosas se generan con los métodos existentes de ATUSAN, según el tipo de respuesta requerido.

## 4. Acceso a la base de datos

- Utilizar `SELECT` y `JOIN` para consultas.
- Utilizar procedimientos almacenados para altas, bajas, modificaciones y procesos.
- Enviar los valores como parámetros mediante el controlador de base de datos; no concatenar datos recibidos del usuario en SQL.
- Invocar los procedimientos desde los modelos utilizando la API disponible de ATUSAN.

### Parámetros de salida

Los procedimientos deben incluir:

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `OUT_ERR_FLAG` | `BIT` | `0`: operación exitosa; `1`: error. |
| `OUT_ERR_TEXT` | `VARCHAR(128)` | `OK` en éxito o mensaje del error. |

Inicializar explícitamente los parámetros al comenzar el procedimiento:

```sql
SET OUT_ERR_FLAG = 0;
SET OUT_ERR_TEXT = 'OK';
```

Los procedimientos pueden agregar parámetros de salida según la operación. Los errores deben establecer la bandera en `1` y el mensaje correspondiente.

### Ejecución de procedimientos en las clases Model

Estas reglas se pueden reutilizar en otros proyectos ATUSAN 3, ajustando únicamente el prefijo de los procedimientos y los parámetros propios de cada operación.

1. Ejecutar los procedimientos mediante `$this->conn->procedureOuts()` desde la clase Model. No sustituir esta llamada por un `CALL` construido manualmente.
2. Pasar tres argumentos: nombre del procedimiento, arreglo de valores de entrada y arreglo de variables de salida.
3. Respetar el orden de los parámetros definido en el procedimiento: primero los valores de entrada y después las variables de salida, según la firma compatible con esta llamada.
4. Enviar los valores de entrada como parámetros; no concatenarlos en SQL.
5. No es necesario incluir `@err_flag` y `@err_text` entre las variables de salida. Estas variables son manejadas internamente por `procedureOuts`. Son las variables utilizadas en la llamada para recibir `OUT_ERR_FLAG` y `OUT_ERR_TEXT`; no es necesario renombrar los parámetros declarados en SQL.
6. Leer la bandera con `$resultado['@err_flag'] ?? null` y comprobarla con `in_array($flag, [0, '0', "\0", false], true)`. Esta comprobación admite las representaciones de éxito recibidas para un valor `BIT`, incluida la cadena de un byte nulo.
7. Si la bandera no coincide con un valor de éxito, lanzar `RuntimeException` con `@err_text` y un mensaje alternativo. Una bandera ausente se considera error.
8. Leer y devolver los demás parámetros de salida únicamente después de comprobar el éxito.
9. El Model no genera respuestas HTTP. Propaga la excepción para que el Servicio maneje el error y genere la respuesta correspondiente.

#### Patrón de implementación

```php
$resultado = $this->conn->procedureOuts(
    'sp_[nombre_app]_nombre_del_procedimiento',
    [
        $parametro1,
        $parametro2,
    ],
    [
        '@dato1',
        '@dato2'
    ]
);

$flag = $resultado['@err_flag'] ?? null;

if (!in_array($flag, [0, '0', "\0", false], true)) {
    throw new \RuntimeException(
        $resultado['@err_text'] ?? 'No se pudo guardar.'
    );
}

// Consumir los datos de salida después de validar la bandera.
return [
    'dato1' => $resultado['@dato1'] ?? null,
    'dato2' => $resultado['@dato2'] ?? null,
];
```

El ejemplo se integra dentro del método correspondiente del Model. Si se utiliza `RuntimeException` sin la barra inicial en una clase con namespace, importar `use RuntimeException;`.

#### Prefijo de los procedimientos

En APIs, todos los procedimientos propios del proyecto utilizan `sp_[nombre_app]_`, por ejemplo, `sp_[nombre_app]_registrar_sesion`. En otro proyecto debe definirse su propio prefijo para distinguir sus procedimientos de los pertenecientes al portal de Sistemas u otras aplicaciones.

