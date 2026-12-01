# Ex.No:4 Develop a simple application to display the avaliable sensor in android mobile devices using Sensor Manager in android studio.


## AIM:

To develop a sensor application to use the sensor manager class to identify and get the list of available sensors on a device. in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as Sensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display avaliable sensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the avaliable sensor in android mobile devices”.
Developed by: Ahamed Abinesh A
Registeration Number : 212224040016
*/
```
MainActivity.java
```java
package com.example.sensorlist;

import android.content.Context;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.text.Editable;
import android.text.TextWatcher;
import android.view.LayoutInflater;
import android.view.View;
import android.widget.Toast;

import androidx.appcompat.app.AlertDialog;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.recyclerview.widget.LinearLayoutManager;

import com.example.sensorlist.databinding.ActivityMainBinding;
import com.example.sensorlist.databinding.DialogSensorDetailBinding;

import java.util.ArrayList;
import java.util.List;

public class MainActivity extends AppCompatActivity implements SensorEventListener {

    private ActivityMainBinding binding;
    private SensorManager sensorManager;
    private SensorAdapter sensorAdapter;
    private List<SensorItem> allSensorItems = new ArrayList<>();

    // Active live sensor inspection state
    private Sensor activeLiveSensor = null;
    private DialogSensorDetailBinding activeDialogBinding = null;
    private AlertDialog activeDetailDialog = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        WindowCompat.enableEdgeToEdge(getWindow());
        binding = ActivityMainBinding.inflate(getLayoutInflater());
        setContentView(binding.getRoot());

        ViewCompat.setOnApplyWindowInsetsListener(binding.main, (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        // Initialize SensorManager
        sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);

        setupRecyclerView();
        setupSearchAndFilters();
        loadSensors();

        binding.btnRefresh.setOnClickListener(v -> {
            loadSensors();
            Toast.makeText(this, "Sensors rescanned", Toast.LENGTH_SHORT).show();
        });
    }

    private void setupRecyclerView() {
        sensorAdapter = new SensorAdapter(this::showSensorDetailDialog);
        binding.recyclerViewSensors.setLayoutManager(new LinearLayoutManager(this));
        binding.recyclerViewSensors.setAdapter(sensorAdapter);
    }

    private void setupSearchAndFilters() {
        // Search text watcher
        binding.etSearch.addTextChangedListener(new TextWatcher() {
            @Override
            public void beforeTextChanged(CharSequence s, int start, int count, int after) {}

            @Override
            public void onTextChanged(CharSequence s, int start, int before, int count) {
                sensorAdapter.setSearchQuery(s.toString());
                updateEmptyState();
            }

            @Override
            public void afterTextChanged(Editable s) {}
        });

        // Chip group category selection
        binding.chipGroupCategory.setOnCheckedChangeListener((group, checkedId) -> {
            if (checkedId == R.id.chipAll) {
                sensorAdapter.setCategoryFilter(null);
            } else if (checkedId == R.id.chipMotion) {
                sensorAdapter.setCategoryFilter(SensorItem.Category.MOTION);
            } else if (checkedId == R.id.chipPosition) {
                sensorAdapter.setCategoryFilter(SensorItem.Category.POSITION);
            } else if (checkedId == R.id.chipEnvironment) {
                sensorAdapter.setCategoryFilter(SensorItem.Category.ENVIRONMENT);
            } else if (checkedId == R.id.chipOther) {
                sensorAdapter.setCategoryFilter(SensorItem.Category.OTHER);
            }
            updateEmptyState();
        });
    }

    private void loadSensors() {
        allSensorItems.clear();
        if (sensorManager != null) {
            List<Sensor> rawSensors = sensorManager.getSensorList(Sensor.TYPE_ALL);
            if (rawSensors != null) {
                for (Sensor s : rawSensors) {
                    if (s != null) {
                        allSensorItems.add(new SensorItem(s));
                    }
                }
            }
        }

        sensorAdapter.setSensorItems(allSensorItems);
        updateCategoryCounts();
        updateEmptyState();
    }

    private void updateCategoryCounts() {
        int total = allSensorItems.size();
        int motion = 0;
        int position = 0;
        int environment = 0;
        int other = 0;

        for (SensorItem item : allSensorItems) {
            switch (item.getCategory()) {
                case MOTION:
                    motion++;
                    break;
                case POSITION:
                    position++;
                    break;
                case ENVIRONMENT:
                    environment++;
                    break;
                case OTHER:
                    other++;
                    break;
            }
        }

        binding.chipAll.setText("All (" + total + ")");
        binding.chipMotion.setText("Motion (" + motion + ")");
        binding.chipPosition.setText("Position (" + position + ")");
        binding.chipEnvironment.setText("Environment (" + environment + ")");
        binding.chipOther.setText("Other (" + other + ")");
    }

