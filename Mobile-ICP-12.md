* [Introduction](#Introduction)
* [SQLite](#SQLite)
* [Firebase](#Firebase)
* [Issues]($Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
**Lesson Overview:**  
In this lesson, we are going to discuss SQLite and Firebase databases.  

**Use Case Description:**  
1. Employee/Employer with SQLite
2. Signup/Signing with Firebase

**Programming elements:**  
SQLite, Firebase and CRUD operations in both databases  

**Source Code:**  
https://umkc.box.com/s/v8urrj1lzmbo4vm4ldxhf3ilkkqdegel  

**SQLite:**  
1. Open the use case SQLite provided in the source code and understand how the control flows from source code to UI
2. Add the following functionality to the app:
    * deleting employee or employer details
	* Updating employee details
	
**Firebase:**  
1. Open the use case 'Firebase'provided in source code and understand how the control flows from source code to UI
2. Add ANY ONE OF THE following functionalities to the app:
    * Log out
	* Delete feature
	
**OPTIONAL Work:**  
As the app has google-services.json from another user having an unpaid account, try to create one for yourself and update it with your console copy. Remember that for firebase package name at console UI and in your android project need to be the same and hence require extra effort.

# SQLite
## Project Setup
[AndroidManifest.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/AndroidManifest.xml)  
[strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/res/values/strings.xml)  

For this project, we needed to include internet permission to access the internet.  
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

To display any strings in the UI, the strings.xml contains all of the referred translations:  

```xml
<string name="app_name">SQLite</string>
<string name="company_name">Company Name</string>
<string name="description">Description</string>
<string name="founded_date_e_g_23_04_2016">Founded Date (e.g 23/04/2016)</string>
<string name="save">Save</string>
<string name="search">Search</string>
<string name="update">Update</string>
<string name="delete">Delete</string>
<string name="employee_first_name">Employee First Name</string>
<string name="employee_last_name">Employee Last Name</string>
<string name="date_of_birth_e_g_23_04_2016">Date of Birth (e.g 23/04/2016)</string>
<string name="job_description">Job Description</string>
<string name="employed_date_e_g_23_04_2016">Employed Date (e.g 23/04/2016)</string>
<string name="employer_name">Employer Name</string>
```

## Main
[activity_main.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/res/layout/activity_main.xml)  
[MainActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/java/com/webmobile/sqlite/MainActivity.java)  

The main activity UI is very simple with only 2 buttons centered in the middle of the screen:  

```xml
<?xml version="1.0" encoding="utf-8"?>
<layout>
    <RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        android:id="@+id/activity_main"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:paddingLeft="@dimen/activity_horizontal_margin"
        android:paddingTop="@dimen/activity_vertical_margin"
        android:paddingRight="@dimen/activity_horizontal_margin"
        android:paddingBottom="@dimen/activity_vertical_margin"
        tools:context=".MainActivity">

        <LinearLayout
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_centerInParent="true"
            android:orientation="vertical">

            <Button
                android:id="@+id/firstActivityButton"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="Employer Activity" />

            <Button
                android:id="@+id/secondActivityButton"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="Employee Activity" />
        </LinearLayout>
    </RelativeLayout>
</layout>
```

The main activity java simply binds the buttons to methods that create their respective new activities:  

```java
binding = DataBindingUtil.setContentView(this, R.layout.activity_main);

binding.firstActivityButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        startActivity(new Intent(MainActivity.this, EmployerActivity.class));
    }
});

binding.secondActivityButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        startActivity(new Intent(MainActivity.this, EmployeeActivity.class));
    }
})
```

The following is a screenshot of the main activity:  

![Main Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Main.png)

## Database
[SampleDBSQLiteHelper.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/java/com/webmobile/sqlite/SampleDBSQLiteHelper.java)  
[SampleDBContract.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/java/com/webmobile/sqlite/SampleDBContract.java)  

The first step in using the database is we want to create a class to handle the SQL commands for easy creation and utilization:  

```java
public final class SampleDBContract {

    public static final String SELECT_EMPLOYEE_WITH_EMPLOYER = "SELECT * " +
            "FROM " + Employee.TABLE_NAME + " ee INNER JOIN " + Employer.TABLE_NAME + " er " +
            "ON ee." + Employee.COLUMN_EMPLOYER_ID + " = er." + Employer._ID + " WHERE " +
            "ee." + Employee.COLUMN_FIRSTNAME + " like ? AND ee." + Employee.COLUMN_LASTNAME + " like ?";

    private SampleDBContract() {
    }

    public static class Employer implements BaseColumns {
        public static final String TABLE_NAME = "employer";
        public static final String COLUMN_NAME = "name";
        public static final String COLUMN_DESCRIPTION = "description";
        public static final String COLUMN_FOUNDED_DATE = "date";

        public static final String CREATE_TABLE = "CREATE TABLE IF NOT EXISTS " +
                TABLE_NAME + " (" +
                _ID + " INTEGER PRIMARY KEY AUTOINCREMENT, " +
                COLUMN_NAME + " TEXT, " +
                COLUMN_DESCRIPTION + " TEXT, " +
                COLUMN_FOUNDED_DATE + " INTEGER" + ")";
    }

    public static class Employee implements BaseColumns {
        public static final String TABLE_NAME = "employee";
        public static final String COLUMN_FIRSTNAME = "firstname";
        public static final String COLUMN_LASTNAME = "lastname";
        public static final String COLUMN_DATE_OF_BIRTH = "date_of_birth";
        public static final String COLUMN_EMPLOYER_ID = "employer_id";
        public static final String COLUMN_JOB_DESCRIPTION = "job_description";
        public static final String COLUMN_EMPLOYED_DATE = "employed_date";

        public static final String CREATE_TABLE = "CREATE TABLE " +
                TABLE_NAME + " (" +
                _ID + " INTEGER PRIMARY KEY AUTOINCREMENT, " +
                COLUMN_FIRSTNAME + " TEXT, " +
                COLUMN_LASTNAME + " TEXT, " +
                COLUMN_DATE_OF_BIRTH + " INTEGER, " +
                COLUMN_EMPLOYER_ID + " INTEGER, " +
                COLUMN_JOB_DESCRIPTION + " TEXT, " +
                COLUMN_EMPLOYED_DATE + " INTEGER, " +
                "FOREIGN KEY(" + COLUMN_EMPLOYER_ID + ") REFERENCES " +
                Employer.TABLE_NAME + "(" + Employer._ID + ") " + ")";
    }
}
```

Next, we want to create a class to handle the database setup:  
```java
public class SampleDBSQLiteHelper extends SQLiteOpenHelper {

    private static final int DATABASE_VERSION = 1;
    public static final String DATABASE_NAME = "sample_database";

    public SampleDBSQLiteHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase sqLiteDatabase) {
        sqLiteDatabase.execSQL(SampleDBContract.Employer.CREATE_TABLE);
        sqLiteDatabase.execSQL(SampleDBContract.Employee.CREATE_TABLE);
    }

    @Override
    public void onUpgrade(SQLiteDatabase sqLiteDatabase, int i, int i1) {
        sqLiteDatabase.execSQL("DROP TABLE IF EXISTS " + SampleDBContract.Employer.TABLE_NAME);
        sqLiteDatabase.execSQL("DROP TABLE IF EXISTS " + SampleDBContract.Employee.TABLE_NAME);
        onCreate(sqLiteDatabase);
    }
}
```

## Recycler
[employee_list_item.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/res/layout/employee_list_item.xml)  
[employer_list_item.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/res/layout/employer_list_item.xml)  
[SampleRecyclerViewCursorAdapter.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/java/com/webmobile/sqlite/SampleRecyclerViewCursorAdapter.java)  
[SampleJoinRecyclerViewCursorAdapter.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/java/com/webmobile/sqlite/SampleJoinRecyclerViewCursorAdapter.java)  

These files allow us to smoothly scroll through the potentially large set of the entries in the database. The first step was to setup the employee card for displaying the data for each employee:  

```xml
<layout xmlns:app="http://schemas.android.com/apk/res-auto">

    <androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_margin="12dp"
        app:cardElevation="12dp">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:padding="8dp">

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Employee Details" />

            ...

            <TextView
                android:id="@+id/foundedLabel"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginLeft="8dp" />
        </LinearLayout>
    </androidx.cardview.widget.CardView>
</layout>
```

Next, we create the list to display the employer information:  

```xml
<layout>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="8dp">

        <TextView
            android:id="@+id/nameLabel"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />

        <TextView
            android:id="@+id/descLabel"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />

        <TextView
            android:id="@+id/foundedLabel"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />
    </LinearLayout>
</layout>
```

The SampleRecyclerViewCursorAdapter class retrieves the data from the database using a cursor to show the data from the employee table through the adapter:  

```java
public class SampleRecyclerViewCursorAdapter extends RecyclerView.Adapter<SampleRecyclerViewCursorAdapter.ViewHolder> {

    Context mContext;
    Cursor mCursor;

    public SampleRecyclerViewCursorAdapter(Context context, Cursor cursor) {

        mContext = context;
        mCursor = cursor;
    }

    public static class ViewHolder extends RecyclerView.ViewHolder {
        EmployerListItemBinding itemBinding;

        public ViewHolder(View itemView) {
            super(itemView);
            itemBinding = DataBindingUtil.bind(itemView);
        }

        public void bindCursor(Cursor cursor) {
            itemBinding.nameLabel.setText(cursor.getString(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employer.COLUMN_NAME)
            ));
            itemBinding.descLabel.setText(cursor.getString(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employer.COLUMN_DESCRIPTION)
            ));

            Calendar calendar = Calendar.getInstance();
            calendar.setTimeInMillis(cursor.getLong(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employer.COLUMN_FOUNDED_DATE)));
            itemBinding.foundedLabel.setText(new SimpleDateFormat("dd/MM/yyyy").format(calendar.getTime()));
        }
    }

    @Override
    public int getItemCount() {
        return mCursor.getCount();
    }

    @Override
    public void onBindViewHolder(ViewHolder holder, int position) {
        mCursor.moveToPosition(position);
        holder.bindCursor(mCursor);
    }

    @Override
    public ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext()).inflate(
                R.layout.employer_list_item, parent, false);
        ViewHolder viewHolder = new ViewHolder(view);
        return viewHolder;
    }
}
```

The SampleJoinRecyclerViewCursorAdapter class allows us to retrieve the data from both employee and employer tables and show them through the adapter using the cursor for the database:  

```java
public class SampleJoinRecyclerViewCursorAdapter extends RecyclerView.Adapter<SampleJoinRecyclerViewCursorAdapter.ViewHolder> {

    Context mContext;
    Cursor mCursor;

    public SampleJoinRecyclerViewCursorAdapter(Context context, Cursor cursor) {

        mContext = context;
        mCursor = cursor;
    }

    public static class ViewHolder extends RecyclerView.ViewHolder {
        EmployeeListItemBinding itemBinding;

        public ViewHolder(View itemView) {
            super(itemView);
            itemBinding = DataBindingUtil.bind(itemView);
        }

        public void bindCursor(Cursor cursor) {
            itemBinding.firstnameLabel.setText(cursor.getString(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employee.COLUMN_FIRSTNAME)
            ));
            itemBinding.lastnameLabel.setText(cursor.getString(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employee.COLUMN_LASTNAME)
            ));
            itemBinding.jobDescLabel.setText(cursor.getString(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employee.COLUMN_JOB_DESCRIPTION)
            ));

            Calendar calendar = Calendar.getInstance();
            calendar.setTimeInMillis(cursor.getLong(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employee.COLUMN_DATE_OF_BIRTH)));
            itemBinding.dobLabel.setText(new SimpleDateFormat("dd/MM/yyyy").format(calendar.getTime()));

            itemBinding.nameLabel.setText(cursor.getString(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employer.COLUMN_NAME)
            ));
            itemBinding.descLabel.setText(cursor.getString(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employer.COLUMN_DESCRIPTION)
            ));

            calendar.setTimeInMillis(cursor.getLong(
                    cursor.getColumnIndexOrThrow(SampleDBContract.Employer.COLUMN_FOUNDED_DATE)));
            itemBinding.foundedLabel.setText(new SimpleDateFormat("dd/MM/yyyy").format(calendar.getTime()));
        }
    }

    @Override
    public int getItemCount() {
        return mCursor.getCount();
    }

    @Override
    public void onBindViewHolder(ViewHolder holder, int position) {
        mCursor.moveToPosition(position);
        holder.bindCursor(mCursor);
    }

    @Override
    public ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext()).inflate(
                R.layout.employee_list_item, parent, false);
        ViewHolder viewHolder = new ViewHolder(view);
        return viewHolder;
    }
}
```

## Employer
[activity_employer.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/res/layout/activity_employer.xml)  
[EmployerActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/java/com/webmobile/sqlite/EmployerActivity.java)  

The first part of the employer activity is the creation of the UI which consists of edit boxes and a couple of buttons:  

```xml
<layout>
    <ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <RelativeLayout
            android:id="@+id/activity_first"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:paddingBottom="@dimen/activity_vertical_margin"
            android:paddingLeft="@dimen/activity_horizontal_margin"
            android:paddingRight="@dimen/activity_horizontal_margin"
            android:paddingTop="@dimen/activity_vertical_margin"
            tools:context="com.vijaya.sqlite.EmployerActivity">

            <com.google.android.material.textfield.TextInputLayout
                android:id="@+id/nameInputLayout"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Company Name">

                <com.google.android.material.textfield.TextInputEditText
                    android:id="@+id/nameEditText"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content" />
            </com.google.android.material.textfield.TextInputLayout>

            ...

            <Button
                android:id="@+id/saveButton"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignParentRight="true"
                android:layout_below="@id/foundedInputLayout"
                android:layout_marginBottom="30dp"
                android:text="@string/save" />

            <Button
                android:id="@+id/searchButton"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignParentLeft="true"
                android:layout_below="@id/foundedInputLayout"
                android:layout_marginBottom="30dp"
                android:text="@string/search" />

            <androidx.recyclerview.widget.RecyclerView
                android:id="@+id/recycleView"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:layout_below="@id/saveButton" />

        </RelativeLayout>
    </ScrollView>
</layout>
```

The next task was to bind the buttons to their respective functions:  

```java
binding = DataBindingUtil.setContentView(this, R.layout.activity_employer);

binding.recycleView.setLayoutManager(new LinearLayoutManager(this));

binding.saveButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        saveToDB();
    }
});

binding.searchButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        readFromDB();
    }
});
```

Then we create a function to save data to the employer table:  
```java
private void saveToDB() {
    SQLiteDatabase database = new SampleDBSQLiteHelper(this).getWritableDatabase();
    ContentValues values = new ContentValues();
    values.put(SampleDBContract.Employer.COLUMN_NAME, binding.nameEditText.getText().toString());
    values.put(SampleDBContract.Employer.COLUMN_DESCRIPTION, binding.descEditText.getText().toString());

    try {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
            binding.foundedEditText.getText().toString()));
        long date = calendar.getTimeInMillis();
        values.put(SampleDBContract.Employer.COLUMN_FOUNDED_DATE, date);
    } catch (Exception e) {
        Log.e(TAG, "Error", e);
        Toast.makeText(this, "Date is in the wrong format", Toast.LENGTH_LONG).show();
        return;
    }
    long newRowId = database.insert(SampleDBContract.Employer.TABLE_NAME, null, values);

    Toast.makeText(this, "The new Row Id is " + newRowId, Toast.LENGTH_LONG).show();
}
```

Finally, we read data from the employer table in the database:  

```java
private void readFromDB() {
    String name = binding.nameEditText.getText().toString();
    String desc = binding.descEditText.getText().toString();
    long date = 0;

    try {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
            binding.foundedEditText.getText().toString()));
        date = calendar.getTimeInMillis();
    } catch (Exception e) {}

    SQLiteDatabase database = new SampleDBSQLiteHelper(this).getReadableDatabase();

    String[] projection = {
        SampleDBContract.Employer._ID,
        SampleDBContract.Employer.COLUMN_NAME,
        SampleDBContract.Employer.COLUMN_DESCRIPTION,
        SampleDBContract.Employer.COLUMN_FOUNDED_DATE
    };

    String selection =
        SampleDBContract.Employer.COLUMN_NAME + " like ? and " +
            SampleDBContract.Employer.COLUMN_FOUNDED_DATE + " > ? and " +
            SampleDBContract.Employer.COLUMN_DESCRIPTION + " like ?";

    String[] selectionArgs = {"%" + name + "%", date + "", "%" + desc + "%"};

    Cursor cursor = database.query(
        SampleDBContract.Employer.TABLE_NAME,     // The table to query
        projection,                               // The columns to return
        selection,                                // The columns for the WHERE clause
        selectionArgs,                            // The values for the WHERE clause
        null,                             // don't group the rows
        null,                              // don't filter by row groups
        null                              // don't sort
    );

    binding.recycleView.setAdapter(new SampleRecyclerViewCursorAdapter(this, cursor));
}
```

The following show the Employer Activity screenshots of the initial page and completed form:  
![Initial Employer Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employer%20Initial.png)
![Completed Employer Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employer%20Completed.png)

## Employee
[Employee.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/res/layout/activity_employee.xml)  
[Employee.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/SQLite/app/src/main/java/com/webmobile/sqlite/EmployeeActivity.java)  

The first part was to create the page which included several edit boxes, a spinner and 4 buttons:  

```xml
<layout>
    <ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <RelativeLayout
            android:id="@+id/activity_first"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:paddingLeft="@dimen/activity_horizontal_margin"
            android:paddingTop="@dimen/activity_vertical_margin"
            android:paddingRight="@dimen/activity_horizontal_margin"
            android:paddingBottom="@dimen/activity_vertical_margin"
            tools:context=".EmployeeActivity">

            <com.google.android.material.textfield.TextInputLayout
                android:id="@+id/firstnameInputLayout"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="@string/employee_first_name">

                <com.google.android.material.textfield.TextInputEditText
                    android:id="@+id/firstnameEditText"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content" />
            </com.google.android.material.textfield.TextInputLayout>

           ...

            <TextView
                android:id="@+id/employerTextView"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_below="@id/employedInputLayout"
                android:paddingLeft="8dp"
                android:paddingTop="8dp"
                android:text="@string/employer_name"
                android:textSize="16sp" />

            <Spinner
                android:id="@+id/employerSpinner"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_below="@id/employerTextView" />

            <Button
                android:id="@+id/deleteButton"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_below="@id/employerSpinner"
                android:layout_alignParentLeft="true"
                android:layout_marginBottom="30dp"
                android:onClick="deleteFromDB"
                android:text="@string/delete"/>

            <Button
                android:id="@+id/updateButton"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_below="@+id/employerSpinner"
                android:layout_alignParentRight="true"
                android:layout_marginBottom="30dp"
                android:onClick="updateToDB"
                android:text="@string/update"/>

            <Button
                android:id="@+id/saveButton"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_below="@id/updateButton"
                android:layout_alignParentRight="true"
                android:layout_marginBottom="30dp"
                android:onClick="saveToDB"
                android:text="@string/save" />

            <Button
                android:id="@+id/searchButton"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_below="@id/deleteButton"
                android:layout_alignParentLeft="true"
                android:layout_marginBottom="30dp"
                android:onClick="readFromDB"
                android:text="@string/search" />

            <androidx.recyclerview.widget.RecyclerView
                android:id="@+id/recycleView"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:layout_below="@id/searchButton" />
        </RelativeLayout>
    </ScrollView>
</layout>
```

The next part was to first populate the spinner with the employers:  

```java
binding = DataBindingUtil.setContentView(this, R.layout.activity_employee);

binding.recycleView.setLayoutManager(new LinearLayoutManager(this));

String[] queryCols = new String[]{"_id", SampleDBContract.Employer.COLUMN_NAME};
String[] adapterCols = new String[]{SampleDBContract.Employer.COLUMN_NAME};
int[] adapterRowViews = new int[]{android.R.id.text1};

SQLiteDatabase database = new SampleDBSQLiteHelper(this).getReadableDatabase();
Cursor cursor = database.query(
    SampleDBContract.Employer.TABLE_NAME,     // The table to query
    queryCols,                                // The columns to return
    null,                                     // The columns for the WHERE clause
    null,                                     // The values for the WHERE clause
    null,                                     // don't group the rows
    null,                                     // don't filter by row groups
    null                                      // don't sort
);

SimpleCursorAdapter cursorAdapter = new SimpleCursorAdapter(
    this, android.R.layout.simple_spinner_item, cursor, adapterCols, adapterRowViews, 0);
cursorAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
binding.employerSpinner.setAdapter(cursorAdapter);
```

Next was to add the ability to save employee information to the employee table:  
```java
public void saveToDB(View view) {
    SQLiteDatabase database = new SampleDBSQLiteHelper(this).getWritableDatabase();
    ContentValues values = new ContentValues();
    values.put(SampleDBContract.Employee.COLUMN_FIRSTNAME, binding.firstnameEditText.getText().toString());
    values.put(SampleDBContract.Employee.COLUMN_LASTNAME, binding.lastnameEditText.getText().toString());
    values.put(SampleDBContract.Employee.COLUMN_JOB_DESCRIPTION, binding.jobDescEditText.getText().toString());
    values.put(SampleDBContract.Employee.COLUMN_EMPLOYER_ID,
        ((Cursor) binding.employerSpinner.getSelectedItem()).getInt(0));

    Log.d("getINT", ((Cursor) binding.employerSpinner.getSelectedItem()).getInt(0) + "");
    Log.d("getColumnName", ((Cursor) binding.employerSpinner.getSelectedItem()).getColumnName(0));

    try {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
            binding.dobEditText.getText().toString()));
        long date = calendar.getTimeInMillis();
        values.put(SampleDBContract.Employee.COLUMN_DATE_OF_BIRTH, date);

        calendar.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
            binding.employedEditText.getText().toString()));
        date = calendar.getTimeInMillis();
        values.put(SampleDBContract.Employee.COLUMN_EMPLOYED_DATE, date);
    } catch (Exception e) {
        Log.e(TAG, "Error", e);
        Toast.makeText(this, "Date is in the wrong format", Toast.LENGTH_LONG).show();
        return;
    }
    long newRowId = database.insert(SampleDBContract.Employee.TABLE_NAME, null, values);

    Toast.makeText(this, "The new Row Id is " + newRowId, Toast.LENGTH_LONG).show();
}
```

Then we want to be able to read the data from the employee table into the UI:  
```java
public void readFromDB(View view) {
    String firstname = binding.firstnameEditText.getText().toString();
    String lastname = binding.lastnameEditText.getText().toString();

    SQLiteDatabase database = new SampleDBSQLiteHelper(this).getReadableDatabase();

    String[] selectionArgs = {"%" + firstname + "%", "%" + lastname + "%"};

    Cursor cursor = database.rawQuery(SampleDBContract.SELECT_EMPLOYEE_WITH_EMPLOYER, selectionArgs);
    binding.recycleView.setAdapter(new SampleJoinRecyclerViewCursorAdapter(this, cursor));
}
```

Next, we need to be able to update employee data:  
```java
public void updateToDB(View view) {
    SQLiteDatabase database = new SampleDBSQLiteHelper(this).getWritableDatabase();
    ContentValues values = new ContentValues();
    values.put(SampleDBContract.Employee.COLUMN_JOB_DESCRIPTION, binding.jobDescEditText.getText().toString());
    values.put(SampleDBContract.Employee.COLUMN_EMPLOYER_ID,
        ((Cursor) binding.employerSpinner.getSelectedItem()).getInt(0));
    try {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
            binding.dobEditText.getText().toString()));
        long date = calendar.getTimeInMillis();
        values.put(SampleDBContract.Employee.COLUMN_DATE_OF_BIRTH, date);

        calendar.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
            binding.employedEditText.getText().toString()));
        date = calendar.getTimeInMillis();
        values.put(SampleDBContract.Employee.COLUMN_EMPLOYED_DATE, date);
    } catch (Exception e) {
        Log.e(TAG, "Error", e);
        Toast.makeText(this, "Date is in the wrong format", Toast.LENGTH_LONG).show();
        return;
    }

    String employeeQuery = SampleDBContract.Employee.COLUMN_FIRSTNAME + "=? AND " +
        SampleDBContract.Employee.COLUMN_LASTNAME + "=?";
    String[] employeeArgs = {
        binding.firstnameEditText.getText().toString(),
        binding.lastnameEditText.getText().toString()
    };
    database.update(SampleDBContract.Employee.TABLE_NAME, values, employeeQuery, employeeArgs);
}
```

Finally, we need to be able to remove employee info:  
```java
public void deleteFromDB(View view) {
    SQLiteDatabase database = new SampleDBSQLiteHelper(this).getWritableDatabase();
    String employeeQuery = SampleDBContract.Employee.COLUMN_FIRSTNAME + "=? AND " +
                               SampleDBContract.Employee.COLUMN_LASTNAME + "=?";
    String[] employeeArgs = {
        binding.firstnameEditText.getText().toString(),
        binding.lastnameEditText.getText().toString()
    };
    database.delete(SampleDBContract.Employee.TABLE_NAME, employeeQuery, employeeArgs);
}
```

The following are screenshots of the initial page, the completed form, the resulting search and the result of updating the employee data:  

![Initial Employee Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employee%20Initial.png)
![Completed Employee Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employee%20Completed.png)
![Employee Search Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employee%20Search.png)
![Updated Employee Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employer%20Update.png)

# Firebase

## Project Setup
[AndroidManifest.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/AndroidManifest.xml)  
[strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/values/strings.xml)  
[google-services.json](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/google-services.json)  
[User.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/User.java)  

I added Firebase through the Android Studio Tools, so much of the code for setting it up was automatically created, but I still needed to add the google-services.json. All string localisations were handled in the strings.xml. The first part of the project setup I needed to add was to set the permissions in the AndroidManifest:  

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="android.permission.READ_PROFILE" />
<uses-permission android:name="android.permission.READ_CONTACTS" />
```

Last, I needed to setup the User class to handle the new user information:  
```java
public class User {
    public String name;
    public String phone;
    // Default constructor required for calls to
    // DataSnapshot.getValue(User.class)
    public User() {
    }

    public User(String name, String phone) {
        this.name = name;
        this.phone = phone;
    }
}
```

## Welcome
[activity_welcome.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/layout/activity_welcome.xml)  
[WelcomeActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/WelcomeActivity.java)  

This page is simply 2 buttons centered on the screen navigating to the Sign Up and Sign In activities:  
```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/balloon_bg"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingBottom="@dimen/activity_vertical_margin"
    tools:context=".WelcomeActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_centerInParent="true"
        android:background="@drawable/linearlayout_bg"
        android:orientation="vertical"
        android:padding="10dp">

        <Button
            android:id="@+id/btnSignUp"
            style="@style/DefaultButtonText"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_margin="4dp"
            android:background="@drawable/button_default_bg"
            android:onClick="redirectToSignUpPage"
            android:padding="10dp"
            android:text="Sign Up" />

        <Button
            android:id="@+id/btnSingIn"
            style="@style/DefaultButtonText"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_margin="4dp"
            android:background="@drawable/button_default_bg"
            android:onClick="redirectToSignInPage"
            android:padding="10dp"
            android:text="Sign In" />
    </LinearLayout>
</RelativeLayout>
```

The only components added in the java allows the navigation to the respective pages:  
```java
public void redirectToSignUpPage(View v) {
    Intent redirect = new Intent(WelcomeActivity.this, SignUpActivity.class);
    startActivity(redirect);
}

public void redirectToSignInPage(View v) {
    Intent redirect = new Intent(WelcomeActivity.this, LoginActivity.class);
    startActivity(redirect);
}
```

The following is a screenshot of the Welcome page:  

![Welcome Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Main.png)

## Login
[activity_login.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/layout/activity_login.xml)  
[LoginActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/LoginActivity.java)  

The login activity consists of email and password edit boxes and buttons to sign in, reset password or sign up:  

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/background"
    android:gravity="center_horizontal"
    android:orientation="vertical"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingBottom="@dimen/activity_vertical_margin"
    tools:context=".LoginActivity">

    <!-- Login progress -->
    <ProgressBar
        android:id="@+id/login_progress"
        style="?android:attr/progressBarStyleLarge"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="8dp"
        android:visibility="gone" />

    <ScrollView
        android:id="@+id/login_form"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <LinearLayout
            android:id="@+id/email_login_form"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical">

            <com.google.android.material.textfield.TextInputLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content">

                <AutoCompleteTextView
                    android:id="@+id/email"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="@string/prompt_email"
                    android:inputType="textEmailAddress"
                    android:maxLines="1"
                    android:singleLine="true" />

            </com.google.android.material.textfield.TextInputLayout>

            <com.google.android.material.textfield.TextInputLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content">

                <EditText
                    android:id="@+id/password"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:hint="@string/prompt_password"
                    android:imeActionId="@+id/login"
                    android:imeActionLabel="@string/action_sign_in_short"
                    android:imeOptions="actionUnspecified"
                    android:inputType="textPassword"
                    android:maxLines="1"
                    android:singleLine="true"
                    tools:ignore="InvalidImeActionId" />

            </com.google.android.material.textfield.TextInputLayout>

            <Button
                android:id="@+id/email_sign_in_button"
                style="?android:textAppearanceSmall"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="16dp"
                android:onClick="attemptLogin"
                android:text="@string/action_sign_in"
                android:textStyle="bold" />

            <Button
                android:id="@+id/btn_reset_password"
                android:layout_width="fill_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="20dip"
                android:background="@null"
                android:onClick="redirectToForgotPasswordPage"
                android:text="@string/forgot_password"
                android:textAllCaps="false"
                android:textColor="@android:color/holo_blue_dark" />

            <!-- Link to Login Screen -->

            <Button
                android:id="@+id/btn_signup"
                android:layout_width="fill_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="20dip"
                android:background="@null"
                android:onClick="redirectToSignUpPage"
                android:text="@string/signup"
                android:textAllCaps="false"
                android:textColor="@android:color/holo_blue_dark"
                android:textSize="15sp" />
        </LinearLayout>
    </ScrollView>
</LinearLayout>
```

First the methods linking to the appropriate locations for Sign up and reset password are defined:  

```java
public void redirectToSignUpPage(View v) {
    Intent redirect = new Intent(LoginActivity.this, SignUpActivity.class);
    startActivity(redirect);
}

public void redirectToForgotPasswordPage(View v) {
    Intent redirect = new Intent(LoginActivity.this, ForgotPasswordActivity.class);
    startActivity(redirect);
}
```

Then a method is bound to the Sign in button and attempts to verify the username/password combo:   

```java
public void attemptLogin(View v) {

    // Reset errors.
    mEmailView.setError(null);
    mPasswordView.setError(null);

    // Store values at the time of the login attempt.
    String email = mEmailView.getText().toString();
    String password = mPasswordView.getText().toString();

    // Check for a valid password, if the user entered one.
    if (!TextUtils.isEmpty(password) && !isPasswordValid(password)) {
        mPasswordView.setError(getString(R.string.error_invalid_password));
    }

    // Check for a valid email address.
    if (TextUtils.isEmpty(email)) {
        mEmailView.setError(getString(R.string.error_field_required));
    } else if (!isEmailValid(email)) {
        mEmailView.setError(getString(R.string.error_invalid_email));
    }

    //authenticate user
    auth.signInWithEmailAndPassword(email, password)
        .addOnCompleteListener(LoginActivity.this, new OnCompleteListener<AuthResult>() {
            @Override
            public void onComplete(@NonNull Task<AuthResult> task) {

            if (!task.isSuccessful()) {
                // there was an error
                Toast.makeText(LoginActivity.this, getString(R.string.auth_fail_msg), Toast.LENGTH_LONG).show();
            } else {
                Intent intent = new Intent(LoginActivity.this, HomeActivity.class);
                startActivity(intent);
                finish();
            }
        }
    });
}

private boolean isEmailValid(String email) {
    return email.contains("@");
}

private boolean isPasswordValid(String password) {
    return password.length() > 4;
}
```

The following shows the Sign-in page both empty and filled out:  

![Initial SignIn](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Signin%20Initial.png)
![Completed SignIn](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Signin%20Completed.png)

## Sign Up
[activity_sign_up.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/layout/activity_sign_up.xml)  
[SignUpActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/SignUpActivity.java)  

The UI for this activity consists of edit boxes for the first and last names, email and password, a user image and a button to submit the sign up:  

```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/background"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingBottom="@dimen/activity_vertical_margin"

    tools:context=".SignUpActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_centerInParent="true"
        android:orientation="vertical">

        <GridLayout
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:paddingBottom="10dp">

            <LinearLayout
                android:layout_width="190dp"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:paddingRight="5dp">

                <EditText
                    android:id="@+id/etFirstName"
                    android:layout_width="match_parent"
                    android:layout_height="50dp"
                    android:background="@drawable/edittext_top_bg"
                    android:drawableRight="@drawable/user"
                    android:hint="  First Name"
                    android:textColorHint="#bbbbbb" />

                <EditText
                    android:id="@+id/etLastName"
                    android:layout_width="match_parent"
                    android:layout_height="50dp"
                    android:layout_marginTop="30dp"
                    android:background="@drawable/edittext_top_bg"
                    android:drawableRight="@drawable/user"
                    android:hint="  Last Name"
                    android:textColorHint="#bbbbbb" />
            </LinearLayout>

            <ImageView
                android:id="@+id/ivUserImage"
                android:layout_width="150dp"
                android:layout_height="133dp"
                android:onClick="onClickOfPhotoButton"
                android:src="@drawable/takepictureicon" />
        </GridLayout>

        <EditText
            android:id="@+id/etEmail"
            android:layout_width="match_parent"
            android:layout_height="50dp"
            android:layout_marginBottom="10dp"
            android:background="@drawable/edittext_top_bg"
            android:drawableRight="@drawable/email"
            android:hint="Email"
            android:padding="10dp"
            android:textColorHint="#bbbbbb" />

        <EditText
            android:id="@+id/etPass"
            android:layout_width="match_parent"
            android:layout_height="50dp"
            android:layout_marginTop="-2dp"
            android:layout_marginBottom="10dp"
            android:background="@drawable/edittext_bottom_bg"
            android:drawableRight="@drawable/password"
            android:hint="Password"
            android:inputType="numberPassword"
            android:padding="10dp"
            android:textColorHint="#bbbbbb" />

        <Button
            android:id="@+id/btnSingIn"
            style="@style/DefaultButtonText"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_margin="4dp"
            android:background="@drawable/button_default_bg"
            android:onClick="onSignUp"
            android:padding="10dp"
            android:text="Create Account" />
    </LinearLayout>
</RelativeLayout>
```

First, the handling of the click of the user image button is created:  

```java
public void onClickOfPhotoButton(View v) {
    //This code redirects to the photo activity.
    selectImage();
}

private void selectImage() {
    final CharSequence[] items = { "Take Photo", "Choose from Library", "Cancel" };
    AlertDialog.Builder builder = new AlertDialog.Builder(SignUpActivity.this);
    builder.setTitle("Add Photo!");
    builder.setItems(items, new DialogInterface.OnClickListener() {
        @Override
        public void onClick(DialogInterface dialog, int item) {
            //boolean result=Utility.checkPermission(SignUpActivity.this);
            boolean result=true;
            if (items[item].equals("Take Photo")) {
                userChoosenTask="Take Photo";
                if(result)
                    cameraIntent();
            } else if (items[item].equals("Choose from Library")) {
                userChoosenTask="Choose from Library";
                if(result)
                    galleryIntent();
            } else if (items[item].equals("Cancel")) {
                dialog.dismiss();
            }
        }
    });
    builder.show();
}

private void cameraIntent()
{
    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
    startActivityForResult(intent, REQUEST_CAMERA);
}

private void galleryIntent()
{
    Intent intent = new Intent();
    intent.setType("image/*");
    intent.setAction(Intent.ACTION_GET_CONTENT);//
    startActivityForResult(Intent.createChooser(intent, "Select File"),SELECT_FILE);
}
```

Next, we handle the selected options:  
```java
@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    if (resultCode == Activity.RESULT_OK) {
        if (requestCode == SELECT_FILE) {
            onSelectFromGalleryResult(data);
        }else if (requestCode == REQUEST_CAMERA) {
            onCaptureImageResult(data);
        }
    }
}

private void onSelectFromGalleryResult(Intent data) {
    Bitmap bm=null;
    if (data != null) {
        try {
            bm = MediaStore.Images.Media.getBitmap(getApplicationContext().getContentResolver(), data.getData());
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    this.userPhoto=bm;
    userImage.setImageBitmap(bm);
}

private void onCaptureImageResult(Intent data) {
    Bitmap thumbnail = (Bitmap) data.getExtras().get("data");
    ByteArrayOutputStream bytes = new ByteArrayOutputStream();
    thumbnail.compress(Bitmap.CompressFormat.JPEG, 90, bytes);

    File destination = new File(Environment.getExternalStorageDirectory(),
        System.currentTimeMillis() + ".jpg");

    FileOutputStream fo;
    try {
        destination.createNewFile();
        fo = new FileOutputStream(destination);
        fo.write(bytes.toByteArray());
        fo.close();
    } catch (FileNotFoundException e) {
        e.printStackTrace();
    } catch (IOException e) {
        e.printStackTrace();
    }
    this.userPhoto=thumbnail;
    userImage.setImageBitmap(thumbnail);
}
```

Finally, we handle user sign up:  

```java
public void onSignUp(View v)
{
    //add the sign up details to firebase
    String email = inputEmail.getText().toString().trim();
    String password = inputPassword.getText().toString().trim();

    if (TextUtils.isEmpty(email)) {
        Toast.makeText(getApplicationContext(), "Enter email address!", Toast.LENGTH_SHORT).show();
        return;
    }

    if (TextUtils.isEmpty(password)) {
        Toast.makeText(getApplicationContext(), "Enter password!", Toast.LENGTH_SHORT).show();
        return;
    }

    if (password.length() < 6) {
        Toast.makeText(getApplicationContext(), "Password too short, enter minimum 6 characters!", Toast.LENGTH_SHORT).show();
        return;
    }

    if (true) {
        Toast.makeText(getApplicationContext(), "inside firebase sign up ", Toast.LENGTH_SHORT).show();
    }
    //create user
    auth.createUserWithEmailAndPassword(email, password)
        .addOnCompleteListener(SignUpActivity.this, new OnCompleteListener<AuthResult>() {
        @Override
        public void onComplete(@NonNull Task<AuthResult> task) {
            Toast.makeText(SignUpActivity.this, "createUserWithEmail:onComplete:" + task.isSuccessful(), Toast.LENGTH_SHORT).show();
            // If sign in fails, display a message to the user. If sign in succeeds
            // the auth state listener will be notified and logic to handle the
            // signed in user can be handled in the listener.
            if (!task.isSuccessful()) {
                Toast.makeText(SignUpActivity.this, "Authentication failed." + task.getException(),
                Toast.LENGTH_SHORT).show();
            } else {
                startActivity(new Intent(SignUpActivity.this, LoginActivity.class));
                finish();
            }
        }
    });
}
```

The following shows the initial and filled in Sign up activity:  

![Initial Sign Up](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Signup%20Initial.png)
![Completed Sign Up](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Signup%20Completed.png)

## Forgot Password
[activity_forgot_password.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/layout/activity_forgot_password.xml)  
[ForgotPasswordActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/ForgotPasswordActivity.java)  

The password reset page consists of an email edit box, a button to request a reset and a back button:  

```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_gravity="center"
    android:background="@drawable/background"
    android:fitsSystemWindows="true"
    tools:context=".ForgotPasswordActivity">

    <LinearLayout
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="30dp"
        android:gravity="center"
        android:orientation="vertical"
        android:padding="@dimen/activity_horizontal_margin">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:padding="10dp"
            android:text="Forgot Password"
            android:textColor="@android:color/holo_blue_dark"
            android:textSize="20sp" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginBottom="10dp"
            android:gravity="center_horizontal"
            android:padding="@dimen/activity_horizontal_margin"
            android:text="@string/forgot_password_msg"
            android:textColor="@android:color/holo_blue_dark"
            android:textSize="14sp" />

        <com.google.android.material.textfield.TextInputLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content">

            <EditText
                android:id="@+id/email"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="20dp"
                android:layout_marginBottom="10dp"
                android:hint="@string/prompt_email"
                android:inputType="textEmailAddress"
                android:textColor="@android:color/black"
                android:textColorHint="@android:color/darker_gray"
                android:autofillHints="" />
        </com.google.android.material.textfield.TextInputLayout>

        <!-- Login Button -->
        <Button
            android:id="@+id/btn_reset_password"
            style="@style/DefaultButtonText"
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="20dip"
            android:background="@drawable/button_default_bg"
            android:onClick="resetPassword"
            android:text="Reset Password" />

        <Button
            android:id="@+id/btn_back"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:background="@null"
            android:onClick="goBack"
            android:text="Go Back"
            android:textColor="@android:color/holo_blue_dark" />
    </LinearLayout>

    <ProgressBar
        android:id="@+id/progressBar"
        android:layout_width="30dp"
        android:layout_height="30dp"
        android:layout_gravity="center|bottom"
        android:layout_marginBottom="20dp"
        android:visibility="gone" />
</RelativeLayout>
```

The first part is to handle the back button navigation:  

```java
public void goBack(View v) {
        Intent redirect = new Intent(ForgotPasswordActivity.this, WelcomeActivity.class);
        startActivity(redirect);
    }
```

Then the reset request button functionality must send the request to Firebase:  

```java
public void resetPassword(View v) {
    String email = inputEmail.getText().toString().trim();

    if (TextUtils.isEmpty(email)) {
        Toast.makeText(getApplication(), "Enter your registered email id", Toast.LENGTH_SHORT).show();
        return;
    }

    auth.sendPasswordResetEmail(email)
        .addOnCompleteListener(new OnCompleteListener<Void>() {
        @Override
        public void onComplete(@NonNull Task<Void> task) {
            if (task.isSuccessful()) {
                Toast.makeText(ForgotPasswordActivity.this, "We have sent you instructions to reset your password!", Toast.LENGTH_SHORT).show();
            } else {
                Toast.makeText(ForgotPasswordActivity.this, "Failed to send reset email!", Toast.LENGTH_SHORT).show();
            }
        }
    });
}
```

The following are screenshots of the initial and completed Password Reset Activities:  

![Initial Forgot Password](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Reset%20Initial.png)
![Completed Forgot Password](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Reset%20Completed.png)

## Home
[activity_home.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/layout/activity_home.xml)  
[HomeActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/HomeActivity.java)  

The home page consists of edit boxes for a name and phone number and two buttons to save the name/phone number pair and a logout:  

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/background"
    android:orientation="vertical"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingBottom="@dimen/activity_vertical_margin"
    tools:context=".HomeActivity">

    <TextView
        android:id="@+id/txt_user"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:paddingTop="@dimen/activity_horizontal_margin"
        android:paddingBottom="@dimen/activity_horizontal_margin"
        android:textColor="@android:color/holo_blue_dark"
        android:textSize="20sp" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <com.google.android.material.textfield.TextInputLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content">

            <EditText
                android:id="@+id/name"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Name"
                android:inputType="textCapWords"
                android:maxLines="1"
                android:textColor="@android:color/holo_blue_dark"
                android:autofillHints="" />

        </com.google.android.material.textfield.TextInputLayout>

        <com.google.android.material.textfield.TextInputLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content">

            <EditText
                android:id="@+id/phone"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:hint="Phone"
                android:inputType="textPhonetic"
                android:maxLines="1"
                android:textColor="@android:color/holo_blue_dark"
                android:autofillHints="" />
        </com.google.android.material.textfield.TextInputLayout>

        <Button
            android:id="@+id/btn_save"
            style="?android:textAppearanceSmall"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="16dp"
            android:background="@color/colorPrimary"
            android:text="@string/save_profile"
            android:onClick="saveProfile"
            android:textColor="@android:color/white"
            android:textStyle="bold" />

        <Button
            android:id="@+id/btn_logout"
            style="?android:textAppearanceSmall"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="16dp"
            android:background="@color/colorPrimary"
            android:text="@string/logout"
            android:onClick="logout"
            android:textColor="@android:color/white"
            android:textStyle="bold" />
    </LinearLayout>

</LinearLayout>
```

The first step is to setup the Firebase settings and set the appropriate toggle state for the save button:  
```java
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_home);

    // Displaying toolbar icon
    getSupportActionBar().setDisplayShowHomeEnabled(true);
    getSupportActionBar().setIcon(R.mipmap.ic_launcher);

    txtDetails = (TextView) findViewById(R.id.txt_user);
    inputName = (EditText) findViewById(R.id.name);
    inputPhone = (EditText) findViewById(R.id.phone);
    btnSave = (Button) findViewById(R.id.btn_save);

    mFirebaseInstance = FirebaseDatabase.getInstance();

    // get reference to 'users' node
    mFirebaseDatabase = mFirebaseInstance.getReference("users");

    // store app title to 'app_title' node
    mFirebaseInstance.getReference("app_title").setValue("Realtime Database");

    // app_title change listener
    mFirebaseInstance.getReference("app_title").addValueEventListener(new ValueEventListener() {
        @Override
        public void onDataChange(DataSnapshot dataSnapshot) {
            Log.e(TAG, "App title updated");

            String appTitle = dataSnapshot.getValue(String.class);

            // update toolbar title
            getSupportActionBar().setTitle(appTitle);
        }

        @Override
        public void onCancelled(DatabaseError error) {
            // Failed to read value
            Log.e(TAG, "Failed to read app title value.", error.toException());
        }
    });

    toggleButton();
}

private void toggleButton() {
    if (TextUtils.isEmpty(userId)) {
        btnSave.setText("Save");
    } else {
        btnSave.setText("Update");
    }
}
```

Then we add the functionality to the save button to either save then entry or update it:

```java
public void saveProfile(View view) {
    String name = inputName.getText().toString();
    String phone = inputPhone.getText().toString();

    // Check for already existed userId
    if (TextUtils.isEmpty(userId)) {
        createUser(name, phone);
    } else {
        updateUser(name, phone);
    }
}

private void createUser(String name, String phone) {
    if (TextUtils.isEmpty(userId)) {
        userId = mFirebaseDatabase.push().getKey();
    }
    User user = new User(name, phone);
    mFirebaseDatabase.child(userId).setValue(user);
    addUserChangeListener();
}

private void updateUser(String name, String phone) {
    // updating the user via child nodes
    if (!TextUtils.isEmpty(name))
        mFirebaseDatabase.child(userId).child("name").setValue(name);

    if (!TextUtils.isEmpty(phone))
        mFirebaseDatabase.child(userId).child("phone").setValue(phone);
}
```

Then we create a function to keep the data on-screen updated:  

```java
private void addUserChangeListener() {
    // User data change listener
    mFirebaseDatabase.child(userId).addValueEventListener(new ValueEventListener() {
        @Override
        public void onDataChange(DataSnapshot dataSnapshot) {
            User user = dataSnapshot.getValue(User.class);

            // Check for null
            if (user == null) {
                Log.e(TAG, "User data is null!");
                return;
            }
            Log.e(TAG, "User data is changed!" + user.name + ", " + user.phone);

            // Display newly updated name and phone
            txtDetails.setText(user.name + ", " + user.phone);

            // clear edit text
            inputName.setText("");
            inputPhone.setText("");
            toggleButton();
        }

        @Override
        public void onCancelled(DatabaseError error) {
            // Failed to read value
            Log.e(TAG, "Failed to read user", error.toException());
        }
    });
}
```

Finally, I added the functionality to logoff:  

```java
public void logout(View view) {
    try {
        FirebaseAuth.getInstance().signOut();
        finish();
    } catch (Exception e) {
        Log.e(TAG, "Unable to contact authorization server");
    }
}
```

The following show the initial Home page, filled out Home page and a save Home page:  

![Initial Home Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Home%20Initial.png)
![Completed Home Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Home%20Completed.png)
![Saved Home Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Home%20Saved.png)

# Issues
No issues occurred during this ICP

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/KkmSyW-aV7o/0.jpg)](https://www.youtube.com/watch?v=KkmSyW-aV7o)

# References
No references were used in this ICP