
# Ex.No:7 Design an application that draws basic graphical primitives on the screen.


## AIM:

To create and design an android application that draws basic graphical primitives on the screen using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as “graphical″ and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Draw basic object details give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to create and design an android application that draws basic graphical primitives on the screen.
Developed by: Dhanyamala Gokul Kumar
Registeration Number : 212225040066
*/
```
### MainActivity.java
```
package com.example.graphicsprimitives;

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
### activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#FFFFFF"
    android:padding="16dp">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:padding="15dp"
        android:text="Graphics Primitives"
        android:textColor="#000000"
        android:textSize="24sp"
        android:textStyle="bold" />

    <com.example.graphicsprimitives.DrawingView
        android:id="@+id/drawingView"
        android:layout_width="match_parent"
        android:layout_height="586dp"
        android:layout_weight="1" />

</LinearLayout>
```
### AndroidManifest.xml
```
<?xml version="1.0" encoding="utf-8"?>

<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:label="GraphicsPrimitives"
        android:theme="@style/Theme.GraphicsPrimitives"
        android:supportsRtl="true">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>

        </activity>

    </application>

</manifest>
```
### DrawingView.java
```
package com.example.graphicsprimitives;

import android.content.Context;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.graphics.Path;
import android.util.AttributeSet;
import android.view.View;

public class DrawingView extends View {

    Paint paint;

    public DrawingView(Context context, AttributeSet attrs) {
        super(context, attrs);

        paint = new Paint();
        paint.setAntiAlias(true);
        paint.setStrokeWidth(6);
        paint.setStyle(Paint.Style.STROKE);
    }

    @Override
    protected void onDraw(Canvas canvas) {

        super.onDraw(canvas);

        // Draw Line
        paint.setColor(Color.RED);
        canvas.drawLine(50, 50, 300, 50, paint);

        // Draw Rectangle
        paint.setColor(Color.BLUE);
        canvas.drawRect(50, 100, 250, 220, paint);

        // Draw Circle
        paint.setColor(Color.GREEN);
        canvas.drawCircle(150, 320, 60, paint);

        // Draw Oval
        paint.setColor(Color.MAGENTA);
        canvas.drawOval(50, 420, 250, 520, paint);

        // Draw Triangle
        paint.setColor(Color.BLACK);

        Path path = new Path();
        path.moveTo(150, 550);
        path.lineTo(50, 700);
        path.lineTo(250, 700);
        path.close();

        canvas.drawPath(path, paint);
    }
}
```

## OUTPUT
<img width="1466" height="770" alt="image" src="https://github.com/user-attachments/assets/83bd18ae-b592-4af0-90d7-9cc95c838abe" />




## RESULT
Thus a Simple Android Application to create and design an android application that draws basic graphical primitives on the screen using Android Studio is developed and executed successfully.
