## System Configuration Notes

Here it is described how to set up the system the first time you run MaRGE.
For the moment, this new tool is only available in the GUI branch, and it will be released soon to the master branch.
It is assumed that the red pitayas are properly configured following this ![link](https://github.com/josalggui/MaRGE/wiki/Setting-up-Red-Pitaya)

The first time you open MaRGe, the new session window is shown:

![Session_01](images/session_01.png)

The new session window has three widgets.
1. **Scanner checks**: where the user can see if there are missing configuration files
2. **Information area**: where information is shown in real-time
3. **Session tabs**: where the user can select and configure the session

If it is the first time you run this new version, you will note three points:
1. There are ERRORs in the information area.
2. Scanner checks are not checked.
3. Run Main Gui buttons are disabled.

Those three points are related to the same issue: the configuration files are missing.
So in this tutorial you will now how to se tup the configuration files.

### Setting up the configuration files
There is a total of eight elements that the user needs to configure the first time it runs MaRGE:
1. Projects
2. Study cases
3. Gradient hardware
4. MaRCoS
5. RFs
6. Red pitayas IPs
7. RF coils
8. Others

#### Projects and Study cases
To set up a project/study, you can click on the Project/Study box.
The box will be empty, but you can add a new project to MaRGE by clicking on Add/Delete.
A pop-up window will allow you to type the project/study name.
If you type the name of an already existing project/study, you will delete it.

![Session_02](images/session_02.png)

Once the project and the study are added, if you click on the `update scanner hardware` button in the session toolbar, the Projects and Study cases
checks should be checked.

![Session_03](images/session_03.png)

#### Console and Red Pitayas
To configure the console and the red pitayas, go to the Console tab.

![Session_04](images/session_04.png)

In this tab, the user can configure MaRCoS. Notes:
1. Red Pitaya model must be `rp-122` or `rp-125`
2. Gradient board model must be `gpa-fhdo` or `ocra1`

To add the IP of your red pitaya (configured with static IP), just tipe the ip in the `ip` box and click `Add` button.
A new red pitaya willa appear in the console tab. You can add as many red pitayas as required (for MIMO purposes).

Once you have your console window properly configured, click on `Save` and then `update` the hardware.
Now MaRCoS and RP IPs should be checked.

![Session_05](images/session_05.png)
