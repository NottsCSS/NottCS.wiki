# Table of Contents

1. [Creating a project](creating-a-project)
2. [Basic XAML](basic-xaml)
    * [Tips](tips)
    * [Examples](examples)
5. [Data Binding](data-binding)



# Creating a project
Go to File -> New -> New Project

Select Cross-Platform

Select Mobile App(Xamarin.Forms)
![image](https://user-images.githubusercontent.com/22704923/48537794-946f1080-e8ed-11e8-8800-f81ecde1eb91.png)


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
### Height/Width Definitions
### **1. Auto**
Resizes based on child element in the row/column, i.e. if child element is 60px wide then the row will be 60px wide

### **2. &ast;**
Takes up the rest of the space in the row/column
### **3. &lt;Some number&gt;**
Takes up number of pixels according to the specified number

--------
Special case: Multiple rows/columns with **\***
```XML
<Grid.RowDefinitions>
    <RowDefinition Height="3*" />
    <RowDefinition Height="*" />
    <RowDefinition Height="100" />
</Grid.RowDefinitions>
```
In this case 100 pixels will be first allocated to the 3rd row. Then for the remaining space, 25% goes to 1st row, 75% goes to 2nd row

## Practice
Design something like this using grid

![image](https://user-images.githubusercontent.com/22704923/48545945-04879180-e902-11e8-9c97-b5a0a94ffcfb.png)


# Data Binding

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

## 4. Bind the property from the XAML code
