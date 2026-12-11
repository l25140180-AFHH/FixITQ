# FixITQ: Sistema de Reporte de Incidencias en Campus

## 1. Título y Datos del Proyecto
- **Asignatura:** Tópicos Avanzados de Programación (SCD-1027)
- **Institución:** TecNM Campus Querétaro, agosto - diciembre 2026
- **Estudiante:** Ana Fernanda Hernandez Herrera
- **Matrícula:** 25140180
- **Correo:** l25140180@queretaro.tecnm.mx


## 2. Visión General y Roles
App para reportar y dar seguimiento a incidencias del campus.
- `alumno`: estudiante o docente que reporta
- `admin`: personal de mantenimiento que atiende

## 3. Matriz de Requisitos Técnicos

| Requisito | Tecnología | Estado |
|---|---|---|
| Autenticación | Firebase Auth (@itq.edu.mx) | Pendiente |
| Persistencia | Firestore y Storage | Pendiente |
| Ubicación | GPS y Google Maps | Pendiente |
| Notificaciones | FCM | Pendiente |
| Arquitectura | MVVM con LiveData | En proceso |

## 4. Demostración Visual
Por agregar.

## 5. Compilación y Ejecución
1. Clonar el repositorio y abrirlo en Android Studio.
2. Usar Gradle JDK 17. Dispositivo con Android 8.0 o superior.
3. Colocar `google-services.json` en `app/`.
4. Sincronizar Gradle y ejecutar.

## 6. Ejecución de Pruebas
```bash
./gradlew test
./gradlew connectedDebugAndroidTest