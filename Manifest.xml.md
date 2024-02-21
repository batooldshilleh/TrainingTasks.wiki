## Introduction:
Here I will discuss the changes I made to the manifest file and its functions.

This file serves as documentation for the program or provides a general overview of it.

## What can we do within this file?
1- I changed the icon.

2- I changed the application name "label".

## Changing the name:
1- Initially, I needed to edit the string file and            
 add the name of the application I wanted to include.

![the string XML file ](https://github.com/batooldshilleh/calculate_android_App/assets/93814390/122d03ab-754b-4ec2-bf74-3f0932600404)


`<resources>
    <string name="Calculator">Calculator</string>
</resources>`

2- Adding the string I created inside the manifest.

` android:label="@string/Calculator"`

## Result 
![image](https://github.com/batooldshilleh/calculate_android_App/assets/93814390/281dddae-a2d6-4fb8-95d3-e58d58d4f654)
