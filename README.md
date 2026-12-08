# Ex.No: 2

# Develop an Android Application Implementing AIDL Server and Client


#### Name: Khamalraaj S
#### Roll.No: 212224230122

## AIM

To develop an Android application using AIDL (Android Interface Definition Language), where the server provides random colours through a Bound Service and the client receives the colours to change a button's background colour.

## EQUIPMENTS REQUIRED

- Android Studio
- Java
- Android Emulator or Android Mobile
- Android SDK

## ALGORITHM

1. Create a Server application named `CSAIDL`.
2. Create an AIDL interface named `IColorAidlInterface`.
3. Define a method `getColor()` in the AIDL interface.
4. Create a Bound Service named `ColorService`.
5. Implement the `getColor()` method to return random colours.
6. Register the service in the Server Manifest file.
7. Create a Client application named `AIDLClient`.
8. Copy the same AIDL interface into the Client application.
9. Design the Client interface with a button.
10. Bind the Client application to the Server service.
11. When the button is clicked, call the `getColor()` method.
12. Display the received random colour as the button's background colour.

## PROGRAM

### 1. Server Application (CSAIDL)

**File 1: IColorAidlInterface.aidl**

Location: `app/src/main/aidl/com/example/csaidl/IColorAidlInterface.aidl`

```java
package com.example.csaidl;

interface IColorAidlInterface {
    int getColor();
}
```

**File 2: ColorService.java**

Location: `app/src/main/java/com/example/csaidl/ColorService.java`

```java
package com.example.csaidl;

import android.app.Service;
import android.content.Intent;
import android.graphics.Color;
import android.os.IBinder;
import java.util.Random;

public class ColorService extends Service {

    Random random = new Random();

    private final IColorAidlInterface.Stub binder =
            new IColorAidlInterface.Stub() {

        @Override
        public int getColor() {
            int[] colors = {
                Color.RED,
                Color.BLUE,
                Color.GREEN,
                Color.YELLOW,
                Color.MAGENTA,
                Color.CYAN
            };

            return colors[random.nextInt(colors.length)];
        }
    };

    @Override
    public IBinder onBind(Intent intent) {
        return binder;
    }
}
```

**File 3: MainActivity.java**

Location: `app/src/main/java/com/example/csaidl/MainActivity.java`

```java
package com.example.csaidl;

import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }
}
```

**File 4: AndroidManifest.xml**

Location: `app/src/main/AndroidManifest.xml`

Add the service declaration inside the `<application>` tag. The complete basic manifest is:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:label="CSAIDL"
        android:supportsRtl="true">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".ColorService"
            android:exported="true">
            <intent-filter>
                <action android:name="com.example.csaidl.IColorAidlInterface" />
            </intent-filter>
        </service>

    </application>
</manifest>
```

### 2. Client Application (AIDLClient)

**File 1: IColorAidlInterface.aidl**

Location: `app/src/main/aidl/com/example/csaidl/IColorAidlInterface.aidl`

Copy the same AIDL interface from the Server application.

```java
package com.example.csaidl;

interface IColorAidlInterface {
    int getColor();
}
```

**File 2: activity_main.xml**

Location: `app/src/main/res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="24dp">

    <Button
        android:id="@+id/colorButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Change Button Color"
        android:textSize="18sp"
        android:padding="16dp" />

</LinearLayout>
```

**File 3: MainActivity.java**

Location: `app/src/main/java/com/example/aidlclient/MainActivity.java`

```java
package com.example.aidlclient;

import android.content.ComponentName;
import android.content.Context;
import android.content.Intent;
import android.content.ServiceConnection;
import android.os.Bundle;
import android.os.IBinder;
import android.widget.Button;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

import com.example.csaidl.IColorAidlInterface;

public class MainActivity extends AppCompatActivity {

    Button colorButton;
    IColorAidlInterface colorService;
    boolean isBound = false;

    ServiceConnection connection = new ServiceConnection() {

        @Override
        public void onServiceConnected(ComponentName name, IBinder service) {
            colorService =
                    IColorAidlInterface.Stub.asInterface(service);
            isBound = true;
        }

        @Override
        public void onServiceDisconnected(ComponentName name) {
            colorService = null;
            isBound = false;
        }
    };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        colorButton = findViewById(R.id.colorButton);

        colorButton.setOnClickListener(v -> {
            if (isBound) {
                try {
                    int color = colorService.getColor();
                    colorButton.setBackgroundColor(color);
                } catch (Exception e) {
                    Toast.makeText(this, "Service error",
                            Toast.LENGTH_SHORT).show();
                }
            } else {
                Toast.makeText(this, "Service not connected",
                        Toast.LENGTH_SHORT).show();
            }
        });
    }

    @Override
    protected void onStart() {
        super.onStart();

        Intent intent = new Intent();
        intent.setComponent(new ComponentName(
                "com.example.csaidl",
                "com.example.csaidl.ColorService"
        ));

        bindService(intent, connection, Context.BIND_AUTO_CREATE);
    }

    @Override
    protected void onStop() {
        super.onStop();

        if (isBound) {
            unbindService(connection);
            isBound = false;
        }
    }
}
```

**File 4: AndroidManifest.xml**

Location: `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <queries>
        <package android:name="com.example.csaidl" />
    </queries>

    <application
        android:allowBackup="true"
        android:label="AIDLClient"
        android:supportsRtl="true">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>
</manifest>
```

### 3. OUTPUT

1. The Server application is launched first.
2. The Client application is launched and connects to the Server.
3. A button named **Change Button Color** is displayed.
4. When the button is clicked, the Server returns a random colour.
5. The Client button changes its background colour.
6. Repeated clicks display different random colours.

**Sample Output:**

- Initial screen: Button displays "Change Button Color".


<img width="1436" height="853" alt="image" src="https://github.com/user-attachments/assets/212b0ddb-7da3-4287-8de1-b5e19dc60dde" />
<img width="1430" height="904" alt="image" src="https://github.com/user-attachments/assets/acffeec4-ffba-42c0-b200-663b77727659" />




- After color change:

  
<img width="1447" height="872" alt="image" src="https://github.com/user-attachments/assets/da8c9fba-ff36-4ab8-8803-7a289d9221e7" />
<img width="1480" height="883" alt="image" src="https://github.com/user-attachments/assets/ce22fe33-650f-455b-86fc-d967da6b3405" />



### 4. RESULT

Thus, an Android application implementing AIDL Server and Client was developed and executed successfully. The Client communicated with the Server using the AIDL interface and changed the button's background colour by receiving random colours from the Bound Service.
