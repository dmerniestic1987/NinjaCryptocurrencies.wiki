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
**7. Empty Activity**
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
1. Buscar el archivo **app -> res -> layout -> activity_main.xml**
2. Ir arriba de todo y cambiar la etiqueta android.support.constraint.ConstraintLayout por **RelativeLayout**.
3. Debería quedar:

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">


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
        android:layout_centerInParent="true"
        android:background="@android:color/holo_orange_dark"
        android:text="Nuevo Activity" />

    <Button
        android:id="@+id/botonMandarMail"
        android:layout_width="140dp"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="121dp"
        android:background="@android:color/holo_green_dark"
        android:text="Enviar e-Mail" />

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
## Ejercicio 4: Agregamos los botones al código Java
1. Abrimos la clase MainActivity.java.
2. Agregamos Creamos las variables del tipo Button. 
3. en método onCreate Agregamos un Log

```java
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.widget.Button;

public class MainActivity extends AppCompatActivity {
    //Agregamos las referenicas de los botones a nuestra clase
    private Button botonRegistrarLog;
    private Button botonNuevoActivity;
    private Button botonMandarMail;
    private static final String TAG = "MainActivity"

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        this.botonRegistrarLog = (Button) this.findViewById(R.id.botonRegistrarLog);
        this.botonNuevoActivity = (Button) this.findViewById(R.id.botonNuevoActivity);
        this.botonMandarMail = (Button) this.findViewById(R.id.botonMandarMail);

        Log.d(TAG, "** Estamos en onCreate()");
    }
}
```
***
## Ejercicio 5: Click en Registrar Log -> Toast + Log.
1. Abrir MainActivity.java
2. en onCreate agregamos el Listener del tipo "OnClikListener" que detecta clicks.
3. Mostrar un mensaje en pantalla y registrar un mensaje en el consola.

```java
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {
    //Agregamos las referenicas de los botones a nuestra clase
    private Button botonRegistrarLog;
    private Button botonNuevoActivity;
    private Button botonMandarMail;
    private static final String TAG = "MainActivity";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        this.botonRegistrarLog = (Button) this.findViewById(R.id.botonRegistrarLog);
        this.botonRegistrarLog.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Toast toast1 =
                        Toast.makeText(getApplicationContext(),
                           "===> REGISTRAMOS LOG", Toast.LENGTH_SHORT);
                Log.d(TAG ,"==> REGISTRAMOS EN EL LOG click botón ==");
                toast1.show();
            }
        });

        this.botonMandarMail = (Button) this.findViewById(R.id.botonMandarMail);
        this.botonNuevoActivity = (Button) this.findViewById(R.id.botonNuevoActivity);


        Log.d(TAG, "** Estamos en onCreate()");
    }
}
```

***
## Ejercicio 6: Ciclo de vida de App.
1. Abrir MainActivity.java
2. Agregar los siguientes  métodos.
3. Ejecutar
```java
package com.example.dmernies.myapplication;

import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {
    //Agregamos las referenicas de los botones a nuestra clase
    private Button botonRegistrarLog;
    private Button botonNuevoActivity;
    private Button botonMandarMail;
    private static final String TAG = "MainActivity";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        this.botonRegistrarLog = (Button) this.findViewById(R.id.botonRegistrarLog);
        this.botonRegistrarLog.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Toast toast1 =
                        Toast.makeText(getApplicationContext(),
                           "===> REGISTRAMOS LOG", Toast.LENGTH_SHORT);
                Log.d(TAG ,"==> REGISTRAMOS EN EL LOG click botón ==");
                toast1.show();
            }
        });

        this.botonMandarMail = (Button) this.findViewById(R.id.botonMandarMail);
        this.botonNuevoActivity = (Button) this.findViewById(R.id.botonNuevoActivity);


        Log.d(TAG, "** Estamos en onCreate()");
    }

    @Override
    protected void onStart() {
        super.onStart();
        Log.d(TAG, " * * * *Estamos en onStart()");
    }

    @Override
    protected void onResume() {
        super.onResume();
        Log.d(TAG, " * * * *Estamos en onResume()");
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        Log.d(TAG, " * * * *Estamos en onDestroy()");
    }

    @Override
    protected void onStop() {
        super.onStop();
        Log.d(TAG, " * * * *Estamos en onStop()");
    }

    @Override
    protected void onPause() {
        super.onPause();
        Log.d(TAG, " * * * *Estamos en onPause()");
    }
}
```
## Ejercicio 7: Enviar un Mail
1. Abrir MainActivity.java
2. Buscar método onCreate y agregar Intent en método onClick

