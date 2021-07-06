## Installation Guide for Windows 10

1. Download and Install the latest version of Java

    <https://www.oracle.com/java/technologies/javase-downloads.html>

    ![1_Screenshot_Java_Download_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/1_Screenshot_Java_Download_Gimp.png)

    ![2_Screenshot_Java_Install_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/2_Screenshot_Java_Install_Gimp.png)

2. Download and Install Eclipse

    <https://www.eclipse.org/downloads/>

    ![3_Screenshot_Eclipse_Download_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/3_Screenshot_Eclipse_Download_Gimp.png)

    ![4_Screenshot_Eclipse_Java_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/4_Screenshot_Eclipse_Java_Gimp.png)

    point the Eclipse Installer to your Java Installation and proceed

    ![5_Screenshot_Eclipse_Install_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/5_Screenshot_Eclipse_Install_Gimp.png)

 3. Launch Eclipse

    if you like, change the workstation directory. Click 'Launch'

    ![6_Screenshot_Eclipse_Workspace_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/6_Screenshot_Eclipse_Workspace_Gimp.png)

    your Eclipse Home screen should look like this

    ![7_Screenshot_Eclipse_Home_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/7_Screenshot_Eclipse_Home_Gimp.png)

4. Clone jasima Git Repository

    before we clone the Git repository, we need to copy the link to the jasima repository

    ![8_Screenshot_Jasima_Download_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/8_Screenshot_Jasima_Download_Gimp.png)

    now open the Git perspective in the top right corner

    ![9_Screenshot_Eclipse_Perspective_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/9_Screenshot_Eclipse_Perspective_Gimp_1.png)

    once the Git perspective has been added, open the 'clone a Git respository' option on the left

    ![10_Screenshot_Eclipse_Git_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/10_Screenshot_Eclipse_Git_Gimp.png)

    Eclipse now automatically adds the Location from the clipboard. Click 'next'

    ![11_Screenshot_Eclipse_Repository_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/11_Screenshot_Eclipse_Repository_Gimp.png)

    nothing needs to be changed here. Click 'next'

    ![12_Screenshot_Eclipse_Branch_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/12_Screenshot_Eclipse_Branch_Gimp.png)

    if you like, change the 'Directory'. Change the 'Initial branch' from 'master' to 'develop'. Click 'Finish'

    ![13_Screenshot_Eclipse_Destination_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/13_Screenshot_Eclipse_Destination_Gimp.png)

    your Eclipse Home screen should now look like this

    ![14_Screenshot_Eclipse_Git_Home](https://github.com/KikiC99/movie/blob/main/Screenshots/14_Screenshot_Eclipse_Git_Home_Gimp.png)

5. Importing jasima Git Project

    open the drop-down menu 'File' on the top left and select 'Import...'

    ![15_Screenshot_Eclipse_Import](https://github.com/KikiC99/movie/blob/main/Screenshots/15_Screenshot_Eclipse_Import_Gimp.png)

    select 'Projects from Git' and click 'Next'

    ![16_Screenshot_Eclipse_Import_Git](https://github.com/KikiC99/movie/blob/main/Screenshots/16_Screenshot_Eclipse_Import_Git_Gimp.png)

    select 'Existing local repository' and click 'Next'

    ![17_Screenshot_Eclipse_Import_Source](https://github.com/KikiC99/movie/blob/main/Screenshots/17_Screenshot_Eclipse_Import_Source_Gimp.png)

    select 'jasima-simcore [develop]' and click 'Next'

    ![18_Screenshot_Eclipse_Import_Select](https://github.com/KikiC99/movie/blob/main/Screenshots/18_Screenshot_Eclipse_Import_Select_Gimp.png)

    nothing needs to be changed here. Click 'Next'

    ![19_Screenshot_Eclipse_Import_Wizard](https://github.com/KikiC99/movie/blob/main/Screenshots/19_Screenshot_Eclipse_Import_Wizard_Gimp.png)

    the 'jasima' folder should already be selected. Click 'finish'

    ![20_Screenshot_Eclipse_Import_Project](https://github.com/KikiC99/movie/blob/main/Screenshots/20_Screenshot_Eclipse_Import_Project_Gimp.png)

    your Eclipse Home screen should now look like this

    ![21_Screenshot_Eclipse_Jasima_Home](https://github.com/KikiC99/movie/blob/main/Screenshots/21_Screenshot_Eclipse_Jasima_Home_Gimp.png)

6. Starting a new Project

    open the drop-down menu on the top left and select 'Java Project'

    ![22_Screenshot_Eclipse_New_Project_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/22_Screenshot_Eclipse_New_Project_Gimp.png)

    name your new project, e.g. 'Test' and click 'Next'

    ![23_Screenshot_Eclipse_Project_Name_Gimp](https://github.com/KikiC99/movie/blob/main/Screenshots/23_Screenshot_Eclipse_Project_Name_Gimp.png)

    under 'Projects' select 'Classpath' and click 'Add' on the right. In the new window click on the box corresponding to 'jasima' and click 'OK'

    ![24_Screenshot_Eclipse_Project_Classpath](https://github.com/KikiC99/movie/blob/main/Screenshots/24_Screenshot_Eclipse_Project_Classpath_Gimp.png)

    your classpath should look like this. Finally click 'Finish' to create your new 'jasima' project

    ![25_Screenshot_Eclipse_Project_Finish](https://github.com/KikiC99/movie/blob/main/Screenshots/25_Screenshot_Eclipse_Project_Finish_Gimp.png)

    ![26_Screenshot_Eclipse_Project_Module](https://github.com/KikiC99/movie/blob/main/Screenshots/26_Screenshot_Eclipse_Project_Module_Gimp.png)

    your Eclipse Home screen should now look like this

    ![27_Screenshot_Eclipse_Project_Home](https://github.com/KikiC99/movie/blob/main/Screenshots/27_Screenshot_Eclipse_Project_Home_Gimp.png)

    open your new project on the left and right-click on 'src'. Under 'New' select 'Class'

    ![28_Screenshot_Eclipse_New_Class](https://github.com/KikiC99/movie/blob/main/Screenshots/28_Screenshot_Eclipse_New_Class_Gimp.png)

    once again name your class, e.g. 'Test' and click 'Finish' to create it

    ![29_Screenshot_Eclipse_Class_Name](https://github.com/KikiC99/movie/blob/main/Screenshots/29_Screenshot_Eclipse_Class_Name_Gimp.png)

    copy the following code into your new class:

        import jasima.shopSim.models.dynamicShop.DynamicShopExperiment;

        public class Test {

          public static void main(String[] args) {
            DynamicShopExperiment e = new DynamicShopExperiment();
            e.setNumMachines(1);

            e.runExperiment();
            e.printResults();
          }

        }

    your class should then look like this

    ![30_Screenshot_Eclipse_Class_Code](https://github.com/KikiC99/movie/blob/main/Screenshots/30_Screenshot_Eclipse_Class_Code_Gimp.png)

    finally right-click on the class and under 'Run As' select '1 Java Application'

    ![31_Screenshot_Eclipse_Class_Run](https://github.com/KikiC99/movie/blob/main/Screenshots/31_Screenshot_Eclipse_Class_Run_Gimp.png)

    ![32_Screenshot_Eclipse_Class_Save](https://github.com/KikiC99/movie/blob/main/Screenshots/32_Screenshot_Eclipse_Class_Save_Gimp.png)

    the results of the experiment will be displayed in the console

    ![33_Screenshot_Eclipse_Console](https://github.com/KikiC99/movie/blob/main/Screenshots/33_Screenshot_Eclipse_Console_Gimp.png)

    > Note: if Eclipse compains about the missing variable JAVA_HOME, add it to your Windows User variables, pointing to the java folder