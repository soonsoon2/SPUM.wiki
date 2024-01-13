# Export Prefab

**1. Prefab extraction capability**

Characters created through SPUM are saved in Prefab format.
Export can be leveraged in a variety of Unity projects.

[![Video Label](https://img.youtube.com/vi/5xbX4msUnlI/0.jpg)](https://youtu.be/5xbX4msUnlI)

**2. Extract Prefab**

1) Click Export Package

[Assets->Resources->SPUM->SPUM_Units] Character prefabs created and saved through SPUM in the path exist.
Right-click and click Export Package.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/3a052363-5391-4b58-92d9-4d2f966819f3)

2) Export Progress

When the ‘Exporting package’ window appears, press the ‘Export’ button to extract the character.
After setting the desired save path, press ‘Save’ to complete the save as a Package file.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/b8c56112-9fca-4302-b844-ba08fa0e1edd)

The character whose extraction is completed is in the designated path Saved in ‘character name.unitypackage’ format.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/0fda0b12-1655-4403-b180-5666fbe58283)


***

# Sheet image & Gif

**1. Atlas, GIF extract?**

SPUM can extract created characters in image and gif file formats.
It can be used in Atlas format and Gif, which shows the moving image of the character.

[![Video Label](https://img.youtube.com/vi/9RFScvge30Y/0.jpg)](https://youtu.be/9RFScvge30Y)


**2. Extracting Atlas, GIFs**

1) Run ‘SPUM_SheetExporter’ in the path [Assets->Spum->Sprite_SheetExporter(Beta)->Scene].

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/b28a2326-b150-40db-85b4-4a0523db1a5b)

2) Click on ‘SPUM_ExporterManager’ inside Hierarchy.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/3eeb4b77-e822-4045-af7b-d8adfc0c2952)

3) Click the icon next to property ‘Unit Prefab’ in the Inspector internal ‘SPUM_Exporter’.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/88582198-2a9b-4fd3-a792-db2b7181c431)

4) When the ‘Select GameObject’ window appears, click ‘Asset’ and select the character prefab you want.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/bb2b116f-b072-48bf-8171-af98a91e1b3c)

5) Select the Unit Type of the character you want.
There is a difference in animation motion by Unit Type.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/5a43b737-02b3-48cb-bbd5-a333c0e00eda)

6) Utilize the ‘SPUM_Exporter’ internal property to set various property values such as image name and size.
Each property is shown below.

* SPUM_Exporter Clean up each property
* Unit Prefab – Selected Character Prefab
* Unit Type – Tribe Animation Selection
* Separated – Create an Individual Image File
* Image Name – the name of the image to be output
* Image Size – Size of the character image
* Full Size – Animation Sheet Size
* Scale Factor – Character Output Size Scale
* Frame Rate – Number of frames to be seen per second
* Disable Gif Export – Whether to create a Gif file
* Animation TimeDelay – Time Interval Between Gif Frames
* Disable Background Transparency – Background Transparency
* Gif Alpha Back Color – Transparent Settings
* When setup is complete, click ‘Make Sprite Images’ to create Gif and Sprite images.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/6f127c80-680c-4ece-9846-437f41d4a020)

7) When you are done creating the image, you can check the generated Atlas in the [Assets->Spum->ScreenShots] path.
You can also view Gif files categorized by each motion in the GifExports folder.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/e0e9fbbd-c53c-4d1e-b3fc-7660671dabf5)

*. If the Game window in the Unity Editor is smaller than a certain size, Atlas and Gif results will turn gray.
If you look in the Console window, you will see an error similar to the one below.
If you increase the size of the Game window and then extract it again, you can see that it works properly.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/07a0bc93-28ce-45e3-9837-584d6a3f7d14)


***


# Using Prefab object

**1. What is Unity Project Prefab Apply?**

Characters created through SPUM can be extracted in Package format through Export and added to My Project.
See Extract Prefab for information on how to extract characters.

**2. Apply Unity Project Prefab**

1) Click [Import Package->Custom Package] in the Unity project to bring up the SPUM character.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/42bc28cd-d39e-4fab-80ab-3df1763870e7)

2) Select the saved SPUM character in the folder.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/d5f15cfe-c1c0-4694-a302-fca67d3476de)

3) When the Import Unity Package window appears, click ‘Import’ to add it.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/f3497128-bc5c-4621-bf57-ff1ebc6ac981)

4) You can see that the elements required for the project and the character prefabs have been added.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/0b194ab0-de40-4eb9-a583-e0caa29b1491)

5) Let’s write a script for the prefab operation you added.
Create a new C# script with [Create->C# Script] in your project.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/6ad45614-3150-4498-83a1-df552ded8a49)