```java
import android.content.Intent;
import android.net.Uri;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {
    //Agregamos las referenicas de los botones a nuestra clase
    private Button botonRegistrarLog;
    private Button botonNuevoActivity;
    private Button botonMandarMail;
    private static final String TAG = "MainActivity";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        this.botonRegistrarLog = (Button) this.findViewById(R.id.botonRegistrarLog);
        this.botonRegistrarLog.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Toast toast1 =
                        Toast.makeText(getApplicationContext(),
                           "===> REGISTRAMOS LOG", Toast.LENGTH_SHORT);
                Log.d(TAG ,"==> REGISTRAMOS EN EL LOG click botón ==");
                toast1.show();
            }
        });

        this.botonMandarMail = (Button) this.findViewById(R.id.botonMandarMail);
        this.botonMandarMail.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Log.d(TAG ,"==> REGISTRAMOS EN EL LOG click botón ==");
                String mailTo = "mailto:diegoalejandro.mernies@bbva.com";
                Intent intent = new Intent(Intent.ACTION_SENDTO, Uri.parse(mailTo));
                startActivity(intent);
            }
        });

        this.botonNuevoActivity = (Button) this.findViewById(R.id.botonNuevoActivity);


        Log.d(TAG, "** Estamos en onCreate()");
    }

    @Override
    protected void onStart() {
        super.onStart();
        Log.d(TAG, " * * * *Estamos en onStart()");
    }

    @Override
    protected void onResume() {
        super.onResume();
        Log.d(TAG, " * * * *Estamos en onResume()");
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        Log.d(TAG, " * * * *Estamos en onDestroy()");
    }

    @Override
    protected void onStop() {
        super.onStop();
        Log.d(TAG, " * * * *Estamos en onStop()");
    }

    @Override
    protected void onPause() {
        super.onPause();
        Log.d(TAG, " * * * *Estamos en onPause()");
    }
}
```

***
## Ejercicio 8: Disparar otro Activity
1. Crear nuevo Activity "NuevoActivity"
2. Abrir MainActivity.java
3. Buscar método onCreate y agregar Intent en método onClick
```java
package ninja.taller.com.tallerninja;

package com.example.dmernies.myapplication;

import android.content.Intent;
import android.net.Uri;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {
    //Agregamos las referenicas de los botones a nuestra clase
    private Button botonRegistrarLog;
    private Button botonNuevoActivity;
    private Button botonMandarMail;
    private static final String TAG = "MainActivity";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        this.botonRegistrarLog = (Button) this.findViewById(R.id.botonRegistrarLog);
        this.botonRegistrarLog.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Toast toast1 =
                        Toast.makeText(getApplicationContext(),
                           "===> REGISTRAMOS LOG", Toast.LENGTH_SHORT);
                Log.d(TAG ,"==> REGISTRAMOS EN EL LOG click botón ==");
                toast1.show();
            }
        });

        this.botonMandarMail = (Button) this.findViewById(R.id.botonMandarMail);
        this.botonMandarMail.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Log.d(TAG ,"==> REGISTRAMOS EN EL LOG click botón ==");
                String mailTo = "mailto:diegoalejandro.mernies@bbva.com";
                Intent intent = new Intent(Intent.ACTION_SENDTO, Uri.parse(mailTo));
                startActivity(intent);
            }
        });

        this.botonNuevoActivity = (Button) this.findViewById(R.id.botonNuevoActivity);
        this.botonNuevoActivity.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent intent = new Intent(getBaseContext(), NuevoActivity.class);
                startActivity(intent);
            }
        });


        Log.d(TAG, "** Estamos en onCreate()");
    }

    @Override
    protected void onStart() {
        super.onStart();
        Log.d(TAG, " * * * *Estamos en onStart()");
    }

    @Override
    protected void onResume() {
        super.onResume();
        Log.d(TAG, " * * * *Estamos en onResume()");
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        Log.d(TAG, " * * * *Estamos en onDestroy()");
    }

    @Override
    protected void onStop() {
        super.onStop();
        Log.d(TAG, " * * * *Estamos en onStop()");
    }

    @Override
    protected void onPause() {
        super.onPause();
        Log.d(TAG, " * * * *Estamos en onPause()");
    }
}
```

***
## Ejercicio 8: Agregar Imágenes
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