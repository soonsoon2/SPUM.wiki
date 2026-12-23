> This page describes what changed in SPUM 1.7.0. For the current version see [SPUM 1.9.0](https://github.com/soonsoon2/SPUM/wiki/SPUM-190-version) and [How to use](https://github.com/soonsoon2/SPUM/wiki/How-to-use-SPUM).

This page introduces the updates for SPUM version 170.


# SPUM Manager Update

There have been many changes to the SPUM Manager system.

** In most cases, you can resolve the issue by re-importing the SPUM Manager. **

​

## 0) Added clean install feature
- This update has changed a lot in SPUM's file structure, prefab system, etc. So if you are updating to version 170 or doing a new install, you may see the following clean install pop-up. If possible, please install through a clean install.

![image](https://github.com/user-attachments/assets/e1dd4f93-6760-44c6-a7a3-9ad3b9a07f91)


​
If you add a package or have a problem while using it, select the SPUM_Manager object and click Regenerate data & Load Package at the bottom to properly connect the data again.

![image](https://github.com/user-attachments/assets/bb38bb4d-de68-4c58-80dd-5cc1773086ff)


If the debug message below is printed in the bottom console window, it has been loaded properly.

![image](https://github.com/user-attachments/assets/37de559b-1de4-4c3a-8d94-9eb7fbf9beaf)



​

## 1) Added animation state editor features
​
The main UI of SPUM Manager has been slightly changed. The most important part is that Animation State / Animation Preset has been added at the bottom.

![image](https://github.com/user-attachments/assets/0c3d06d7-1afc-4de4-a703-cac6e27739b7)

Press a state to see the clips added to it, as shown below.

![image](https://github.com/user-attachments/assets/9a2609ab-a977-4476-883c-4de9ee9a0149)

​
If you select Add New Clip, you can select the clips that can be added as shown below.

The clips selected by Select are added to the corresponding state, so you can control the animation of each unit by adding your own animation clips according to the state.


![image](https://github.com/user-attachments/assets/996e8a03-b890-455e-9f98-7f04eb4ae705)

​

​

## 2) Added animation preset feature

(This is not working properly in some environments and will be patched.)

​Once you've created an animation for a specific unit or class, you can save it as a "Preset".

![image](https://github.com/user-attachments/assets/df16465b-764c-400a-b34a-6f0788a43cfe)

​
You can create a preset with a new name by pressing the Add button.

![image](https://github.com/user-attachments/assets/058ede68-ff3e-4dc5-a6b8-7642e809e783)

Here, you can give it a custom name by pressing the Rename button (the small blue button).

You must press Enter to save this name.


​
![image](https://github.com/user-attachments/assets/37948a83-b6f6-49fa-baad-43218defbe70)


Clicking the green check button will apply the preset.

![image](https://github.com/user-attachments/assets/80f7cdc6-da00-44bb-99bb-89e941ccd19d)

This feature allows you to apply the same animation presets to other units.

​

​

​

## 3) Changed prefab import functionality

​The design of the import prefab window has been changed.

The existing scrolling method has been changed to a page format, which has solved the problem of stuttering when there are many units.

![image](https://github.com/user-attachments/assets/fa744a45-d3ca-4c4c-8762-021cf5316d1b)




## 4) Ability to convert prefabs and apply presets

​- If you load a prefab that does not match the version, a convert menu like the one below will appear.

![image](https://github.com/user-attachments/assets/e0ad6dc8-e98c-4105-a353-f69ed2f03f25)

​

- You can check the detailed menu for converting as below.

![image](https://github.com/user-attachments/assets/165378b1-8c16-400e-8094-121fb19a65fd)

​

If converted correctly, it will appear as shown below.

![image](https://github.com/user-attachments/assets/af50e91a-d618-4a1a-9d86-94f78d9ec344)

​


## 5) Convert multiple units or apply presets

By pressing Batch Process Mode at the bottom, you can select units, select all and convert all, or apply presets.

![image](https://github.com/user-attachments/assets/f757b830-56ed-4625-9563-bfe3625ab5b6)



Then, you can see that it has been applied as shown below.

(It may take some time depending on the device specifications.)

​
![image](https://github.com/user-attachments/assets/b4c608eb-b154-4a6e-bb7d-fd4628312d97)



​

​

# Add-on System Update


The add-on system of SPUM has changed. The existing package system has been deleted and changed to a resource system.

If the add-on is added correctly, it will have the following folder structure.

![image](https://github.com/user-attachments/assets/f54c196b-b9c0-4dc3-a6aa-cd88dc7c0ce5)

​

If you want to create your own add-on, you can use the SPUM menu at the top (**Tools > SPUM** since 1.9.0).

​
![image](https://github.com/user-attachments/assets/2b64c905-a81b-453e-bff8-5059272c0dba)


With this feature, you can also create and export your own add-ons.