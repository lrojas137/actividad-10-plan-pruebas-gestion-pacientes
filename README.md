# Actividad 10: Plan de Pruebas para Gestión de Pacientes

Este repositorio contiene el desarrollo de la **Actividad 10 - Plan de pruebas unitarias, de integración, UI y carga**, aplicada a una aplicación web de gestión de pacientes clínicos desarrollada en **Laravel**.

La aplicación permite gestionar el acceso a registros de pacientes mediante autenticación, autorización por roles y visualización diferenciada de información clínica según el tipo de usuario.

## Objetivo de la actividad

Diseñar, implementar y documentar un plan de pruebas para validar el correcto funcionamiento de una aplicación web de gestión de pacientes clínicos, incluyendo pruebas unitarias, pruebas de integración, pruebas automatizadas de interfaz y pruebas de carga.

## Tecnologías utilizadas

- Laravel
- PHP
- Composer
- MySQL
- XAMPP
- Visual Studio Code
- PHPUnit
- Laravel Dusk
- Apache JMeter
- GitHub

## Funcionalidades evaluadas

Durante el desarrollo del plan de pruebas se evaluaron las siguientes funcionalidades principales:

- Registro y manejo de información de pacientes.
- Validación de campos obligatorios y datos inválidos.
- Persistencia de información en base de datos MySQL.
- Control de acceso por roles: `admin` y `doctor`.
- Acceso a rutas protegidas.
- Visualización diferenciada del perfil del paciente según el rol.
- Automatización de pruebas desde el navegador.
- Comportamiento de la aplicación ante múltiples solicitudes con JMeter.

## Estructura principal del proyecto

```text
gestion-pacientes
├── app
├── database
├── resources
├── routes
├── tests
│   ├── Unit
│   ├── Feature
│   └── Browser
├── docs
│   └── Actividad_10_Plan_Pruebas_Gestion_Pacientes.pdf
├── jmeter
│   └── Plan_Prueba_Carga_Pacientes.jmx
├── README.md
├── composer.json
├── package.json
└── .gitignore
```

## Pruebas implementadas

### Pruebas unitarias

Se crearon pruebas unitarias para validar el modelo `Patient` y las reglas de validación de datos.

Archivos principales:

```text
tests/Unit/PatientUnitTest.php
tests/Unit/PatientValidationTest.php
```

Resultados obtenidos:

```text
PatientUnitTest: 3 pruebas aprobadas, 11 aserciones
PatientValidationTest: 5 pruebas aprobadas
```

### Pruebas de persistencia

Se validó la comunicación entre el modelo `Patient`, Eloquent ORM y la base de datos MySQL.

Archivo principal:

```text
tests/Feature/PatientPersistenceTest.php
```

Resultado obtenido:

```text
PatientPersistenceTest: 1 prueba aprobada
```

### Pruebas de integración

Se validaron rutas protegidas, autenticación, autorización por roles y acceso a perfiles de pacientes.

Archivos principales:

```text
tests/Feature/RoleAccessIntegrationTest.php
tests/Feature/PatientProfileVisibilityTest.php
```

Resultados obtenidos:

```text
RoleAccessIntegrationTest: 6 pruebas aprobadas, 8 aserciones
PatientProfileVisibilityTest: 2 pruebas aprobadas, 11 aserciones
```

### Pruebas UI automatizadas

Se utilizó Laravel Dusk para automatizar acciones reales desde el navegador, como abrir el login, iniciar sesión y acceder a paneles protegidos.

Archivo principal:

```text
tests/Browser/PatientUiTest.php
```

Resultado obtenido:

```text
PatientUiTest: 4 pruebas aprobadas, 10 aserciones
```

### Pruebas de carga

Se utilizó Apache JMeter para simular solicitudes al login, autenticación del administrador y acceso al panel administrativo.

Archivo sugerido:

```text
jmeter/Plan_Prueba_Carga_Pacientes.jmx
```

Resultados principales:

```text
Total de muestras: 30
Tiempo promedio total: 1166 ms
Tiempo mínimo: 262 ms
Tiempo máximo: 2565 ms
Porcentaje de errores: 0.00%
Throughput total: 2.7 solicitudes por segundo
```

## Comandos principales

### Instalar dependencias de Laravel

```bash
composer install
```

### Instalar dependencias de frontend

```bash
npm install
```

### Compilar recursos frontend

```bash
npm run build
```

O para desarrollo:

```bash
npm run dev
```

### Crear archivo de entorno

```bash
copy .env.example .env
```

Luego se debe configurar la conexión a la base de datos en el archivo `.env`.

### Generar la clave de la aplicación

```bash
php artisan key:generate
```

### Ejecutar migraciones

```bash
php artisan migrate
```

### Iniciar el servidor local

```bash
php artisan serve
```

La aplicación se ejecuta en:

```text
http://127.0.0.1:8000
```

## Ejecución de pruebas

### Ejecutar todas las pruebas de PHPUnit

```bash
php artisan test
```

### Ejecutar una prueba específica

```bash
php artisan test --filter=PatientUnitTest
php artisan test --filter=PatientValidationTest
php artisan test --filter=PatientPersistenceTest
php artisan test --filter=RoleAccessIntegrationTest
php artisan test --filter=PatientProfileVisibilityTest
```

### Ejecutar pruebas UI con Laravel Dusk

Primero se debe tener la aplicación corriendo:

```bash
php artisan serve
```

Luego, en otra terminal:

```bash
php artisan dusk --filter=PatientUiTest
```

## Usuarios de prueba

Los usuarios utilizados durante las pruebas fueron:

```text
Administrador:
Correo: admin@test.com
Contraseña: Admin12345!
Rol: admin

Doctor:
Correo: doctor@test.com
Contraseña: Doctor12345!
Rol: doctor
```

## Evidencias incluidas

El informe final en PDF contiene las evidencias de:

- Ejecución de pruebas unitarias.
- Ejecución de pruebas de validación.
- Ejecución de pruebas de persistencia.
- Ejecución de pruebas de integración.
- Ejecución de pruebas UI automatizadas con Laravel Dusk.
- Ejecución de pruebas de carga con Apache JMeter.
- Reporte de defectos encontrados.
- Recomendaciones finales.


