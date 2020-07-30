# Welcome to the helPES wiki!

### Usage:

helPES setup on Youtube:

[![helPES setup video](https://img.youtube.com/vi/1aa6YVsSKeM/0.jpg)](https://www.youtube.com/watch?v=1aa6YVsSKeM)

![helPES screenshot](https://github.com/MytkoEnko/helPES/blob/pes2020/img/screenshot.JPG)
1. Open helPES.exe make sure everything is "green" in **Checks section**:
    - **Settings are ready** - each time you run the program your PES settings file will be backed up and replaced by the one provided by this program. When you done with the usage of program - press "Revert" button to revert to your original settings file
    - **Game path** - it should automatically detect your PES2020.exe file, if it doesn't - please select manually using the button.
    - **Tesseract version** - it will check if tesseract executable is in PATH and print it's version. If it's not - please fix it first.
2. Configure **Settings**
    - **Send email** - if you select this and provide your email and sendgrid token - each time script completes it will send you an email with statistics, also when it fails - will take screenshot of game window, attach last 30 lines of detailed logs and send it to you. Use the **Test email** button to send yourself a test mail and make sure everything is working fine.
    - **Run on azure vm** - this only affects the way the machine is turned off after the program is failed/completed. If selected and all necessary information provided - instead of shutting down **deallcoate** call will be sent to Azure instance, so it will be correctly stopped and won't spend your funds.
    - **Use players of max cost** - is self explanatory, for any purpose only players of selected and below costs will be used.
    - **Skip scouts** - it will skip first n scouts when signing players. Use it if you have some 5-stars scouts you would like to keep.
    - **Shutdown** - when the program fails or completes it will shut down computer/VM with specified delay in minutes. To stop countdown or unset auto shutdown just deselect it at any time during program run.
3. Actions - there is several checkboxes for selection, when selected press **Perform** button to start performing selected actions:
    - **Convert all players (Team 1/2)** will convert all players from selected squad (except bench players)
    - **Pupulate team (1/2)** will select new players of max cost (see Settings) for the selected squads
    - **Sign scouts** if selected will be performed first, it will sign all scouts skipping first n (see Settings)
    - **Convert all** - alternative way to convert not needed players to EXP trainers, this will just go to your current squad, to reserves, filter all reserves players **by cost**, and will convert them one by one. There is a better "builtin" way to convert all at once via myClub Members menu, but there you can only filter by overall rating.
4. Modes - just select one of two **Standard/Limited** modes of SIM games, and let the program run it for you.
    - **Standard** will waste your scouts and players of max costs, will run specified nr of games or until is out of EXP or scout slots.
        - During "populating" squad it will try to use players on their natural position, so your chances to win or draw in a SIM game is higher.
    - **Limited** will just use the same squads and renew contracts.
    - In all cases program will use top two squads from "Squad list" and alternately play them (this is to keep teams stamina high and increase chances of higher rewards and EXP points gained by players what can make them more valuable EXP trainers later)
5. Running screen:
    - **Live stats**:
        - shows how many games played of scheduled (or max possible)
        - how many errors occurred
        - which team is playing now
        - how much contracts left for each team, for manager
        - how much "last seen" GP you have
        - program running status
    - **Controls**:
        - Abort - will start "aborting" the app, it might take few seconds up to a minute.
        - Graceful stop - it will finish the current game and stop.
        - Duplicating the "Power off" check from Settings, when countdown starts you can uncheck it to prevent shutdown.
        - Go back - only active when program is not running.
![helPES running screen](https://github.com/MytkoEnko/helPES/blob/pes2020/img/screenshot2.JPG)