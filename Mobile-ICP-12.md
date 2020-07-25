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

![Initial SignIn](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Signin%20Initial.png)
![Completed SignIn](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Signin%20Completed.png)

## Sign Up
[activity_sign_up.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/layout/activity_sign_up.xml)  
[SignUpActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/SignUpActivity.java)  

![Initial Sign Up](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Signup%20Initial.png)
![Completed Sign Up](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Signup%20Completed.png)

## Forgot Password
[activity_forgot_password.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/layout/activity_forgot_password.xml)  
[ForgotPasswordActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/ForgotPasswordActivity.java)  

![Initial Forgot Password](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Reset%20Initial.png)
![Completed Forgot Password](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Reset%20Completed.png)

## Home
[activity_home.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/res/layout/activity_home.xml)  
[HomeActivity.java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Sources/Firebase/app/src/main/java/com/webmobile/firebase/HomeActivity.java)  

![Initial Home Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Home%20Initial.png)
![Completed Home Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Home%20Completed.png)
![Saved Home Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/Firebase%20Home%20Saved.png)

# Issues
No issues occurred during this ICP

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/KkmSyW-aV7o/0.jpg)](https://www.youtube.com/watch?v=KkmSyW-aV7o)

# References
No references were used in this ICP