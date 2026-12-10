# WORKSHOP-01-----ADDITION-OF-TWO-NUMBERS
## AIM:
     Getting two values and Display the result (summation Value) in the text box using Android Studio
## PROCEDURE:
1. Open Android Studio and create a new project.
2. Select Empty Views Activity.
3. Open the activity_main.xml file.
4. Design the UI using two EditText fields, one Button and one TextView.
5. Open the MainActivity.java file.
6. Declare EditText, Button and TextView variables.
7. Connect the variables using findViewById().
8. Use setOnClickListener() to perform the addition.
9. Get the two input values, convert them into numbers and calculate the sum.
10. Display the summation result in the TextView and run the application.

## PROGRAM

Developed by: VEMBARASI.A.R (212224220120)

## Activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter first number"
        android:inputType="numberDecimal|numberSigned" />

    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter second number"
        android:inputType="numberDecimal|numberSigned" />

    <Button
        android:id="@+id/btnAdd"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="ADD" />

    <TextView
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Result"
        android:textSize="24sp"
        android:padding="10dp" />

</LinearLayout>
```
## MainActivity.java
```

package com.example.addition;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2;
    Button btnAdd;
    TextView result;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        btnAdd = findViewById(R.id.btnAdd);
        result = findViewById(R.id.result);

        btnAdd.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                double a = Double.parseDouble(
                        num1.getText().toString());

                double b = Double.parseDouble(
                        num2.getText().toString());

                double sum = a + b;

                result.setText("Sum = " + sum);
            }
        });
    }
}
```
## OUTPUT:

<img width="1920" height="1200" alt="Screenshot (152)" src="https://github.com/user-attachments/assets/9dabc0e8-578d-4273-903a-d79c57595fa9" />

<img width="1920" height="1200" alt="Screenshot (153)" src="https://github.com/user-attachments/assets/579f3af7-f43c-4fab-a257-8c532cd37fd7" />

## RESULT:
Thus, the Android application for adding two numbers was successfully created and executed, and the sum was displayed in the TextView.
