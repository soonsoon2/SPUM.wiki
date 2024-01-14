# Export Prefab

**1. Prefab extraction capability**

Characters created through SPUM are saved in Prefab format.
Export can be leveraged in a variety of Unity projects.

[![Video Label](https://img.youtube.com/vi/5xbX4msUnlI/0.jpg)](https://youtu.be/5xbX4msUnlI)

**2. Extract Prefab**

1) Click Export Package

[Assets->Resources->SPUM->SPUM_Units] Character prefabs created and saved through SPUM in the path exist.
Right-click and click Export Package.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/f5f1f4ff-842d-4a3d-a70d-8089403ea3cf)

2) Export Progress

When the ‘Exporting package’ window appears, press the ‘Export’ button to extract the character.
After setting the desired save path, press ‘Save’ to complete the save as a Package file.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/b5d2e620-d63c-4df7-a63c-40aac80a79db)

The character whose extraction is completed is in the designated path Saved in ‘character name.unitypackage’ format.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/bc802cc2-a43f-43a6-9a58-1f74fab933e4)


***

# Sheet image & Gif

**1. Atlas, GIF extract?**

SPUM can extract created characters in image and gif file formats.
It can be used in Atlas format and Gif, which shows the moving image of the character.

[![Video Label](https://img.youtube.com/vi/9RFScvge30Y/0.jpg)](https://youtu.be/9RFScvge30Y)


**2. Extracting Atlas, GIFs**

1) Run ‘SPUM_SheetExporter’ in the path [Assets->Spum->Sprite_SheetExporter(Beta)->Scene].

![image](https://github.com/soonsoon2/SPUM/assets/25531159/6ffb6d03-9ac1-4ef9-b9d4-6a318f7303ba)

2) Click on ‘SPUM_ExporterManager’ inside Hierarchy.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/4cce8e1c-2eed-408a-bc0b-db3be2e348fe)

3) Click the icon next to property ‘Unit Prefab’ in the Inspector internal ‘SPUM_Exporter’.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/e7a5e7ee-d70c-45ce-8844-e887be05a054)

4) When the ‘Select GameObject’ window appears, click ‘Asset’ and select the character prefab you want.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/6fea7b5a-0a45-4036-b8cd-bee274f9ef0b)

5) Select the Unit Type of the character you want.
There is a difference in animation motion by Unit Type.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/afe9f85f-04ab-41bf-ae23-f1863bd3b364)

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

![image](https://github.com/soonsoon2/SPUM/assets/25531159/e84f12a1-309e-4ea1-9f77-1b3c00e83319)

7) When you are done creating the image, you can check the generated Atlas in the [Assets->Spum->ScreenShots] path.
You can also view Gif files categorized by each motion in the GifExports folder.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/b6232e6f-15ce-400c-9293-e935e606a678)

*. If the Game window in the Unity Editor is smaller than a certain size, Atlas and Gif results will turn gray.
If you look in the Console window, you will see an error similar to the one below.
If you increase the size of the Game window and then extract it again, you can see that it works properly.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/6b292b83-037f-4390-b937-1a0d5341e72b)


***


# Using Prefab object

**1. What is Unity Project Prefab Apply?**

Characters created through SPUM can be extracted in Package format through Export and added to My Project.
See Extract Prefab for information on how to extract characters.

**2. Apply Unity Project Prefab**

1) Click [Import Package->Custom Package] in the Unity project to bring up the SPUM character.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/2a0c2fb5-91df-4501-b6b5-c619023b53fa)

2) Select the saved SPUM character in the folder.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/c8be6f5a-d032-4985-a4fc-fd71efcd9777)

3) When the Import Unity Package window appears, click ‘Import’ to add it.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/3a6a2ca3-3a48-427e-bc58-1221c184d438)

4) You can see that the elements required for the project and the character prefabs have been added.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/0d18689d-0fbf-4476-8a22-ddedd958aa29)

5) Let’s write a script for the prefab operation you added.
Create a new C# script with [Create->C# Script] in your project.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/89335a35-062a-4f97-a14d-b4a6645e5da3)

6) File name is set to ‘move_test’.
You can set the name to suit your purpose.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/271ca81a-411b-48e2-90b5-c2851fddf900)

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

![image](https://github.com/soonsoon2/SPUM/assets/25531159/7766b36f-e789-4b04-b92c-ed7eb234d56d)

9) Insert the C# code for character manipulation inside the Inspector of ‘UnitRoot’.
Drag and drop the script ‘move_test’ and add it.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/24518504-1435-4fe3-8138-4aa41728794c)

10) After you run the project, you can verify that movements and attacks work.
The SPUM character can be utilized in various ways by applying the above method.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/7a581a61-d8b5-4abf-b889-c896bb568024)


***


# Using sheet image

**1. What is the apply of Unity Project Atlas**

Characters created through SPUM can be extracted in Atlas and Gif formats through Export and added to My Project.
See Sheet image & Gif for the character Atlas extraction method.

**2. Applying Unity Project Atlas**

1) Inserts the character Atlas you created in the Unity Editor.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/a12f1298-8508-43ba-854f-186b98a726c3)

2) Change the required property values in the Inspector window of the Atlas you inserted.
Set the ‘Texture Type’ property value to Sprite (2D and UI).
Set the ‘Spring Mode’ property value to ‘Spring Mode’.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/ce5c603a-0a99-4cf7-8dda-8a39a284043b)

3) Click ‘Sprite Editor’ to enter.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/2fda43d3-f58b-4b20-9c6a-d33be64d9293)

4) If no changes have been made, the pop-up window below will be displayed.
Click Apply to apply.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/db20355a-c1d5-431e-82aa-cd1a3546ba44)

5) When the ‘Spring Editor’ window is launched, click the ‘Slice’ menu.
Then set the property value ‘Type’ to ‘Grid by Cell Count’.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/5ead2826-69e6-42d6-924f-51c62cd1561b)

6) Change the value of the ‘Type’ property and specify the ‘Column & Row’ value to 4 respectively.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/ec4b0473-74c6-4ecd-82c1-114bdc4f88a4)

7) Set the property value of ‘Pivot’ to ‘Custom’ to set the character’s reference point.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/86da56ae-9fd8-44ed-ba79-963df1bdf3b7)

8) Enter the appropriate number for ‘Custom Pivot’.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/2f6020b0-52ed-4b67-9ece-6f46499ea883)

9) Press the ‘Slice’ button to divide the image after all settings have been completed.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/5f3ac2db-5b7d-41d8-b64c-aaf098a8b248)

10) You can see that the images are divided by area.
You can adjust the Pivot position individually by selecting each area.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/77947cf1-0df0-4be7-b9b6-8d9d4ac55240)

11) See if Atlas is well divided, then click ‘Apply’ to save your changes.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/a6da5b68-bee0-4aa7-a3cc-cebb22434049)

12) Drag & Drop Atlas to be applied inside ‘Scene’ on Unity Editor.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/ddd411c6-67d4-4841-bdf7-a6359f98ccb1)

13) Set and save the file name.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/21a35274-0279-4439-b70d-01dd4df6e388)

14) You can look at the creation of an animation-related file.
You can then run the scene to verify that the animation is working.
You can apply this method to animate and utilize Atlas you want.

![image](https://github.com/soonsoon2/SPUM/assets/25531159/21461e39-4962-48c6-8981-e37f5be276d2)

***


