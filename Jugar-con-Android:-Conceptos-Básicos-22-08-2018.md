# Jugar con Android: Conceptos básicos - Segunda Edición

## Ejercicio 1: Crear Proyecto

Crear un nuevo proyecto AndroidStudio.
1. Click en "File" -> New -> Project
2. Application Name: TallerNinja
3. Company Domain: com.taller.ninja
4. Next
5. Marcar "Phone and Tablet" y buscar 
      * API 26 Android 8.0.0 (para emulador)   o bien
      * API 18 Android 4.4   (para dispositivo)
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

## Ejercicio 3: Crear Intefaz Gráfica
1. Buscar el archivo app -> res -> layout -> content_main.xml
2. Air arriba de todo y cambiar la etiqueta android.support.constraint.ConstraintLayout por RelativeLayout.
3. Debería quedar:
4. Creatividad

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".Ejercicio3">


    <TextView
        android:id="@+id/textView3"
        android:layout_width="313dp"
        android:layout_height="38dp"
        android:layout_alignParentTop="true"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="35dp"
        android:text="Este es el ejercicio 3"
        android:textAlignment="center"
        android:textSize="24sp"
        android:textStyle="bold" />

    <Button
        android:id="@+id/botonRegistrarLog"
        android:layout_width="144dp"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="102dp"
        android:background="@android:color/holo_blue_bright"
        android:text="Registra en Log" />

    <Button
        android:id="@+id/botonNuevoActivity"
        android:layout_width="138dp"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="193dp"
        android:background="@android:color/holo_orange_dark"
        android:text="Nuevo Activity" />

    <Button
        android:id="@+id/botonMandarMail"
        android:layout_width="140dp"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="171dp"
        android:background="@android:color/holo_green_dark"
        android:text="Enviar e-Mail" />

    <SeekBar
        android:id="@+id/seekBar"
        android:layout_width="229dp"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="119dp" />

    <RatingBar
        android:id="@+id/ratingBar"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="32dp" />

</RelativeLayout>
```

***
## Ejercicio 4: Agregar mensajes de LOG
1. Abrimos la clase MainActivity.java
2. Agregamos Log.d("TAGTALLER", "Cualquier dato");
```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        FloatingActionButton fab = (FloatingActionButton) findViewById(R.id.fab);
        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Snackbar.make(view, "Sarlanga Marlanga", Snackbar.LENGTH_LONG)
                        .setAction("Action", null).show();

                Log.d("TAGTALLER", " CLICK EN SARLANGA MARLANGA");
            }
        });

        Log.d("TAGTALLER", " * * * *Estamos en onCreate()");
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.menu_main, menu);

        Log.d("TAGTALLER", "onCreateMenuOption ** ");
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        int id = item.getItemId();
        if (id == R.id.action_settings) {
            Log.d("TAGTALLER", "CLICK EN SETTINGS ");
            return true;
        }
        return super.onOptionsItemSelected(item);
    }
}
```

***
## Ejercicio 5: Ciclo de vida de App.
1. Abrir MainActivity.java
2. Agregar los siguientes  métodos.
3. Ejecutar
```java
    @Override
    protected void onStart() {
        super.onStart();
        Log.d("TAGTALLER", " * * * *Estamos en onStart()");
    }

    @Override
    protected void onResume() {
        super.onResume();
        Log.d("TAGTALLER", " * * * *Estamos en onResume()");
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        Log.d("TAGTALLER", " * * * *Estamos en onDestroy()");
    }

    @Override
    protected void onStop() {
        super.onStop();
        Log.d("TAGTALLER", " * * * *Estamos en onStop()");
    }

    @Override
    protected void onPause() {
        super.onPause();
        Log.d("TAGTALLER", " * * * *Estamos en onPause()");
    }
```

***
## Ejercicio 6: Disparar otro Activity
1. Crear nuevo Activity "NuevoActivity"
2. Abrir MainActivity.java
3. Buscar método onCreate y agregar Intent en método onClick
```java
package ninja.taller.com.tallerninja;

import android.content.Intent;
import android.os.Bundle;
import android.support.design.widget.FloatingActionButton;
import android.support.design.widget.Snackbar;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.Toolbar;
import android.util.Log;
import android.view.View;
import android.view.Menu;
import android.view.MenuItem;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        FloatingActionButton fab = (FloatingActionButton) findViewById(R.id.fab);
        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Snackbar.make(view, "Sarlanga Marlanga", Snackbar.LENGTH_LONG)
                        .setAction("Action", null).show();

                Log.d("TAGTALLER", " CLICK EN SARLANGA MARLANGA");

                //Con esto abrimos un nuevo Activity
                Intent intent = new Intent(getBaseContext(), NuevoActivity.class);
                startActivity(intent);

            }
        });

        Log.d("TAGTALLER", " * * * *Estamos en onCreate()");
    }

    @Override
    protected void onStart() {
        super.onStart();
        Log.d("TAGTALLER", " * * * *Estamos en onStart()");
    }

    @Override
    protected void onResume() {
        super.onResume();
        Log.d("TAGTALLER", " * * * *Estamos en onResume()");
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        Log.d("TAGTALLER", " * * * *Estamos en onDestroy()");
    }

    @Override
    protected void onStop() {
        super.onStop();
        Log.d("TAGTALLER", " * * * *Estamos en onStop()");
    }

    @Override
    protected void onPause() {
        super.onPause();
        Log.d("TAGTALLER", " * * * *Estamos en onPause()");
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.menu_main, menu);

        Log.d("TAGTALLER", "onCreateMenuOption ** ");
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        int id = item.getItemId();

        //noinspection SimplifiableIfStatement
        if (id == R.id.action_settings) {

            Log.d("TAGTALLER", "CLICK EN SETTINGS ");
            return true;
        }


        return super.onOptionsItemSelected(item);
    }
}
```

***
## Ejercicio 7: Agregar Imágenes
1. Descargar archivos de ejemplo: [https://drive.google.com/drive/folders/1uhvUNTxoXv7M57SK4nyhRCFAD2FvcQ6Q?usp=sharing](https://drive.google.com/drive/folders/1uhvUNTxoXv7M57SK4nyhRCFAD2FvcQ6Q?usp=sharing)
2. Agregar imagenes al proyecto AndroidStudio -> Carpeta app -> res -> drawable
3. Abrir el archivo content_nuevo.xml
4. Sustituir <android.support.constraint.ConstraintLayout por LinearLayout. 
5. Agregar android:orientation="vertical"
Quedaría: 

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:layout_behavior="@string/appbar_scrolling_view_behavior"
    tools:context=".NuevoActivity"
    tools:showIn="@layout/activity_nuevo"
    android:orientation="vertical">


    <ImageView
        android:id="@+id/imageView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:srcCompat="@drawable/dedos" />

    <ImageView
        android:id="@+id/imageView2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:srcCompat="@drawable/gatito" />
</LinearLayout>
```

***
## Ejercicio 8: Clonar NinjaCryptocurrencies
1. Abrir una consola. Alt + Barra espaciadora y teclear: konsole
2. mkdir srcTallerNinja
3. cd srcTallerNinja
4. git clone https://github.com/diegomernies/NinjaCryptocurrencies.git
5. Darse de alta en Firebase con cuenta de Google.
6. Copiar el nombre del paquete. 
7. Descargar la google-services.json
8. Pegarlo en la carpeta App.
9. Correr



```java
        boton = this.findViewById(R.id.button2);
        boton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                
            }
        });
```