    private void updateEmptyState() {
        int count = sensorAdapter.getFilteredCount();
        if (count == 0) {
            binding.recyclerViewSensors.setVisibility(View.GONE);
            binding.layoutEmptyState.setVisibility(View.VISIBLE);
        } else {
            binding.recyclerViewSensors.setVisibility(View.VISIBLE);
            binding.layoutEmptyState.setVisibility(View.GONE);
        }
    }

    private void showSensorDetailDialog(SensorItem item) {
        DialogSensorDetailBinding dialogBinding = DialogSensorDetailBinding.inflate(LayoutInflater.from(this));

        dialogBinding.tvDetailTitle.setText(item.getName());
        dialogBinding.tvDetailType.setText(item.getStringType() + " (Type: " + item.getType() + ")");
        dialogBinding.tvDetailVendor.setText(item.getVendor());
        dialogBinding.tvDetailVersion.setText(String.valueOf(item.getVersion()));
        dialogBinding.tvDetailPower.setText(item.getPowerFormatted());
        dialogBinding.tvDetailRange.setText(String.format("%.2f", item.getMaximumRange()));
        dialogBinding.tvDetailResolution.setText(String.format("%.4f", item.getResolution()));
        dialogBinding.tvDetailDelay.setText(item.getMinDelay() + " µs");

        dialogBinding.switchLiveReading.setOnCheckedChangeListener((buttonView, isChecked) -> {
            if (isChecked) {
                startLiveListening(item.getSensor(), dialogBinding);
            } else {
                stopLiveListening();
                dialogBinding.tvLiveStatus.setText("Live reading stopped.");
                dialogBinding.layoutLiveValues.setVisibility(View.GONE);
            }
        });

        AlertDialog dialog = new AlertDialog.Builder(this)
                .setView(dialogBinding.getRoot())
                .setPositiveButton("Close", (d, which) -> {
                    stopLiveListening();
                    d.dismiss();
                })
                .create();

        dialog.setOnDismissListener(d -> {
            stopLiveListening();
            activeDialogBinding = null;
            activeDetailDialog = null;
        });

        activeDetailDialog = dialog;
        activeDialogBinding = dialogBinding;
        dialog.show();
    }

    private void startLiveListening(Sensor sensor, DialogSensorDetailBinding dialogBinding) {
        stopLiveListening();
        activeLiveSensor = sensor;
        activeDialogBinding = dialogBinding;

        if (sensorManager != null && sensor != null) {
            boolean success = sensorManager.registerListener(this, sensor, SensorManager.SENSOR_DELAY_UI);
            if (success) {
                dialogBinding.tvLiveStatus.setText("Listening for live sensor events...");
                dialogBinding.layoutLiveValues.setVisibility(View.VISIBLE);
            } else {
                dialogBinding.tvLiveStatus.setText("Failed to register sensor listener on this device.");
                dialogBinding.layoutLiveValues.setVisibility(View.GONE);
            }
        }
    }

