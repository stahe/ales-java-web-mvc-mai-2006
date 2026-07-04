# Programación web MVC en Java

Este repositorio contiene recursos y ejercicios para descubrir los principios básicos del desarrollo web en Java, utilizando **servlets** y **páginas JSP**.

> [!CONSEJO]
> **Accede al curso completo:** [https://stahe.github.io/ales-java-web-mvc-mai-2006/](https://stahe.github.io/ales-java-web-mvc-mai-2006/)

---

## 📖 Introducción

El objetivo de este material didáctico es dominar los conceptos básicos de la programación web en Java a partir de una arquitectura **MVC de tres capas**. Este documento se basa en el artículo de enero de 2005 «Desarrollo web en Java con Eclipse y Tomcat», con las siguientes adiciones:

* El uso del **plugin WTP para Eclipse**.


* Una estructura orientada a la **arquitectura de 3 capas**.


* Un ejemplo concreto con el uso de una **base de datos**.



## 🏗️ Arquitectura de la aplicación

El proyecto sigue una estructura de tres capas separadas para garantizar la modularidad y la estabilidad del código:

| Capa | Descripción |
| --- | --- |
| **Capa web [web]** | Interfaz que permite al usuario manejar la aplicación y recibir información.

 |
| **Capa de negocio [metier]** | Contiene los algoritmos de negocio. Esta capa es independiente de la interfaz (web, consola, etc.) y es la más estable.

 |
| **Capa de datos [dao]** | Administra el acceso a datos persistentes (SGBD) o datos externos (sensores, red).

 |

## 🚀 Métodos de aprendizaje

Existen varias formas de abordar este contenido, desde la más rápida hasta la más efectiva:

1. 
**Enfoque para expertos:** Instala las herramientas y prueba el código descargado de inmediato (solo para desarrolladores que estén familiarizados con Eclipse/WTP).


2. **Enfoque rápido:** Copia y pega el código siguiendo el documento. Esto te permite avanzar rápidamente, pero algunos conceptos pueden seguir siendo un «misterio».


3. 
**Enfoque guiado:** Idéntico al método 2, pero consultando el documento de referencia `[ref1]` (Introducción a la programación web en Java) cada vez que se recomiende.


4. **Enfoque recomendado:** Escribe el código completo a mano mientras lees con atención. Este es el método más efectivo para comprender la lógica y corregir tus propios errores de sintaxis.

