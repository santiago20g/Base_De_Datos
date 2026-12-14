# <p align="center"><strong>🧩 ***Unidad 2 – Proyecto Final*** 🧩</strong></p>

## <p align="center"><strong>🔀 ***Aprendizaje autónomo:***</strong></p>

### 📋 Instrucciones:
Documentar el desarrollo e implementación integral de la base de datos `db_competencias_deportivas_guaman` (Juegos Deportivos Intercarreras UNL 2026) y su integración web bajo la arquitectura solicitada en clase:

🔹 **User:** Usuario con privilegios restringidos en MySQL para la conexión de la aplicación web.

🔹 **View:** Vistas SQL para consultas consolidadas y reportes.

🔹 **Trigger:** Disparadores para reglas de negocio e integridad automática.

🔹 **API Web:** Endpoints REST en Django con consultas parametrizadas (prevención de SQL Injection).

🔹 **Front Web:** Interfaz gráfica en navegador para visualizar vistas y validar triggers en tiempo real.

---

### 🏆 Proyecto: Sistema de Gestión de Juegos Deportivos Intercarreras UNL
💡 **Descripción:**

Se requiere gestionar la información de los Juegos Deportivos Intercarreras de la Universidad Nacional de Loja (UNL), abarcando facultades, carreras, estudiantes deportistas, disciplinas deportivas, categorías (Damas/Varones), inscripción de equipos e individuales, encuentros deportivos, resultados, tabla de posiciones y registro de sanciones disciplinarias con cálculo automático de multas y suspensiones.

#### 🗺️ Modelo Relacional:
El esquema implementa 16 tablas normalizadas en tercera forma normal (3FN), garantizando integridad referencial mediante llaves primarias (PK) y llaves foráneas (FK):

🔹 `Facultad (id_facultad, nombre, siglas)`

🔹 `Carrera (id_carrera, nombre, id_facultad)`

🔹 `Estudiante (id_estudiante, cedula, nombre, apellidos, genero, correo_institucional, id_carrera)`

🔹 `Disciplina (id_disciplina, nombre, tipo_participacion)`

🔹 `Categoria (id_categoria, nombre)`

🔹 `Disciplina_Categoria (id_disciplina_categoria, id_disciplina, id_categoria, cupo_minimo, cupo_maximo)`

🔹 `Torneo (id_torneo, nombre, anio, fecha_inicio, fecha_fin, estado)`

🔹 `Equipo (id_equipo, nombre_equipo, id_carrera, id_disciplina_categoria, id_torneo)`

🔹 `Nomina_Equipo (id_nomina, id_equipo, id_estudiante, fecha_inscripcion, pago_confirmado)`

🔹 `Inscripcion_Individual (id_inscripcion, id_estudiante, id_disciplina_categoria, id_torneo, fecha_inscripcion, pago_confirmado)`

🔹 `Encuentro (id_encuentro, id_disciplina_categoria, id_torneo, fecha, hora, lugar, estado)`

🔹 `Participante_Encuentro (id_participante_encuentro, id_encuentro, id_equipo, id_inscripcion)`

🔹 `Resultado (id_resultado, id_encuentro, id_equipo, id_inscripcion, marcador, puntos_o_posicion, observacion)`

🔹 `Sancion (id_sancion, id_encuentro, id_estudiante, tipo_tarjeta, partidos_suspension, multa_dolares, descripcion)`

🔹 `Premiacion (id_premiacion, id_disciplina_categoria, id_torneo, puesto, id_equipo, id_inscripcion, premio)`

🔹 `Pago_Inscripcion (id_pago, id_equipo, id_inscripcion, monto, fecha_pago, comprobante)`

#### 🖥️ Evidencia (Diagrama Relacional):
<img width="2392" height="1224" alt="Sistema de Gestión de Deportivos Intercarreras" src="https://github.com/user-attachments/assets/6731ab46-f29e-4243-b6a8-ebbb32a53c4d" />

#### [[Link Diagrama Relacional](https://drive.google.com/drive/folders/1-iAjq-lVPHXLwoKlEcz6bIK88hD-dkFs?usp=sharing)]


---

### 🟢 1. User:
💡 **Descripción:**

Para evitar exponer las credenciales de administrador (`root`) en la aplicación web y evitar riesgos de seguridad, se creó el usuario exclusivo `user_competencias@localhost` con permisos estrictamente limitados a manipulación de datos (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) sobre la base de datos del proyecto, sin privilegios estructurales (`DROP`, `ALTER`, `GRANT`).

