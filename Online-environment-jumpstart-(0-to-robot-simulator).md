1. Go to the login page (https://frc1757.gelsomini.org)
   ![login_page](https://github.com/caloisio/mentorbot/wiki/media/login_page.png)
1. Enter your credentials (if you don't have a username/password, ask for them in the programming group on the 1757 Discord)
   ![desktop](https://github.com/caloisio/mentorbot/wiki/media/desktop.png)
1. Start Visual Studio Code (VS Code)
   ```Activities -> Type "code"```
   ![launch_code](https://github.com/caloisio/mentorbot/wiki/media/launch_code.png)
   * First-launch steps:
     1. Click ```Mark  Done```
        ![code_welcome](https://github.com/caloisio/mentorbot/wiki/media/code_welcome.png)
     1. Go to settings ```Menubar -> File -> Preferences -> Settings```
     1. Disable trust
     1. Restart
        ![disable_trust](https://github.com/caloisio/mentorbot/wiki/media/disable_trust.png)
1. Open a new terminal ```Menubar -> Terminal -> New Terminal```
   ![new_terminal](https://github.com/caloisio/mentorbot/wiki/media/new_terminal.png)
1. Clone the mentorbot repository (aka download from Github using Git)
   ```bash
   git clone https://github.com/caloisio/mentorbot.git
   ```
   ![git_clone](https://github.com/caloisio/mentorbot/wiki/media/git_clone.png)
1. Enter the mentorbot directory
   ```bash
   cd mentorbot
   ```
   ![cd_mentorbot](https://github.com/caloisio/mentorbot/wiki/media/cd_mentorbot.png)
1. Create a new python virtual environment (so that you don't conflict with the system-level python environment)
   ```bash
   python3 -m venv .venv
   ```
   ![create_venv](https://github.com/caloisio/mentorbot/wiki/media/create_venv.png)
1. Activate the python virtual environment (venv)
   ```bash
   source .venv/bin/activate
   ```
   ![activate_venv](https://github.com/caloisio/mentorbot/wiki/media/activate_venv.png)
1. Upgrade pip (the tool for downloading & installing python libraries)
   ```bash
   pip install --upgrade pip
   ```
   ![upgrade_pip](https://github.com/caloisio/mentorbot/wiki/media/upgrade_pip.png)
1. Download wheel (a library used for speeding up the installation of many python libraries)
   ```bash
   pip install wheel
   ```
   ![install_wheel](https://github.com/caloisio/mentorbot/wiki/media/install_wheel.png)
1. Download robotpy
   ```bash
   pip install robotpy[all]
   ```
   ![install_robotpy](https://github.com/caloisio/mentorbot/wiki/media/install_robotpy.png)
1. Run the simulator
   ```bash
   python robot.py sim
   ```
   ![launch_robotpy](https://github.com/caloisio/mentorbot/wiki/media/launch_robotpy.png)
1. Select the keyboard controller
   * Click and drag the `16: Keyboard 0` element to the `Joystick[0]` unassigned slot
     ![select_keyboard](https://github.com/caloisio/mentorbot/wiki/media/select_keyboard.png)
1. Edit the keyboard controls
   1. ```Right click on Keyboard 0 -> Keyboard 0 settings```
   1. Add 2 axes (`+` button next to `Count`)
   1. `Axis 3`:
      * Increase: `k`
      * Decrease: `i`
   1. `Axis 4`:
      * Increase: `l`
      * Decrease: `j`

   ![edit_keyboard](https://github.com/caloisio/mentorbot/wiki/media/edit_keyboard.png)
1. Show the field
   ```Menubar -> NetworkTables -> SmartDashboard -> Field```
   ![show_field](https://github.com/caloisio/mentorbot/wiki/media/show_field.png)
1. Put the robot into teleoperated (teleop) mode (human driver)
   ```Robot State -> Teleoperated```
   ![teleop](https://github.com/caloisio/mentorbot/wiki/media/teleop.png)
1. Show the autonomous mode chooser
   ```Menubar -> NetworkTables -> SmartDashboard -> Autonomous```
1. Put the robot into autonomous (auto) mode (computer driver)
   ```Robot State -> Autonomous```
   ![auto](https://github.com/caloisio/mentorbot/wiki/media/auto.png)
1. Exit the simulator (close window with the `X` button)
1. Open the repository folder in VS Code
   ```Menubar -> File -> Open Folder```
1. Make a change
   1. Open constants.py
      ![constants](https://github.com/caloisio/mentorbot/wiki/media/constants.png)
   1. Find kAutoSidewaysDistance (`ctrl-F`)
   1. Change value to 96 (inches)
      ![sideways_distance](https://github.com/caloisio/mentorbot/wiki/media/sideways_distance.png)
   1. Save the file (`ctrl-S`)
1. Open the terminal again
   * Make sure the venv is activated
     ![new_terminal2](https://github.com/caloisio/mentorbot/wiki/media/new_terminal2.png)
1. Run the simulator again and observe result of the change
1. Logout
   ![logout](https://github.com/caloisio/mentorbot/wiki/media/logout.png)