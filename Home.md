# JoMBot Wiki

### Content list

- [Content list](#content-list)
- [Welcome](#welcome)
- [Introduction](introduction)
- [Software and computing tools](#software-and-computing-tools)
    - [Tools and Software Overview](#tools-and-software-overview)
    - [Fusion 360 (Fusion)](#fusion-360)
    - [Licensing](#licensing)
    - [Markdown (MD)](#markdown-md)
    - [Bambu Studio](#bambu-studio)
    - [GitHub](#github)
    - [GitHub Desktop and GitKraken](#github-desktop-and-gitkraken)
    - [Visual Studio Code (VS Code)](#visual-studio-code-vs-code)
- [Tests](#tests)
    - [Stress test](#stress-test)
- [Experiences](#experiences)
    - [3D printing](#3d-printing)
        - [Stability Problem](#stability-problem)
        - [Base Deformation Problem](#base-deformation-problem)

### Welcome

Welcome to the JoMBot Project. In this Wiki you will find information about the project, why it exists, how it was done, by whom it was performed, difficulties and solutions from the project, tests conducted during the project and the after math for the project from the performers point of view. For more information about how to use the robot, check out the [README](https://github.com/marols27/JomBot/blob/main/README.md) file presented at the home page for the project or use the "[README](https://github.com/marols27/JomBot/blob/main/README.md)" link provided in this text.

[Back to the top](#jombot-wiki)

### Introduction

This is a project made to test a master's degree class. We are two students working on this project Jobjørn Røkenes Myren and Martin Repvik Olsbø for [Western Norway University of Applied Sciences (HVL)](https://www.hvl.no/). During the test, our main goal is to build a fully functional robot arm and program it to do a test run. During the project we will also look into different challenges and elements that would appear in such a project and write down our experiences to this wiki. So, this wiki will become more of a log of the entire project, its challenges, solutions and comments on what could be taught or done in a different way. During the project we will also be testing different elements of the projects such as 3D printed plastic strength and bearings prints and write down their processes, problems and results to this wiki page.

**Note:**

This project was conducted with the access to a lab and other collaborators which means that we got access to any kind of tools we might need, so if you want to try out such a project for yourself remember to check if you have the tools needed to conduct it or to compensate for it if you don't have the tools necessary.

[Back to the top](#jombot-wiki)

### Tools and software

During this project we used a lot of different tools, to make, record, edit, document and program everything. This is a list of most tools we used, some challenges and their solutions we ran into, how we learned to use those tools and maybe some comments on what would make it easier to learn to handle obstacles, use tools or anything regarding the listed elements.

#### Tools and Software Overview

- [Fusion 360 (Fusion)](#fusion-360-fusion)
- [Licensing](#licensing)
- [Markdown (MD)](#markdown-md)
- [Bambu Studio](#bambu-studio)
- [GitHub](#github)
- [GitHub Desktop and GitKraken](#github-desktop-and-gitkraken)
- [Visual Studio Code (VS Code)](#visual-studio-code-vs-code)

#### Fusion 360 (Fusion)

The Fusion software was easy to get started with. If you are a student, you can upload your students' proofs and get a free student access. The software itself is easy enough to learn as the AutoCAD site contains a 90-minute course with tutorial videos, readable step tutorials and even exercises that you can take to easier get into the Fusion software. You even get a final test at the end, so you are ready to do create any 3D models in Fusion.

Here is a link to the 90 min course: [https://www.autodesk.com/certification/learn/course/learn-fusion-360-in-90-minutes](https://www.autodesk.com/certification/learn/course/learn-fusion-360-in-90-minutes)

#### Licensing

Licensing a project on GitHub is easy. On the creation of a new repository, you can easily add a license template of your needs. If you created your repository without the license file, you can still just create a new file on GitHub directly and add in the license pallet of your choice. If you have difficulties with picking the license, we found this webpage choosalicense.com that helps you choose between multiple licenses based on your needs as well as explain to you why it is a good idea to have a license included.

Here is a link to choosealicense.com: [https://choosealicense.com/](https://choosealicense.com/)

#### Markdown (MD)

MD language was also pretty easy to get into. To write the pages we started fairly early to get into the MD language. Upp till now we haven't used many video tutorials. But a cheat sheet we found, a GitHub template we were provided with, and some Google or Stack Overflow. The cheat sheet contains a verry detailed list of syntaxes and how to use them and also links to more information on every specific topic if the cheat sheet was not clear enough.

Here is a link to the markdown cheat sheet: [https://www.markdownguide.org/cheat-sheet](https://www.markdownguide.org/cheat-sheet)

And one more useful link [https://docs.gitlab.com/ee/user/markdown.html](https://docs.gitlab.com/ee/user/markdown.html)

#### Bambu Studio

#### GitHub

#### GitHub Desktop and GitKraken

#### Visual Studio Code (VS Code)

[Back to the top](#jombot-wiki)

### Tests

During this project as with many others we conducted a few tests. These tests where all conducted out on theories or questions related to the project. This is a list of those tests and all of their documentation.

#### Tests overview

- [Tests overview](#tests-overview)
- [Stress test](#stress-test)
    - [About](#about)
    - [Report and process](#report-and-process)
    - [Result](#result)

#### Stress test

##### About

We asked ourselves what the best cross sections for this project would be in terms for arm strength of the robot. The reasons for these questions are the strength of different cross sections, and how to optimize the strength based on a limited amount of material. We had to optimize the material to be cost efficient, reliable and strong.

##### Report and process

To conduct the test, we printed 4 different prints from tree cross sections. The cross sections we tested were a H-beam, a Donut Square-beam and two Square-beams. The two square beams had one difference, where one among them were printed vertically and the other horizontally. We also conducted the test twice on the H-beam as it has different results based on its rotations. So, we tested the H-beam standing up and lying down. In one of the two ends of the beams, we also put or drilled in wholes, with an equal distance from the end to easier tie weight to the beams. The cross sections where limited to 1 cm^2^ and the length of each beam where set to 173 mm. When planning the test, we were originally going for 15 cm but changed it to 20 cm. The 20 cm prints failed at 173 mm during the print as they tipped over. However, we decided that the quality of the 173 mm long prints was good enough lengthwise to use and printed the rest accordingly. The center of the holes drilled where positioned at the center of the beams, 17 mm from one of the ends.

<img src="https://github.com/marols27/JomBot/blob/main/images/Cross_Sections.png" width="50%" height="50%">
*Image of the different beams and where the holes were drilled.*

During the printing of the beams, we encountered a couple of problems.

1. [Stability Problem](#stability-problem)
2. [Base Deformation Problem](#base-deformation-problem)

More on the problems listed, you will find under the [3D printing](#3d-printing) header in the [Experiences](#experiences) section.

Finally! The test itself consisted of a bottle of water weighing about 616 grams, the printed beams, flexible ruler, string and couple of clamps. I also used a camera with stand to take consistent poisoned pictures.
The ruler was clamped on a table edge with most of its ruler arms hanging out of the edge of the table. I clamped the arms together using another clamp. and directly next to the ruler I now put the beams for testing, using a 3rd clamp to hold it in position. I used the rulers' marks to have somewhat of a consistent distance between the clamped down edge of the beams and the table edge. The beams had holes drilled in the end hanging out in the air from the table, these were used to tie the string and the bottle to the beams.

The setup:

<img src="https://github.com/marols27/JomBot/blob/main/images/Settup%20Image.jpg" width="50%" height="50%">

Here are the images from the test in a descriptive table:


| Cross Section Name | Beam Without Load | Beam With Load |
| --- | --- | --- |
| H Beam Lying Down | <img src="https://github.com/marols27/JomBot/blob/main/images/A%20H%20Beam%20Lying.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/A%20H%20Beam%20Lying%20Loaded.JPG"> |
| H Beam Standing Up | <img src="https://github.com/marols27/JomBot/blob/main/images/B%20H%20Beam%20Standing.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/B%20H%20Beam%20Standing%20Loaded.JPG"> |
| Square Beam Laying Down Print | <img src="https://github.com/marols27/JomBot/blob/main/images/C%20Square%20Beam%20Laying%20Down%20Print.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/C%20Square%20Laying%20Down%20Print%20Loaded.JPG"> |
| Square Beam Standing Up Print | <img src="https://github.com/marols27/JomBot/blob/main/images/D%20Square%20Beam%20Standing%20Up%20Print.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/D%20Square%20Beam%20Standing%20Up%20Print%20Loaded.JPG"> |
| Square Donut Beam | <img src="https://github.com/marols27/JomBot/blob/main/images/E%20Square%20Donut%20Beam.JPG" width="97%" height="97%"> | <img src="https://github.com/marols27/JomBot/blob/main/images/E%20Square%20Donut%20Beam%20Loaded.JPG"> |

**Note:**

There were two different Square Beam prints, one printed while standing up and the other one lying down. The rest of the prints were printed standing up. However, the H beam was tested in two directions as the cross section had 2 different rotations that could be tested. The laying down print had some errors due to the shrinking during the print and the images where retaken with the setup re assembled with a slightly new camera position.
Also, the H beam and the square donut beam where failure prints that tipped over during printing. I decided to use them still as they seemed to be good enough to use. I measured the other prints from the lengths of the failed first 2 beams and printed them with the same length. I manually drilled the holes in the H and Square Donut beams, but the other ones were printed with holes successfully. The wholes are centered on every beam cross section, and I positioned the center of the wholes 17 mm away from the beams far edge.


**Analysis of images:**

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

**Conclusion:**

Based on the different test results we found that the Laying Down H Beam was the strongest cross section. To make it even stronger you could print it horizontally. Also, during this test we used no kind of optimization formulars to find the best dimensions for each cross section, we only made sure that the area of the cross section was 1 cm^2^. So, if you would make the beams even stronger you could find out the optimal thicknesses for the Square Donut Beam and the H Beam as these can also have great effect on the result.

[Back to the top](#jombot-wiki)

#### Bearings test

For a robot arm such as this we need bearings to rotate the robots' joints, for now we are looking into some bearings premade, and edited them to suit our needs.
The bearings we used can be found at the [Autodesk Instructables (direct link)](https://www.instructables.com/Create-a-Parametric-3d-printable-Slew-Bearing-With/) web page, which contains 2 versions of the files. We chose the newest one as it was more reliable than the older one. We modified it to fit another set of bolts on the inner wall, resized the 3D model and printed a test file. 
After the print, the assembling process was easy. The only challenge was to correctly place each bearing cylinder as they were small and had a required rotation.
Here is the finished assembly:

<img src="https://github.com/marols27/JomBot/blob/main/images/TestBearings.jpg" width="50%" height="50%">

The printed bearing seems to be nice at first glance. The edges are a little rough and it does have some resistance when turning but nothing that will cause any major problem. The inner circle has a movement margin on less than 1 mm. Which means that the print is quite stable but not perfectly stable. It might have a great impact on the precision of the robot, but it might be able to stabilize the robot by using some kind of support, ore another set of bearings. **We shall evaluate the problem and make a plan if necessary to solve the problem.**

### Experiences

During the project we had our fear share errors and solutions, and this part lists the problems we encountered as well as how we solved them.

#### 3D printing

##### Stability Problem

The Stability Problem had to do with tall and thin objects. As the printing is done, the printer is shaking. While the printer is sat on a table the shaking is amplified and the results can cause the print itself to tip over. To solve this problem, we decreased the printing acceleration in the advanced settings to decrease the shaking and used the raft function in the Bambu Studio slicer to stabilize the print. If you ever print a tall slim print, try to decrease the print speed and acceleration as well as reinforcing the base of the print as we did. In this case we could just use the raft function in Bambu Studio, but most slicers come with this function or setting.

##### Base Deformation Problem