#### 📋 Código SQL:
```SQL
USE db_competencias_deportivas_guaman;

DROP USER IF EXISTS 'user_competencias'@'localhost';
CREATE USER 'user_competencias'@'localhost' IDENTIFIED BY 'Competencias2026*';

GRANT SELECT, INSERT, UPDATE, DELETE 
ON db_competencias_deportivas_guaman.* 
TO 'user_competencias'@'localhost';

FLUSH PRIVILEGES;
```

#### 🖥️ Evidencia (User):
<img width="1127" height="178" alt="image" src="https://github.com/user-attachments/assets/68cc7667-e06e-41f3-8af4-0350d0bcd76d" />

#### [[Link Diagrama Relacional](https://drive.google.com/drive/folders/1lGAAvuJW-NJAvgIowEYrDF598MxONRO3?usp=sharing)]


---

### 🔵 2. Views:
💡 **Descripción:**

Se implementaron 3 vistas que encapsulan consultas multitabla (`JOIN` y funciones de agregación) para alimentar directamente los reportes de la API web:

🔹 **`vw_deportistas_unl`**: Consolida los datos personales de los estudiantes junto con el nombre de su carrera y las siglas de su facultad.

🔹 **`vw_tabla_posiciones`**: Calcula los partidos jugados y la sumatoria de puntos acumulados por cada equipo inscrito.

🔹 **`vw_reporte_sanciones`**: Detalla las tarjetas recibidas por cada jugador, fecha del encuentro, carrera, partidos de suspensión y multa económica.

#### 📋 Código SQL:
```SQL
-- Vista 1: Directorio general de deportistas con carrera y facultad
CREATE OR REPLACE VIEW vw_deportistas_unl AS
SELECT 
    e.id_estudiante,
    e.cedula,
    CONCAT(e.nombre, ' ', e.apellidos) AS deportista,
    e.genero,
    e.correo_institucional,
    c.nombre AS carrera,
    f.siglas AS facultad
FROM estudiante e
JOIN carrera c ON e.id_carrera = c.id_carrera
JOIN facultad f ON c.id_facultad = f.id_facultad;

-- Vista 2: Tabla de posiciones de equipos
CREATE OR REPLACE VIEW vw_tabla_posiciones AS
SELECT 
    eq.id_equipo,
    eq.nombre_equipo,
    c.nombre AS carrera,
    COUNT(r.id_resultado) AS partidos_jugados,
    COALESCE(SUM(r.puntos_o_posicion), 0) AS puntos_totales
FROM equipo eq
JOIN carrera c ON eq.id_carrera = c.id_carrera
LEFT JOIN resultado r ON eq.id_equipo = r.id_equipo
GROUP BY eq.id_equipo, eq.nombre_equipo, c.nombre;

-- Vista 3: Reporte de sanciones y multas
CREATE OR REPLACE VIEW vw_reporte_sanciones AS
SELECT 
    s.id_sancion,
    enc.fecha AS fecha_partido,
    CONCAT(e.nombre, ' ', e.apellidos) AS jugador,
    c.nombre AS carrera,
    s.tipo_tarjeta,
    s.partidos_suspension,
    s.multa_dolares
FROM sancion s
JOIN estudiante e ON s.id_estudiante = e.id_estudiante
JOIN carrera c ON e.id_carrera = c.id_carrera
JOIN encuentro enc ON s.id_encuentro = enc.id_encuentro;
```

#### 🖥️ Evidencia (Views):
<img width="868" height="225" alt="image" src="https://github.com/user-attachments/assets/94b6e412-8d16-416b-bcb8-005e80ef0ad3" />

#### [[Link Diagrama Relacional](https://drive.google.com/drive/folders/1bJqq3sCvHSUsnPQF9mjqX04zSUsOGnyJ?usp=sharing)]


---

### 🟡 3. Triggers:
💡 **Descripción:**

Se hicieron 2 disparadores `BEFORE INSERT` para automatizar el reglamento disciplinario y proteger la integridad de las inscripciones:

🔹 **`trg_reglas_sancion`**: Al registrar una tarjeta en la tabla `sancion`, asigna automáticamente `$2.00` y `1` partido de suspensión si es tarjeta `ROJA`, o `$1.00` y `0` partidos si es `AMARILLA`.

🔹 **`trg_validar_genero_equipo`**: Verifica antes de insertar en `nomina_equipo` que el género del estudiante (`MASCULINO`/`FEMENINO`) coincida con la categoría del equipo (`VARONES`/`DAMAS`), abortando la transacción mediante `SIGNAL SQLSTATE '45000'` en caso contrario.

