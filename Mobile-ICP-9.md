* [Introduction](#Introduction)
* [Main Page](#Main-Page)
* [Summary Page](#Summary-Page)
* [Confirmation Page](#Confirmation-Page)
* [Localisation](#Localisation)
* [Issues](#Issues)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
[Starter Code](https://umkc.app.box.com/s/ozrztfw97yhvtf549cdlihjsjbhj3n2a)  

My Pizza: Pizza ordering app  

Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements:  
1. The main activity should look as below (make suitable changes for pizza ordering app!). 
2. Add two more options for the toppings. 
3. Create the 'ORDER' and 'SUMMARY' buttons beside each other.
4. When clicked on 'SUMMARY' button, the summary should display in a new activity in a List View
5. When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen
6. When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows

Note: Use Image, Button, Spinner, Checkbox, Radio Views and Relative/Linear Layouts for completing the task. And include appropriate icon for the app  

Refer the example output: Don't limit yourself to given example screens and you can be more creative.

![Example Pizza App](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Examples.png)

# Main Page
[Main Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/layout/activity_main.xml)  
[Main Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/java/com/webmobile/pizzaapp/MainActivity.java)  

This page consists of a relative layout with nested linear layouts to provide the appropriate appearance and functionality, an edit box for a user to input their name, radio groups of radio boxes to allow the selection of pizza type, spinners for cheese and sauce selection, and checkboxes for toppings selections as well as buttons for increasing and decreasing the amount of pizzas and buttons to navigate between the summary page and confirmation page.  

The first component was the layouts. The entire page is wrapped in a relative layout with the scrollable area containing a vertical linear layout to support scrolling and the buttons have a horizontal linear layout to align the buttons beside each other.

```xml
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingLeft="16dp"
    android:paddingRight="16dp"
    android:paddingTop="16dp"
    android:paddingBottom="16dp">

    <ScrollView
        android:id="@+id/scrollViewOptions"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_above="@id/layoutQuantity"
        android:layout_below="@id/editTextCustomer"
        android:fadeScrollbars="false">

        <LinearLayout
            android:id="@+id/layoutPizzaOptions"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical">
        ...
        </LinearLayout>
    </ScrollView>
    <LinearLayout
        android:id="@+id/layoutPurchase"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="center_horizontal"
        android:layout_alignParentBottom="true">
        ...
    </LinearLayout>
</RelativeLayout>
```

Next, an edit box was added to allow the user to enter their name:  

```xml
<EditText
    android:id="@+id/editTextCustomer"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:autofillHints=""
    android:ems="10"
    android:hint="@string/customer_name_hint"
    android:inputType="textPersonName"
    android:textSize="20sp" />
```

Then 2 radio groups were added with radio buttons in each for type selection:  

```xml
<RadioGroup
    ...>
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/pizza_size"
        android:textSize="18sp" />

     <RadioButton
        android:id="@+id/radioButtonPizzaSmall"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/pizza_small"
        android:textSize="16sp" />

     <RadioButton
        android:id="@+id/radioButtonPizzaMedium"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/pizza_medium"
        android:textSize="16sp" />

    <RadioButton
        android:id="@+id/radioButtonPizzaLarge"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/pizza_large"
        android:textSize="16sp" />
</RadioGroup>

...
```

Then I added 2 spinners for cheese and sauce selection:  

```xml
<LinearLayout
        ...>
    <TextView
        android:id="@+id/textPizzaCheese"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/pizza_cheese"
        android:textSize="18sp" />

    <Spinner
        android:id="@+id/spinnerPizzaCheese"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:entries="@array/cheese_options"
        android:spinnerMode="dropdown" />
</LinearLayout>

...
```

I added checkboxes for toppings selection:

```xml
<TextView
    android:id="@+id/textToppingsOption"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/pizza_toppings"
    android:textSize="24sp" />

<CheckBox
    android:id="@+id/checkBoxHam"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/pizza_ham" />

<CheckBox
    android:id="@+id/checkBoxBeef"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/pizza_beef" />

 ...
```

Then I added outside of the scrollable area, 2 buttons and a text view for the user to increase and decrease the pizza quantity:  

```xml
<LinearLayout
    ....>
    <TextView
        android:id="@+id/textQuantityHeading"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/pizza_quantity_heading"
        android:textSize="20sp" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/buttonDecrement"
        android:text="-"
        android:onClick="DecrementQuantity"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/textQuantity"
        android:text="@string/pizza_quantity"
        android:paddingHorizontal="32dp"/>

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/buttonIncrement"
        android:text="+"
        android:onClick="IncrementQuantity"/>
</LinearLayout>
```

Finally, I added 2 buttons to navigate to the Summary page and Confirmation page:  

```xml
<LinearLayout
    ...>
    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/buttonOrder"
        android:text="@string/pizza_order"
        android:onClick="makeOrder"/>

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginLeft="32dp"
        android:id="@+id/buttonSummary"
        android:text="@string/pizza_summary"
        android:onClick="makeSummary"/>
</LinearLayout>
```

To add functionality to the page and initialize it, I added several functions. The function was the OnCreate, which already existed, where I added initialization of the default values for the spinners:  

```java
Spinner cheeseSpinner = findViewById(R.id.spinnerPizzaCheese);
Spinner sauceSpinner = findViewById(R.id.spinnerPizzaSauce);
cheeseSpinner.setSelection(2);
sauceSpinner.setSelection(1);
```

The next set of functions were responsible for increasing and decreasing the quantity of the pizzas:  

```java
int quantity = 1;

public void IncrementQuantity(View view) {
    ++quantity;
    updateQuantity();
}

public void DecrementQuantity(View view) {
    if(quantity <= 1) {
        Toast.makeText(this, "@string/pizza_too_few", Toast.LENGTH_SHORT).show();
        if(quantity < 1) {
            quantity = 1;
            updateQuantity();
        }
    } else {
        --quantity;
        updateQuantity();
    }
}

private void updateQuantity() {
    TextView quantityCtr = findViewById(R.id.textQuantity);
    quantityCtr.setText("" + quantity);
}
```

Then I created a function that created a summary string of all the user entered values:  

```java
double price = 0.0;

private String getSummary() {
    String summary = "";
    price = 0.0;

    EditText customerCtl = findViewById(R.id.editTextCustomer);
    summary += "Customer name: " + customerCtl.getText().toString() + "\n";

    RadioGroup sizeCtrl = findViewById(R.id.radioGroupPizzaSize);
    RadioButton checkSizeCtrl = findViewById(sizeCtrl.getCheckedRadioButtonId());
    summary += quantity + " pizza\n";
    summary += checkSizeCtrl.getText().toString() + " ";
    switch(sizeCtrl.indexOfChild(checkSizeCtrl)) {
        case 2:
            price += 7.99;
            break;
        case 3:
            price += 9.99;
            break;
        default:
            price += 5.99;
    }

    RadioGroup crustCtrl = findViewById(R.id.radioGroupPizzaCrust);
    RadioButton checkCrustCtrl = findViewById(crustCtrl.getCheckedRadioButtonId());
    summary += checkCrustCtrl.getText().toString() + " Crust\n";

    Spinner cheeseSpinner = findViewById(R.id.spinnerPizzaCheese);
    String cheeseSel = cheeseSpinner.getSelectedItem().toString();
    Spinner sauceSpinner = findViewById(R.id.spinnerPizzaSauce);
    String sauceSel = sauceSpinner.getSelectedItem().toString();
    summary += cheeseSel + " Cheese and " + sauceSel + " Sauce\n";
    price += cheeseSpinner.getSelectedItemPosition() * 0.5;

    String toppings = "";

    if(((CheckBox)findViewById(R.id.checkBoxHam)).isChecked()) {
        toppings += "Ham, ";
        price += 0.5;
    }

    ...

    if(!toppings.isEmpty())
        summary += "Toppings: " + toppings.substring(0, toppings.length() - 2) + "\n";
    else
        summary += "No Toppings\n";

    summary += "Total: $" + (Math.round(price * quantity * 100) / 100.00);

    return summary;
}
```

I implemented a function to navigate to the Summary page:  

```java
public void makeSummary(View view) {
    Intent summaryIntent = new Intent(this, SummaryActivity.class);
    summaryIntent.putExtra("summary", getSummary());
    startActivity(summaryIntent);
}
```

Lastly, I created a function to navigate to the Confirmation page:  

```java
public void makeOrder(View view) {
    Intent orderIntent = new Intent(this, ConfirmationActivity.class);
    orderIntent.putExtra("summary", getSummary());
    EditText customerCtl = findViewById(R.id.editTextCustomer);
    orderIntent.putExtra("customer", customerCtl.getText().toString());
    startActivity(orderIntent);
}
```

This screenshot shows the Main page before the user enters any values:  

![Initial Main Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Main_Initial.png)

This page show what the page looks like when the user has entered all desired things on the pizza:  

![Filled out Main Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Main_Input.png)

# Summary Page
[Summary Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/layout/activity_summary.xml)  
[Summary Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/java/com/webmobile/pizzaapp/SummaryActivity.java)  



![Summery Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Order_page.png)

# Confirmation Page
[Confirmation Page XML](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/layout/activity_confirmation.xml)  
[Confirmation Page Java](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/java/com/webmobile/pizzaapp/ConfirmationActivity.java)  



![Initial Order Page](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Summary_Initial.png)
![Order Page with Email](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Order_Email.png)
![Email Notification](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Documentation/Email_notification.png)

# Localisation
[strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/values/strings.xml)  
[English strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/values-en-rUS/strings.xml)  
[French strings.xml](https://github.com/JAWolfe04/Web_Mobile_Summer_2020/blob/master/Mobile/Mobile_Lesson9/Sources/PizzaApp/app/src/main/res/values-fr-rFR/strings.xml)  

For localisation, I added support for English(US) and French.  

```xml
<resources>
    <string name="app_name">Pizza App</string>
    <string name="pizza_size_crust">Size and Crust</string>
    ...
</resources>
```

```xml
<resources>
    <string name="app_name">Pizza App</string>
    <string name="pizza_size_crust">Size and Crust</string>
    ...
</resources>
```

```xml
<resources>
    <string name="app_name">Pizza App</string>
    <string name="pizza_size_crust">Taille et Croûte</string>
    ...
</resources>
```

# Issues
It trying to implement the emailing functionality, I found that if I navigated to another activity the emailing would never finish.

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/LHPI_Hm5imE/0.jpg)](https://www.youtube.com/watch?v=LHPI_Hm5imE)

# References
1. [Passing Data Between Activities in Android Application— For Beginners](https://medium.com/@gowthamy/passing-data-between-activities-in-android-application-for-beginners-1313a6cbb55a)