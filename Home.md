# JoMBot Wiki
 
## Content list

- [Content list](#content-list)
- [Welcome](#welcome)
- [Introduction](introduction)
- [Tools and software](#tools-and-software)
    - [Tools and Software Overview](#tools-and-software-overview)
    - [Fusion 360 (Fusion)](#fusion-360-fusion)
    - [Licensing](#licensing)
    - [Markdown (MD)](#markdown-md)
    - [Bambu Studio](#bambu-studio)
    - [GitHub](#github)
    - [GitHub Desktop and GitKraken](#github-desktop-and-gitkraken)
    - [Visual Studio Code (VS Code)](#visual-studio-code-vs-code)
- [Tests](#tests)
    - [Stress test](#stress-test)
        - [About](#about)
        - [Report and process](#report-and-process)
        - [Result](#result)
        - [Conclusion](#conclusion)
    - [Bearings test](#bearings-test)
    - [Motor affix test](#motor-affix-test)
- [Experiences](#experiences)
    - [3D printing](#3d-printing)
        - [Stability Problem](#stability-problem)
        - [Base Deformation Problem](#base-deformation-problem)

## Welcome

Welcome to the JoMBot Project. In this Wiki you will find information about the project, why it exists, how it was done, by whom it was performed, difficulties and solutions from the project, tests conducted during the project and the after math for the project from the performers point of view. For more information about how to use the robot, check out the [README](https://github.com/marols27/JomBot/blob/main/README.md) file presented at the home page for the project or use the "[README](https://github.com/marols27/JomBot/blob/main/README.md)" link provided in this text.

[Back to the top](#jombot-wiki)

## Introduction

This is a project made to test a master's degree class. We are two students working on this project Jobjørn Røkenes Myren and Martin Repvik Olsbø for [Western Norway University of Applied Sciences (HVL)](https://www.hvl.no/). During the test, our main goal is to build a fully functional robot arm and program it to do a test run. During the project we will also look into different challenges and elements that would appear in such a project and write down our experiences to this wiki. So, this wiki will become more of a log of the entire project, its challenges, solutions and comments on what could be taught or done in a different way. During the project we will also be testing different elements of the projects such as 3D printed plastic strength and bearings prints and write down their processes, problems and results to this wiki page.

**Note:**

This project was conducted with the access to a lab and other collaborators which means that we got access to any kind of tools we might need, so if you want to try out such a project for yourself remember to check if you have the tools needed to conduct it or to compensate for it if you don't have the tools necessary.

[Back to the top](#jombot-wiki)

## Tools and software

During this project we used a lot of different tools, to make, record, edit, document and program everything. This is a list of most tools we used, some challenges and their solutions we ran into, how we learned to use those tools and maybe some comments on what would make it easier to learn to handle obstacles, use tools or anything regarding the listed elements.

### Tools and Software Overview

- [Fusion 360 (Fusion)](#fusion-360-fusion)
- [Licensing](#licensing)
- [Markdown (MD)](#markdown-md)
- [Bambu Studio](#bambu-studio)
- [GitHub](#github)
- [GitHub Desktop and GitKraken](#github-desktop-and-gitkraken)
- [Visual Studio Code (VS Code)](#visual-studio-code-vs-code)

### Fusion 360 (Fusion)

The Fusion software was easy to get started with. If you are a student, you can upload your students' proofs and get a free student access. The software itself is easy enough to learn as the AutoCAD site contains a 90-minute course with tutorial videos, readable step tutorials and even exercises that you can take to easier get into the Fusion software. You even get a final test at the end, so you are ready to do create any 3D models in Fusion.

Here is a link to the 90 min course: [https://www.autodesk.com/certification/learn/course/learn-fusion-360-in-90-minutes](https://www.autodesk.com/certification/learn/course/learn-fusion-360-in-90-minutes)

### Licensing

Licensing a project on GitHub is easy. On the creation of a new repository, you can easily add a license template of your needs. If you created your repository without the license file, you can still just create a new file on GitHub directly and add in the license pallet of your choice. If you have difficulties with picking the license, we found this webpage choosalicense.com that helps you choose between multiple licenses based on your needs as well as explain to you why it is a good idea to have a license included.

Here is a link to choosealicense.com: [https://choosealicense.com/](https://choosealicense.com/)

### Markdown (MD)

MD language was also pretty easy to get into. To write the pages we started fairly early to get into the MD language. Upp till now we haven't used many video tutorials. But a cheat sheet we found, a GitHub template we were provided with, and some Google or Stack Overflow. The cheat sheet contains a verry detailed list of syntaxes and how to use them and also links to more information on every specific topic if the cheat sheet was not clear enough.

Here is a link to the markdown cheat sheet: [https://www.markdownguide.org/cheat-sheet](https://www.markdownguide.org/cheat-sheet)

And one more useful link [https://docs.gitlab.com/ee/user/markdown.html](https://docs.gitlab.com/ee/user/markdown.html)

### Bambu Studio

### GitHub

### GitHub Desktop and GitKraken

### Visual Studio Code (VS Code)

[Back to the top](#jombot-wiki)

## Tests

During this project as with many others we conducted a few tests. These tests where all conducted out on theories or questions related to the project. This is a list of those tests and all of their documentation.

### Tests overview

- [Tests overview](#tests-overview)
- [Stress test](#stress-test)
    - [About](#about)
    - [Report and process](#report-and-process)
    - [Result](#result)
    - [Conclusion](#conclusion)

### Stress test

#### About

We asked ourselves what the best cross sections for this project would be in terms for arm strength of the robot. The reasons for these questions are the strength of different cross sections, and how to optimize the strength based on a limited amount of material. We had to optimize the material to be cost efficient, reliable and strong.

#### Report and process

To conduct the test, we printed 4 different prints from tree cross sections. The cross sections we tested were a H-beam, a Donut Square-beam and two Square-beams. The two square beams had one difference, where one among them were printed vertically and the other horizontally. We also conducted the test twice on the H-beam as it has different results based on its rotations. So, we tested the H-beam standing up and lying down. In one of the two ends of the beams, we also put or drilled in wholes, with an equal distance from the end to easier tie weight to the beams. The cross sections where limited to 1 cm^2^ and the length of each beam where set to 173 mm. When planning the test, we were originally going for 15 cm but changed it to 20 cm. The 20 cm prints failed at 173 mm during the print as they tipped over. However, we decided that the quality of the 173 mm long prints was good enough lengthwise to use and printed the rest accordingly. The center of the holes drilled where positioned at the center of the beams, 17 mm from one of the ends.

<img src="https://github.com/marols27/JomBot/blob/main/images/Cross_Sections.png" width="50%" height="50%">

*Image of the different beams and where the holes were drilled.*

During the printing of the beams, we encountered a couple of problems.

1. [Stability Problem](#stability-problem)
2. [Base Deformation Problem](#base-deformation-problem)

More on the problems listed, you will find under the [3D printing](#3d-printing) header in the [Experiences](#experiences) section.

The test itself consisted of a bottle of water weighing about 616 grams, the beams, a flexible ruler, string and some clamps. To document the project, we used a camera with stand to take images, and we used a table to conduct the project on.
The ruler was clamped down to the table with one of the arms, while the rest of it the arms sticking out of the table edge. We then used another clamp to clamp together all the arms of the ruler so we could use the ruler to visualize distances. Next up we used another clamp to clamp down one end of the beam to be tested and tied the bottle of water to the other end using the drilled whole.

<img src="https://github.com/marols27/JomBot/blob/main/images/Settup%20Image.jpg" width="50%" height="50%">

*Image of the settup we used to test each beam.*

#### Results

In the following table, you see the description of what we were testing, an image of the beam without the load and an image of the beam with the load.

| Cross Section Name | Beam Without Load | Beam With Load |
| --- | --- | --- |
| H Beam Lying Down | <img src="https://github.com/marols27/JomBot/blob/main/images/A%20H%20Beam%20Lying.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/A%20H%20Beam%20Lying%20Loaded.JPG"> |
| H Beam Standing Up | <img src="https://github.com/marols27/JomBot/blob/main/images/B%20H%20Beam%20Standing.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/B%20H%20Beam%20Standing%20Loaded.JPG"> |
| Square Beam Laying Down Print | <img src="https://github.com/marols27/JomBot/blob/main/images/C%20Square%20Beam%20Laying%20Down%20Print.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/C%20Square%20Laying%20Down%20Print%20Loaded.JPG"> |
| Square Beam Standing Up Print | <img src="https://github.com/marols27/JomBot/blob/main/images/D%20Square%20Beam%20Standing%20Up%20Print.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/D%20Square%20Beam%20Standing%20Up%20Print%20Loaded.JPG"> |
| Square Donut Beam | <img src="https://github.com/marols27/JomBot/blob/main/images/E%20Square%20Donut%20Beam.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/E%20Square%20Donut%20Beam%20Loaded.JPG"> |

The Square Beam Laying Down Print where already slightly bent before applying the load. But if we compare the difference in bends between the Laying Down and Standing Up Squares, there is a slight difference between the two. Where the standing up print is slightly more bent than the laying down one.
Then when we compare the vertically printed beams, we clearly see that the beam with the biggest bend change is the normal square one. Then ranging from the biggest bend difference to the smallest:
#2 Standing H, #3 Donut Square and #4 Lying Down H.

Here is a table of ranges excluding the horizontally printed square beam print ranged by the strongest:
| Position | Beam Name |
| --- | --- |
| #1 | Lying Down H |
| #2 | Donut Square |
| #3 | Standing H |
| #4 | Vertical Printed Square |

The horizontally printed square was not included as the difference can be applied to the other cross sections Aswell.

#### Conclusion

Based on the different test results we found that the Laying Down H Beam was the strongest cross section. To make it even stronger you could print it horizontally. Also, during this test we used no kind of optimization formulars to find the best dimensions for each cross section, we only made sure that the area of the cross section was 1 cm^2^. So, if you would make the beams even stronger you could find out the optimal thicknesses for the Square Donut Beam and the H Beam as these can also have great effect on the result.

[Back to the top](#jombot-wiki)

### Bearings test

For a robot arm such as this we needed bearings to rotate the robots' joints. For now, we looked into some premade bearings and edited them to suit our needs.
We found the bearings we needed at this [Autodesk Instructables](https://www.instructables.com/Create-a-Parametric-3d-printable-Slew-Bearing-With/) page, which contained 2 versions of the files. We chose the newest one as it was more reliable than the older one. We modified it to fit another set of bolts on the inner wall, resized the 3D model and printed a test file. 
After the print, the assembling process was easy. The only challenge was to correctly place each bearing cylinder as they were small and had alternating rotation.
Here is the finished assembly:

<img src="https://github.com/marols27/JomBot/blob/main/images/TestBearings.jpg" width="50%" height="50%">

The printed bearing seemed to be nice at first glance. The edges are a little rough and it did have some resistance when turning but nothing that we thought would cause any major issues. The inner circle was not perfectly ridged, as it had a movement margin close to 1 mm. Which meant that the print was going to have some margin of inaccuracy. We thought that there where ways to stabilize the robot by using some kind of support, base or another set of bearings.

[Back to the top](#jombot-wiki)

### Motor affix test

In order to securely mount the motor, we identified the need for an affix that could be attached to the socket. To address this requirement, we opted to develop our own solution utilizing Fusion360, a design software.

During the initial test, it became evident that we had misjudged the positioning of the screw holes by a significant margin. Additionally, the affix shell proved to be too thin and lacked the necessary sturdiness. In response to these challenges, we took corrective measures by reassessing the screw hole positions and increasing the thickness of the shell from 1mm to 2mm.

Subsequently, the second test yielded improved results, although the screw holes were still slightly misaligned and too small.

In the third test, we succeeded in connecting the engine using two screws, but the remaining two screws were approximately 0.5mm off, rendering it impossible to securely fasten them.

Finally, in the fourth and final test, we achieved the desired outcome, as all four screws aligned properly with the design, firmly affixing the motor with minimal movement.

[Back to the top](#jombot-wiki)

## Experiences

During the project we had our fear share errors and solutions, and this part lists the problems we encountered as well as how we solved them.

### 3D printing

#### Stability Problem

The Stability Problem had to do with tall and thin objects. As the printing was done, the printer was shaking a lot. The printer was set on a table which amplified the shaking and resulted in the prints tipping over. To solve the problem, we decreased the acceleration of the print in the slicer software. We also made use of the slicer software's Raft function to make the print more stable. If you ever are going to print such prints, check the slicer software for the Raft function as well as the ability to decrease the acceleration.

[Back to the top](#jombot-wiki)

#### Base Deformation Problem

The Deformation Problem had to width the base of a print. When the area in contact with the print bed was too big, the print warped or shrank because of the temperature change in the plastic. On smaller prints this doesn't affect the print that much but the bigger the print base the worse it gets. For this problem we did not try much to solve as it got better for every print. But some things that we suspected to help, was the raft function in the slicer, slowing down the printing speed or increasing the duration of the printing process.

[Back to the top](#jombot-wiki)



<canvas tabindex="0" data-viewer-canvas="true" width="1097" height="865" style="width: 878px; height: 692px; cursor: url(&quot;data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAMAAADXqc3KAAAAt1BMVEUAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD///8AAAAzMzP6+vri4uISEhKKioqtra2dnZ2EhIR9fX10dHRkZGQdHR3t7e3Hx8e5ubm1tbWoqKhWVlZKSko4ODgICAjv7+/o6OjMzMyxsbFOTk4pKSkXFxcEBAT29vbW1tZ6enpISEgLCwvhzeX+AAAAGXRSTlMANRO0nHRJHfnskIxQRKh89syDVwTWZjEJxPFEswAAAOFJREFUKM+1j+lygkAQhIflEAJe0Rw9u4CCeKKoSTTX+z9XoMJWWeX+ssrvZ3f19DQ5zOw/0DUMQPlmQ72bE2adBp8/Rp3CQUi3ILx+bxj4fjDs9T1Bmo6bbPPN8aDU4bjJt4nb+de789kSFyxn826jW3ICLNZZKU8nWWbrBTCRVm04U8TpjquRFf1Go0d7l8aYOrUR7FGEFr1S9LGymwthgX2gE/Kl0cHPOtF2xOWZ5QpIC93RflW4InkDoPRXesd5LJIMQPzV7tCMa7f6BvhJL79AVDmYTNQ1NhnxbI/uwB8H5Bjd4zQPBAAAAABJRU5ErkJggg==&quot;), auto;">TEST</canvas>