#### 📋 Código SQL:
```SQL
DELIMITER //

-- Trigger 1: Cálculo automático de multa y suspensión según tarjeta
CREATE TRIGGER trg_reglas_sancion
BEFORE INSERT ON sancion
FOR EACH ROW
BEGIN
    IF NEW.tipo_tarjeta = 'ROJA' THEN
        SET NEW.multa_dolares = 2.00;
        SET NEW.partidos_suspension = 1;
    ELSEIF NEW.tipo_tarjeta = 'AMARILLA' THEN
        SET NEW.multa_dolares = 1.00;
        SET NEW.partidos_suspension = 0;
    END IF;
END //

-- Trigger 2: Validación de género del estudiante frente a categoría del equipo
CREATE TRIGGER trg_validar_genero_equipo
BEFORE INSERT ON nomina_equipo
FOR EACH ROW
BEGIN
    DECLARE v_genero VARCHAR(15);
    DECLARE v_categoria VARCHAR(15);

    SELECT genero INTO v_genero
    FROM estudiante
    WHERE id_estudiante = NEW.id_estudiante;

    SELECT c.nombre INTO v_categoria
    FROM equipo eq
    JOIN disciplina_categoria dc ON eq.id_disciplina_categoria = dc.id_disciplina_categoria
    JOIN categoria c ON dc.id_categoria = c.id_categoria
    WHERE eq.id_equipo = NEW.id_equipo;

    IF (v_categoria = 'VARONES' AND v_genero <> 'MASCULINO')
       OR (v_categoria = 'DAMAS' AND v_genero <> 'FEMENINO') THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Error: El genero del estudiante no coincide con la categoria del equipo';
    END IF;
END //

DELIMITER ;
```

#### 🖥️ Evidencia (Triggers):
<img width="1074" height="1227" alt="image" src="https://github.com/user-attachments/assets/4192853f-cd0f-4b18-b20a-d19a612b1fca" />

#### [[Link Diagrama Relacional](https://drive.google.com/drive/folders/1zVrQytTRrlAFmjCAlF1AYoUQD4jqaF7z?usp=sharing)]


---

### 🟢 4. API Web:
💡 **Descripción:**

Se desarrolló el proyecto `web_competencias_deportivas` en Django 5.2 dentro de un entorno virtual aislado (`virtual_competencias`), conectándose a MySQL mediante el usuario restringido `user_competencias`. Todas las consultas SQL en la capa de vistas utilizan marcadores de posición parametrizados (`%s`) para neutralizar ataques de inyección SQL (*SQL Injection*).

#### 📋 Código Python (`web_competencias_deportivas/settings.py` - Configuración de Base de Datos):
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'db_competencias_deportivas_guaman',
        'USER': 'user_competencias',
        'PASSWORD': 'Competencias2026*',
        'HOST': '127.0.0.1',
        'PORT': '3306',
        'OPTIONS': {
            'charset': 'utf8mb4',
            'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
        },
    }
}
```

#### 📋 Código Python (`gestion/views.py` - Endpoints API):
```python
import json
from django.db import connection, DatabaseError
from django.http import JsonResponse
from django.shortcuts import render


def dictfetchall(cursor):
    columns = [col[0] for col in cursor.description]
    return [dict(zip(columns, row)) for row in cursor.fetchall()]


def api_datos(request):
    with connection.cursor() as cursor:
        cursor.execute("SELECT * FROM vw_deportistas_unl")
        deportistas = dictfetchall(cursor)

        cursor.execute("SELECT * FROM vw_tabla_posiciones ORDER BY puntos_totales DESC")
        posiciones = dictfetchall(cursor)

        cursor.execute("SELECT * FROM vw_reporte_sanciones ORDER BY id_sancion DESC")
        sanciones = dictfetchall(cursor)

    return JsonResponse({
        'deportistas': deportistas,
        'posiciones': posiciones,
        'sanciones': sanciones,
    })


def api_registrar_sancion(request):
    if request.method != 'POST':
        return JsonResponse({'ok': False, 'error': 'Metodo no permitido'}, status=405)
    try:
        data = json.loads(request.body)
        id_encuentro = int(data.get('id_encuentro'))
        id_estudiante = int(data.get('id_estudiante'))
        tipo_tarjeta = data.get('tipo_tarjeta')

        with connection.cursor() as cursor:
            cursor.execute(
                "INSERT INTO sancion (id_encuentro, id_estudiante, tipo_tarjeta, multa_dolares, partidos_suspension) "
                "VALUES (%s, %s, %s, 0, 0)",
                [id_encuentro, id_estudiante, tipo_tarjeta]
            )
        return JsonResponse({
            'ok': True,
            'mensaje': 'Sancion registrada. El trigger trg_reglas_sancion calculo la multa y suspension.'
        })
    except Exception as e:
        return JsonResponse({'ok': False, 'error': str(e)}, status=400)


