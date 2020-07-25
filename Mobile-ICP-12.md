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

## Employee
[Employee.xml]()  
[Employee.java]()  

The first part was to create the page which included several edit boxes, a spinner and 4 buttons:  

```xml
```

The next part

![Initial Employe Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employee%20Initial.png)
![Completed Employee Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employee%20Completed.png)
![Employee Search Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employee%20Search.png)
![Updated Employee Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson12/Documentation/SQLite%20Employer%20Update.png)

# Firebase

# Issues
No issues occurred during this ICP

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/KkmSyW-aV7o/0.jpg)](https://www.youtube.com/watch?v=KkmSyW-aV7o)

# References
No references were used in this ICP