    private void stopLiveListening() {
        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
        activeLiveSensor = null;
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        if (activeDialogBinding != null && event != null) {
            float[] vals = event.values;
            String unit = SensorItem.getUnitForType(event.sensor.getType());

            if (vals.length >= 3) {
                activeDialogBinding.tvValue1.setText(String.format("X: %.3f %s", vals[0], unit));
                activeDialogBinding.tvValue2.setText(String.format("Y: %.3f %s", vals[1], unit));
                activeDialogBinding.tvValue3.setText(String.format("Z: %.3f %s", vals[2], unit));
                activeDialogBinding.tvValue3.setVisibility(View.VISIBLE);
                activeDialogBinding.tvValue2.setVisibility(View.VISIBLE);
            } else if (vals.length == 2) {
                activeDialogBinding.tvValue1.setText(String.format("V1: %.3f %s", vals[0], unit));
                activeDialogBinding.tvValue2.setText(String.format("V2: %.3f %s", vals[1], unit));
                activeDialogBinding.tvValue3.setVisibility(View.GONE);
                activeDialogBinding.tvValue2.setVisibility(View.VISIBLE);
            } else if (vals.length == 1) {
                activeDialogBinding.tvValue1.setText(String.format("Value: %.3f %s", vals[0], unit));
                activeDialogBinding.tvValue2.setVisibility(View.GONE);
                activeDialogBinding.tvValue3.setVisibility(View.GONE);
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // Not strictly required for basic reading, but good to implement
    }

    @Override
    protected void onResume() {
        super.onResume();
        // If dialog was active and live listening was enabled, we could re-register if needed
    }

    @Override
    protected void onPause() {
        super.onPause();
        stopLiveListening();
        if (activeDetailDialog != null && activeDetailDialog.isShowing()) {
            activeDetailDialog.dismiss();
        }
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        stopLiveListening();
    }
}

```

activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="?attr/android:colorBackground"
    tools:context=".MainActivity">

    <!-- Top Header Bar -->
    <LinearLayout
        android:id="@+id/layoutHeader"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="center_vertical"
        android:paddingStart="16dp"
        android:paddingEnd="16dp"
        android:paddingTop="16dp"
        android:paddingBottom="8dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <LinearLayout
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:orientation="vertical">

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Ex 4 • Device Sensors"
                android:textSize="12sp"
                android:textStyle="bold"
                android:textAllCaps="true"
                android:letterSpacing="0.05"
                android:textColor="?attr/colorSecondary" />

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Telemetry &amp; Discovery"
                android:textSize="22sp"
                android:textStyle="bold"
                android:textColor="?attr/colorOnSurface" />
        </LinearLayout>

        <com.google.android.material.button.MaterialButton
            android:id="@+id/btnRefresh"
            style="?attr/materialIconButtonFilledStyle"
            android:layout_width="48dp"
            android:layout_height="48dp"
            app:icon="@drawable/ic_refresh"
            app:iconTint="?attr/colorOnPrimary"
            android:contentDescription="Rescan Sensors" />

    </LinearLayout>

    <!-- Summary & Category Filter Chips -->
    <HorizontalScrollView
        android:id="@+id/scrollChips"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:scrollbars="none"
        android:paddingStart="12dp"
        android:paddingEnd="12dp"
        android:layout_marginTop="4dp"
        app:layout_constraintTop_toBottomOf="@+id/layoutHeader"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <com.google.android.material.chip.ChipGroup
            android:id="@+id/chipGroupCategory"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:singleSelection="true"
            app:selectionRequired="true">

            <com.google.android.material.chip.Chip
                android:id="@+id/chipAll"
                style="@style/Widget.Material3.Chip.Filter.Elevated"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:checked="true"
                android:text="All (0)" />

            <com.google.android.material.chip.Chip
                android:id="@+id/chipMotion"
                style="@style/Widget.Material3.Chip.Filter.Elevated"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Motion (0)" />

            <com.google.android.material.chip.Chip
                android:id="@+id/chipPosition"
                style="@style/Widget.Material3.Chip.Filter.Elevated"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Position (0)" />

            <com.google.android.material.chip.Chip
                android:id="@+id/chipEnvironment"
                style="@style/Widget.Material3.Chip.Filter.Elevated"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Environment (0)" />

            <com.google.android.material.chip.Chip
                android:id="@+id/chipOther"
                style="@style/Widget.Material3.Chip.Filter.Elevated"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Other (0)" />

        </com.google.android.material.chip.ChipGroup>
    </HorizontalScrollView>

    <!-- Search Bar -->
    <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/inputLayoutSearch"
        style="@style/Widget.Material3.TextInputLayout.OutlinedBox"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="16dp"
        android:layout_marginEnd="16dp"
        android:layout_marginTop="8dp"
        android:hint="Search sensors by name, vendor, type..."
        app:boxCornerRadiusTopStart="12dp"
        app:boxCornerRadiusTopEnd="12dp"
        app:boxCornerRadiusBottomStart="12dp"
        app:boxCornerRadiusBottomEnd="12dp"
        app:startIconDrawable="@drawable/ic_search"
        app:endIconMode="clear_text"
        app:layout_constraintTop_toBottomOf="@+id/scrollChips"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/etSearch"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:inputType="text"
            android:maxLines="1"
            android:textSize="14sp" />

    </com.google.android.material.textfield.TextInputLayout>

    <!-- RecyclerView for Sensors -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewSensors"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginTop="12dp"
        android:clipToPadding="false"
        android:paddingBottom="16dp"
        app:layout_constraintTop_toBottomOf="@+id/inputLayoutSearch"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        tools:listitem="@layout/item_sensor" />

    <!-- Empty State View -->
    <LinearLayout
        android:id="@+id/layoutEmptyState"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:gravity="center"
        android:visibility="gone"
        app:layout_constraintTop_toBottomOf="@+id/inputLayoutSearch"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <ImageView
            android:layout_width="64dp"
            android:layout_height="64dp"
            android:src="@drawable/ic_sensor_other"
            app:tint="?attr/colorOnSurfaceVariant"
            tools:ignore="ContentDescription" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="No Sensors Found"
            android:textSize="18sp"
            android:textStyle="bold"
            android:textColor="?attr/colorOnSurface"
            android:layout_marginTop="12dp" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Try adjusting your search or category filter"
            android:textSize="14sp"
            android:textColor="?attr/colorOnSurfaceVariant"
            android:layout_marginTop="4dp" />
    </LinearLayout>

</androidx.constraintlayout.widget.ConstraintLayout>

```
## OUTPUT

<img width="1525" height="861" alt="image" src="https://github.com/user-attachments/assets/5496f005-dcce-48ab-8130-5b8550c43e31" />



## RESULT
Thus a Simple Android Application to display the avaliable sensor in android mobile devices using Sensor Manager in Android Studio is developed and executed successfully.