def api_inscribir_nomina(request):
    if request.method != 'POST':
        return JsonResponse({'ok': False, 'error': 'Metodo no permitido'}, status=405)
    try:
        data = json.loads(request.body)
        id_equipo = int(data.get('id_equipo'))
        id_estudiante = int(data.get('id_estudiante'))

        with connection.cursor() as cursor:
            cursor.execute(
                "INSERT INTO nomina_equipo (id_equipo, id_estudiante, pago_confirmado) VALUES (%s, %s, TRUE)",
                [id_equipo, id_estudiante]
            )
        return JsonResponse({
            'ok': True,
            'mensaje': 'Estudiante inscrito correctamente en la nomina del equipo.'
        })
    except DatabaseError as e:
        return JsonResponse({'ok': False, 'error': str(e)}, status=400)
    except Exception as e:
        return JsonResponse({'ok': False, 'error': str(e)}, status=400)
```

#### 🖥️ Evidencia (API Web):
<img width="1078" height="1628" alt="image" src="https://github.com/user-attachments/assets/9c28c8ef-cc3f-4517-87e6-831f3e578d5c" />
<img width="1079" height="1678" alt="image" src="https://github.com/user-attachments/assets/e53b7a5e-9ea7-4e9b-b22c-b6eaf45374fa" />

#### [[Link Diagrama Relacional](https://drive.google.com/drive/folders/1gRvWkK0JUG3Kq8g4AilXB0TGXj5tB-lU?usp=sharing)]


---

### 🔵 5. Front Web:
💡 **Descripción:**

La interfaz web (`gestion/templates/gestion/index.html`) consume la API mediante peticiones asíncronas (`fetch` con token CSRF) para renderizar dinámicamente las tres vistas SQL y probar el comportamiento de los disparadores ante operaciones reales.

#### 🖥️ Evidencia (Front Web):
<img width="1079" height="1917" alt="image" src="https://github.com/user-attachments/assets/16f3e282-d678-47f4-b624-c251de50cf64" />

#### [[Link Diagrama Relacional](https://drive.google.com/drive/folders/1wOxqaHPJJ2lVNlXhTQO0z1FklgN-anGS?usp=sharing)]


---

## 📝 ***Reflexiones y Conclusiones***
### 📌 Conclusiones:
🔹 La implementación de **vistas (`VIEW`)** en MySQL permite encapsular consultas multitabla con uniones (`JOIN`) y funciones de agregación (`COUNT`, `SUM`, `COALESCE`), simplificando el código del backend en Django y centralizando la lógica de reportes en el motor de base de datos.

🔹 Los **disparadores (`TRIGGER`)** garantizan la integridad y las reglas de negocio directamente en el nivel de datos, automatizando cálculos disciplinarios (`trg_reglas_sancion`) y bloqueando inscripciones inconsistentes mediante `SIGNAL SQLSTATE '45000'` (`trg_validar_genero_equipo`) sin depender exclusivamente de validaciones en el cliente.

🔹 La creación de un **usuario restringido (`user_competencias@localhost`)** bajo el principio de mínimo privilegio, combinada con consultas parametrizadas (`%s`) y protección `CSRF` en Django, asegura la comunicación entre la API web y MySQL frente a accesos no autorizados o inyección SQL.

### 💡 Reflexión crítica:
🔹 Integrar una base de datos relacional normalizada con una API REST y una interfaz web demuestra cómo cada capa cumple un rol complementario: MySQL resguarda la consistencia estructural y transaccional, mientras Django actúa como puente seguro para exponer los datos en formato JSON.

🔹 Delegar reglas críticas de negocio al motor de base de datos mediante disparadores evita que futuras aplicaciones o clientes externos que consuman la misma base de datos puedan eludir las restricciones del reglamento deportivo.

🔹 Documentar de forma ordenada tanto el modelo relacional y los scripts SQL como la arquitectura web facilita el mantenimiento, la auditoría y la escalabilidad del sistema ante nuevos torneos o disciplinas deportivas.

---

### <p align="center"><strong>[***Volver atrás***](Portafolio.md)</strong></p>
