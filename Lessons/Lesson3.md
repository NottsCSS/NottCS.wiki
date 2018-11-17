# Table of Contents

1. [Creating a project](#creating-a-project)
2. [Basic XAML](#basic-xaml)
    * [Tips](#tips)
    * [Examples](#examples)
3. [Data Binding](#data-binding)
4. [MVVM Basics](#mvvm-basics)



# Creating a project
Go to File -> New -> New Project

Select Cross-Platform

Select Mobile App(Xamarin.Forms)
![image](https://user-images.githubusercontent.com/22704923/48537794-946f1080-e8ed-11e8-8800-f81ecde1eb91.png)

Note: In case you cannot see Xamarin.Forms option you can go Visual Studio Installer and install .NET Mobile Development

You should see something like this in Solution Explorer.

![image](https://user-images.githubusercontent.com/22704923/48538111-853c9280-e8ee-11e8-91df-07928a00111e.png)



It is fine if you don't have the UWP project, although it is recommended to have, because building and running UWP is fastest, but Windows only.
# Basic XAML
Extensible Application Markup Language (XAML) is a declarative XML-based language developed by Microsoft that is used for initializing structured values and objects.

Read through the tutorial here:
https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/

## Tips
You can look through all the possible options when looking through Visual Studio's suggestions, as seen below.
![image](https://user-images.githubusercontent.com/22704923/48538612-e6189a80-e8ef-11e8-9d20-aa5479641f9f.png)

You can preview your UI when you are doing the design
![image](https://user-images.githubusercontent.com/22704923/48539666-d6e71c00-e8f2-11e8-999d-59158259f32f.png)


## Examples

### **StackLayout**
Considered a container. Able to keep adding elements, will order elements sequentially. 

Example of 2 Labels inside a StackLayout
```XML
<StackLayout>
    <Label Text="Welcome to Xamarin.Forms!" 
        HorizontalOptions="Center"
        VerticalOptions="CenterAndExpand" />
    <Label Text="HELLO"
            FontSize="Large"
            HorizontalOptions="Center"
            VerticalOptions="CenterAndExpand" />
</StackLayout>
```

### **Grid**
Also another container. Much more controllable than **StackLayout**, can adjust rows and heights based on screen size, absolute size, or child element size.

Only way to add row is to add **RowDefinition**, column then **ColumnDefinition**
Example of a 3x3 Grid
```XML
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
        <RowDefinition Height="100" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="100" />
    </Grid.ColumnDefinitions>
    ...
</Grid>
```
### **Height/Width Definitions**
----
### **1. Auto**
Resizes based on child element in the row/column, i.e. if child element is 60px wide then the row will be 60px wide

### **2. &ast;**
Takes up the rest of the space in the row/column
### **3. &lt;Some number&gt;**
Takes up number of pixels according to the specified number

------
### **Special case: Multiple rows/columns with &ast;**
```XML
<Grid.RowDefinitions>
    <RowDefinition Height="3*" />
    <RowDefinition Height="*" />
    <RowDefinition Height="100" />
</Grid.RowDefinitions>
```
In this case 100 pixels will be first allocated to the 3rd row. Then for the remaining space, 75% goes to 1st row, 25% goes to 2nd row

----
### **Assigning Child to Cell**
XAML uses 0 indexing, meaning the example below is assigned to the cell in row 2 column 2.
```XML
<Entry Grid.Row="1" Grid.Column="1"
        Text="{Binding StudentId}"/>
```


-----
## Practice
Design something like this using grid

![image](https://user-images.githubusercontent.com/22704923/48545945-04879180-e902-11e8-9c97-b5a0a94ffcfb.png)

#### Quick Note:
When doing the exercise, you will find that vistual studio will actually given you some suggestion on what to auto-complete. Here is an example of what I'm talking about:
![image](https://github.com/NottsCSS/NottCS/blob/WikiImage/WikiImages/Suggestion.png)

You can read up on every single of the element/property that XamarinForms provide in the <a href="https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/" target="_blank">XamarinForms Documentations</a>

The documentation shows both the implementation of the UI element in XAML and C#.

### This is the solution
```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="50" />
        <RowDefinition Height="50" />
        <RowDefinition Height="50" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="100" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>

    <Label Grid.Row="0"
            Grid.Column="0"
            Text="Name" 
            Margin="5"
            HorizontalTextAlignment="End"
            HorizontalOptions="Center"
            VerticalTextAlignment="Center" />

    <Entry Grid.Row="0" Grid.Column="1"
            Text="{Binding Name}"/>

    <Label Grid.Row="1"
            Grid.Column="0"
            Text="Student ID" 
            Margin="5"
            HorizontalTextAlignment="End"
            HorizontalOptions="Center"
            VerticalTextAlignment="Center" />
    <Entry Grid.Row="1" Grid.Column="1"
            Text="{Binding StudentId}"/>

    <Label Grid.Row="2"
            Grid.Column="0"
            Text="Email" 
            Margin="5"
            HorizontalTextAlignment="End"
            HorizontalOptions="Center"
            VerticalTextAlignment="Center" />
    <Entry Grid.Row="2" Grid.Column="1"
            Text="{Binding Email}" />

    <Button Grid.Row="3"
            Grid.Column="0"
            Grid.ColumnSpan="2"
            VerticalOptions="End"
            Text="Submit" />
</Grid>
```



# Data Binding
Data binding basically binds the UI with some data storage class, in this case normally the ViewModel. This allows us to completely separate the data from the UI. We can also separate a lot of UI logic from the UI itself, such as the function that is ran when a button is clicked. 

Through this, because most of our data and logic no longer relies on the UI, we can easily swap out the UI display, and we can easily test most of our logic without a UI. With the use of automated testing, we can save a lot of time testing the UI logic.

Moreover it also makes code management simple, as the person in charge of UI styling doesn't need to care anything about where each data goes and so on.

## 1. Add a new class
![image](https://user-images.githubusercontent.com/22704923/48544781-567ae800-e8ff-11e8-8991-14d5262d9b08.png)

Name it MainViewModel

![image](https://user-images.githubusercontent.com/22704923/48544837-73afb680-e8ff-11e8-8712-5f7c37012bcf.png)

## 2. Edit the class

i) Make the class public

ii) Add a few public [properties](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties)

```csharp
public class MainViewModel
{
    public string Name { get; set; }
    public string StudentId { get; set; }
    public string Email { get; set; }
}
```

Note: It has to be properties for the binding to work, property has the "get set" while fields don't


## 3. Instantiate the class
Go to MainPage.xaml.cs

In the constructor of MainPage, instantiate a MainViewModel object, and assign it to the BindingContext property

```csharp        
public MainPage()
{
    InitializeComponent();
    BindingContext = new MainViewModel();
}
```
MainPage is a partial class because the definition of the class is split into 2 parts, 1 part in the .xaml and 1 part in the .cs file. Although they seem different and intuitively they can't combine, just know that the .xaml file will be compiled into the same intermediate language that the .cs file will be compiled into, and this is how the .xaml and .cs file is combined into 1. This also means that any variable you declare in the xaml file can be accessed in the .cs file and vice versa.

To access UI element in the .cs file, you will need to give a name/identifier to the element.
In this case, the grid element is given a name/identifier of "mainGrid":
.xaml part
```XML
<Grid x:Name="mainGrid">
   ....
</Grid>
```
Now you can access the grid in the .cs part also known as the **Code Behind**.

You can add elements directly to the grid using the name/identifier like so in the .cs part
```csharp
mainGrid.Children.Add(new Label() { Text = "HELLO" });
```

## 4. Bind the property from the XAML code
```xml
<Entry Grid.Row="0" Grid.Column="1"
       Text="{Binding Name}"/>
```

## 5. Create a function to print the data
In MainViewModel.cs
Add a function to print data
e.g.
```csharp
private void Print()
{
    Debug.WriteLine($"Name: {Name}");
    Debug.WriteLine($"StudentId: {StudentId}");
    Debug.WriteLine($"Email: {Email}");
}
```

## 6. Create a wrapper for this function
This is called a Command, can be used to bind to a button. You cannot bind a function to a button.
Also in MainViewModel.cs
```csharp
public ICommand ClickCommand {
    get { return new Xamarin.Forms.Command(Print); }
}
```
## 7. Bind this function to the button
```XML
<Button Text="Submit" 
        Command="{Binding ClickCommand}"/>
```

## 8. Run the application in Debug mode
For an android app that looks like this

![image](https://user-images.githubusercontent.com/22704923/48547988-c771ce00-e906-11e8-93dd-593de89af279.png)

Press the submit button.

Open the output window
![image](https://user-images.githubusercontent.com/22704923/48548033-ea9c7d80-e906-11e8-8dcd-8ca6ecf00215.png)

Data binding works now


# MVVM Basics
The Model-View-ViewModel (MVVM) architectural pattern was invented with XAML in mind. The pattern enforces a separation between three software layers.

1) the XAML user interface, called the View
2) Underlying data model, called the Model
3) An intermediary between the View and the Model, called the ViewModel

The View and the ViewModel are often connected through data bindings defined in the XAML file. The BindingContext for the View is usually an instance of the ViewModel

Note that there is also another very important layer, called **Services**. This is where most of the logic is handled, such as sending data to server or reading data from server.

In a very pure MVVM context, the ViewModel is only in charge of handling any data that directly deals with the UI, it has no responsibility on anything else, such as data processing. Moreover, in this context, it is necessary for the ViewModel to be able to run in a headless mode (i.e. without UI), such that UI logic can be tested without wasting time launching UI.