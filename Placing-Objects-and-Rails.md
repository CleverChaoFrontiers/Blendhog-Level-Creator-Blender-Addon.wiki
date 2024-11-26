A level is not a level without some objects! Here is the general guide on how to place and edit them.
# Objects 
## Placing objects
![image](https://github.com/user-attachments/assets/b075bfa5-1bd4-433c-be61-0d9bb60945f9)

Follow the installation guide to find objects in the asset pack inside Blender.

![image](https://github.com/user-attachments/assets/aa5c29d0-1230-4ba5-8e85-a4a701baed32)

Drag an object from the asset pack catalogue into the viewport. You will see an outline of the bounding box of the object

![image](https://github.com/user-attachments/assets/59ef3021-18d1-4a2b-a956-efb62fb5c8af)

Your object has been placed!

## Editing objects

![image](https://github.com/user-attachments/assets/514dad2b-9622-4080-a045-176804e79017)

Objects can be edited in this menu in the Object Properties tab. Check the checkmark to see the options.


![image](https://github.com/user-attachments/assets/942e7ad6-b07c-4a87-a1b9-71265e7f3210)

For the starting position, these are the parameters that can be edited.

![image](https://github.com/user-attachments/assets/28fddcb4-f466-4d4a-9545-2f6ab1049aa7)

Many objects have parameters that are reflected in the viewport, such as different colors and movement positions. These parameters show up with the help of geometry nodes. These geometry nodes are connected to the parameter menu with drivers that are created when the parameter menu is turned on. Turn it off and you can still edit the limited options found in the geometry nodes.

Some objects also have extra geometry node options that is only reflected in Blender (such as toggles for warning messages)

![Animated platform](https://github.com/user-attachments/assets/4464ab58-00dc-4432-826e-ee834091516b)

In the asset pack for Blender 4.1 and up, there is also an animation toggle for seeing various movement options in the viewport.

# Rails
## Placing Rails
Rails and paths are created with curves in Blender. This is the recommended method:

![image](https://github.com/user-attachments/assets/de15a37d-bc35-4cb5-bd88-455aaa54bac8)

Create a bezier curve from the add menu. This curve will be placed at the 3D cursor position (see Blender documentation [here](https://docs.blender.org/manual/en/latest/editors/3dview/3d_cursor.html))


![image](https://github.com/user-attachments/assets/9d026703-8dd2-4370-9a5f-4bc065ff9caf)

Select the curve and go to edit mode. Select all nodes and right click. In the "Set handle type" dropdown, choose "Automatic". The bezier curve will appear straight (From now on DO NOT edit the handles, they are now as accurate to Frontiers as they can be).

![Railcreation](https://github.com/user-attachments/assets/29f4bb83-5dd0-4968-b626-f8938d9d8024)


Create new nodes by extruding from another by selecting a node, extruding by pressing "E" and moving your mouse. Left-click to place the new node

![image](https://github.com/user-attachments/assets/4fe02d18-c268-4810-ba8e-ab4db13dd876)

You can make some cool shapes with these by making more nodes and moving existing nodes by selecting a node and pressing "G" or using another mouse cursor.

## Straight nodes

![image](https://github.com/user-attachments/assets/6d4e083d-1eab-45dc-b955-059b51bcd870)

If you want a straight line between some nodes (for a quickstep section on rails for example), select the handle type "Vector" for those nodes

## Rail tilt
To easily see curve rotation turn on normals in the curve edit menu.

![image](https://github.com/user-attachments/assets/a7b0cfdf-eb44-446c-8229-64987dc1932c)
In Blender 3.6, this option is in the overlay dropdown in edit mode.

![image](https://github.com/user-attachments/assets/843b01e3-cbb1-4244-8506-a7a2d12b826c)
In Blender 4.1 it has its own curve edit mode overlay menu.

![image](https://github.com/user-attachments/assets/5d86f0e8-6723-4c8a-8e66-4db3664562ef)

The arrows indicates the rotation and direction of the rail and can be tilted by selecting a node and pressing CTRL + T

## Rails in Blender 4.1+
If you are using Blender 4.1 or higher, you can get more accurate rails.
Press this button in the tools panel in the blendhog side tab.

![image](https://github.com/user-attachments/assets/a5af1717-b0ee-45b8-af83-8ce16d7ee9ed)

The rail will now be accurate to ingame rails. 

![image](https://github.com/user-attachments/assets/f00f46f4-3642-4800-8c78-ee7d341e7c4b)

In the rail's modifier tab you can change its type and see more settings (if you are using quick export, be aware that the type set by the name will have priority over this modifer)

![image](https://github.com/user-attachments/assets/73746fba-3b28-4901-b3c1-fbeee3832fa1)


_Written by CleverChao_