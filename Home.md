# Manual de Usuario de Gestión de Entrenos Personales MightyMotion 1.0

## MightyMotion

**Versión 1.0**  
**Creado por Pere Garcias Ferrer**  
**Fecha: 23/10/2024**  

---

## Índice

1. [Introducción](#introducción)
2. [Requisitos del Sistema](#requisitos-del-sistema)
3. [Instalación](#instalación)
4. [Interfaces e Interacciones con el Usuario](#interfaces-e-interacciones-con-el-usuario)
5. [Funcionalidades](#funcionalidades)
6. [Casos de Uso](#casos-de-uso)
7. [Solución de Problemas](#solución-de-problemas)
8. [Preguntas Frecuentes (FAQ)](#preguntas-frecuentes-faq)
9. [Créditos y Agradecimientos](#créditos-y-agradecimientos)
10. [Licencia y Aviso Legal](#licencia-y-aviso-legal)

---

## Introducción

### Breve descripción de la aplicación
La aplicación ha sido desarrollada para gestionar los entrenamientos de los usuarios adscritos al programa, dirigidos por un entrenador que asigna los entrenamientos.

### Objetivos y propósito
Facilitar la gestión de entrenamientos para mejorar la condición física, permitiendo a los usuarios recibir sus rutinas a través de la aplicación.

### Público objetivo
Personas de cualquier edad interesadas en mejorar su estado físico.

---

## Requisitos del Sistema

### Hardware
- **Procesador:** Mínimo 1.4 GHz (recomendado 2.0 GHz o superior)
- **Memoria RAM:** 2 GB mínimo (4 GB o más recomendado)
- **Espacio en Disco:** 500 MB para instalación del JDK y dependencias

### Software
- **Java Development Kit (JDK):** Mínimo JDK 8, recomendado JDK 11 o superior (LTS)
- **Sistemas Operativos compatibles:** Windows 10/11, Linux (Ubuntu, Debian, etc.), macOS

---

## Instalación

### Pasos para instalar la aplicación
1. Desde la terminal, navega hasta el directorio donde se encuentra el archivo `.jar` y ejecuta:
   ```sh
   java -jar nombre-proyecto.jar
   ```
2. Para crear un ejecutable nativo en Windows (.exe) o macOS (.app), utiliza herramientas como:
   - **Launch4j:** Convierte tu `.jar` en `.exe`
   - **jpackage (JDK 14+):**
     ```sh
     jpackage --input target/ --name MiAplicacion --main-jar nombre-proyecto.jar --type exe
     ```

### Configuración inicial y solución de problemas comunes
- Verifica que Java esté instalado correctamente.
- Reinicia la aplicación en caso de errores.

---

## Interfaces e Interacciones con el Usuario

### Pantallas principales

#### 1. Pantalla de inicio
- Permite iniciar sesión o registrar un nuevo usuario.
- Acceso a la barra de menú con opciones "Archivo" y "Ayuda".
![image](https://github.com/user-attachments/assets/f5512be5-b237-406d-92c1-8824b632f292)


#### 2. Pantalla de alta de usuario
- Permite registrar nuevos usuarios (alumno o entrenador).
![image](https://github.com/user-attachments/assets/3a2c7e77-a396-4cea-b882-d766c5ae716f)


#### 3. Pantalla principal
![image](https://github.com/user-attachments/assets/f1d274cc-938b-4f43-840d-b0d3c6c43e34)


![image](https://github.com/user-attachments/assets/a2ed9bdb-0964-4c4f-898f-e2c80f6d2ede)
- **Botón "Alumnos"**: Carga los alumnos desde la base de datos.

![image](https://github.com/user-attachments/assets/e1992a8f-9f11-4990-8c4d-08a914758093)
- **Botón "Añadir Workout"**: Agrega un nuevo entrenamiento al usuario seleccionado.

![image](https://github.com/user-attachments/assets/c0c6f01f-948b-48dd-a8eb-8c3306a4b128)
- **Botón "Eliminar Workout"**: Elimina el entrenamiento seleccionado.



#### 4. Pantalla "Añadir Workout"
-**Botón "Añadir "**: Por implementar.
![image](https://github.com/user-attachments/assets/9283e03d-4b46-4df2-84f4-79d36013eecf)

- Muestra los entrenamientos asignados y permite agregar nuevos.
![image](https://github.com/user-attachments/assets/24d31f39-9056-4a0f-8137-b5ada2401f7c)


### Fuentes externas
- La aplicación usa el componente [miComponente](https://github.com/Perelluent) para la descarga de imágenes desde una base de datos externa.

---

## Funcionalidades

### Características principales
- Listado de alumnos asignados.
- Visualización de entrenamientos asignados.
- Listado de ejercicios de cada entrenamiento.

---

## Casos de Uso

### Escenarios prácticos
- **Consulta de entrenamientos asignados**.
- **Asignación de entrenamientos por el entrenador**.
- **Visualización de entrenamientos y fechas de realización por los alumnos**.

---

## Solución de Problemas

### Problemas comunes y soluciones
- Si la aplicación no carga los datos, reiniciarla.
- Si un entrenamiento no se agrega correctamente, repetir la acción.

### Soporte adicional
- Contacto en GitHub: `@perelluent`

---

## Preguntas Frecuentes (FAQ)

1. **¿Qué hacer si la aplicación no inicia?**
   - Verificar la instalación de Java y los requisitos del sistema.
   - Contactar con el autor.

2. **¿Es compatible con otros sistemas operativos?**
   - Sí, funciona en Windows, Linux y macOS.

3. **¿Cómo recuperar mi contraseña?**
   - Actualmente, esta función no está disponible.

4. **¿Dónde encontrar los registros de errores?**
   - No está implementado aún.

5. **¿Los datos se guardan automáticamente?**
   - Sí, al agregar usuarios o entrenamientos.

6. **¿Se puede personalizar la interfaz?**
   - Solo permite cambiar entre tema claro y oscuro.

---

## Créditos y Agradecimientos

Este proyecto ha sido desarrollado por **Pere Garcias**.  
Puedes encontrarme en **GitHub: @perelluent**.  
Colaboradores: `@spdvi` y `@J0hn23`.

---

## Licencia y Aviso Legal

El uso de esta aplicación está sujeto a los permisos concedidos por el creador.