6) File name is set to ‘move_test’.
You can set the name to suit your purpose.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/f283fbee-8980-432c-a1e1-f1ad6b65eb53)

7) You have created a source for testing simple movements and attacks.
Using the sources below, you can experience the attack by clicking Move through the arrow keys, Z.

`using System.Collections;`
`using System.Collections.Generic;`
`using UnityEngine;`

`public class move_test : MonoBehaviour`
`{`
    `private Animator animator;`

    `private void Awake(){`
        `animator = GetComponent<Animator>();`
    `}`
    
    `// Start is called before the first frame update`
    `void Start()`
    `{`
        
    `}`

    `// Update is called once per frame`
    `void Update()`
    `{`
        `float moveX = Input.GetAxis("Horizontal");`
        `float moveY = Input.GetAxis("Vertical");`

        `Vector3 moveVector = new Vector3(moveX, moveY, 0f);`

        `transform.Translate(moveVector.normalized*Time.deltaTime*5f);`

        `if (moveX!=0||moveY!=0)`
        `{`
            `animator.SetFloat("RunState", 0.5f );`
        `}`
        `else`
        `{`
            `animator.SetFloat("RunState", 0 );`
        `}`
       
        `if (Input.GetKeyDown(KeyCode.Z))`
        `{`
            `animator.SetTrigger("Attack");`
        `}`
    `}`
`}`

8) Then, we placed the character prefab in Scene to check the actual operation.
Select ‘UnitRoot’ inside the character prefab.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/3436d2b9-7ddb-43d0-9beb-07b421c5212d)

9) Insert the C# code for character manipulation inside the Inspector of ‘UnitRoot’.
Drag and drop the script ‘move_test’ and add it.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/abea72d2-c3cc-4579-8935-62d3716e9bb8)

10) After you run the project, you can verify that movements and attacks work.
The SPUM character can be utilized in various ways by applying the above method.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/e0a3aee8-ce28-4a7a-8a46-61f8a52477ec)


***


# Using sheet image

**1. What is the apply of Unity Project Atlas**

Characters created through SPUM can be extracted in Atlas and Gif formats through Export and added to My Project.
See Sheet image & Gif for the character Atlas extraction method.

**2. Applying Unity Project Atlas**

1) Inserts the character Atlas you created in the Unity Editor.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/e019c49f-627a-41e9-9989-df62626d1c42)

2) Change the required property values in the Inspector window of the Atlas you inserted.
Set the ‘Texture Type’ property value to Sprite (2D and UI).
Set the ‘Spring Mode’ property value to ‘Spring Mode’.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/2f6ec712-bf48-49e0-83bf-be7e659e11de)

3) Click ‘Sprite Editor’ to enter.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/77185ead-04f5-4222-9d71-2396adfbfb28)

4) If no changes have been made, the pop-up window below will be displayed.
Click Apply to apply.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/103bb371-9846-47da-9af8-0f7915404180)

5) When the ‘Spring Editor’ window is launched, click the ‘Slice’ menu.
Then set the property value ‘Type’ to ‘Grid by Cell Count’.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/1cca689e-110d-4117-beb8-74ca773559bb)

6) Change the value of the ‘Type’ property and specify the ‘Column & Row’ value to 4 respectively.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/6ecc37db-cc7e-44e4-a4c4-12c95652a0ac)

7) Set the property value of ‘Pivot’ to ‘Custom’ to set the character’s reference point.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/d2cdc597-4c26-44b1-86f3-23c15459625d)

8) Enter the appropriate number for ‘Custom Pivot’.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/8280d23a-6df0-4ef3-8271-63db1aeb4882)

9) Press the ‘Slice’ button to divide the image after all settings have been completed.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/2d95b451-a9ce-4a0e-af5f-1a16a6eee967)

10) You can see that the images are divided by area.
You can adjust the Pivot position individually by selecting each area.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/e133f49b-20b8-44a0-b406-ffc19426443c)

11) See if Atlas is well divided, then click ‘Apply’ to save your changes.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/802138ec-4e28-497a-a149-8f8325e1befc)

12) Drag & Drop Atlas to be applied inside ‘Scene’ on Unity Editor.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/4818cbf4-011a-4ff5-a38c-40bb1326b04b)

13) Set and save the file name.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/63aad056-1565-4112-80ae-70f111201dab)

14) You can look at the creation of an animation-related file.
You can then run the scene to verify that the animation is working.
You can apply this method to animate and utilize Atlas you want.

![image](https://github.com/soonsoon2/SPUM_Official/assets/25531159/2e2aa00c-fb23-4996-993c-21b1228348a2)

***


