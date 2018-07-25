# Jugar con Android: Conceptos básicos

## Ejercicio 1: Crear Proyecto

Crear un nuevo proyecto AndroidStudio.
1. Click en "File" -> New -> Project
2. Application Name: TallerNinja
3. Company Domain: com.taller.ninja
4. Next
5. Marcar "Phone and Tablet" y buscar Android 8.0.0
6. Next
7. Basic Activity
6. Dejar el nombre por default MainActivity


***

## Ejercicio 2: Ejecutar App.
Ejecutar con AVD
1. Run 
2. Click en "Create new Virtual Device"
3. Pantalla Select Hardware: Buscamos "Nexus 4" en la lista y hacemos click.
4. Next
5. Pantalla System Image: Elegimo Oreo -> Nivel de API 26 
6. Next
7. AVD Name: Taller Jugando Android
8. Finish

Ejecutar con USB
1. Habilitar Modo desarrollador en dispositivo -> 
      "Configuración -> Acerca del Teléfono -> Click 7 Veces en número de compilación"
2. Enchufar cable USB.
3. Click en "Confiar siempre en esta computadora"
4. Seleccionar dispositivo.
5. Run

***

## Ejercicio 3:
1. Buscar el archivo app -> res -> layout -> content_main.xml
2. Air arriba de todo y cambiar la etiqueta android.support.constraint.ConstraintLayout por RelativeLayout.
3. Debería quedar:
4. Creatividad

`<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:layout_behavior="@string/appbar_scrolling_view_behavior"
    tools:context=".MainActivity"
    tools:showIn="@layout/activity_main"
    android:orientation="horizontal">
</RelativeLayout>`


***
Ejercicio 4.