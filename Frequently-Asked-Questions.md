## Frequently Asked Questions

### If `nkas.exe` opens a blank white window or only shows an icon in the system tray, please read the Installation Guide first.

#### 1. Wrong archive downloaded — please read the Installation Guide.
<img src="assets/question/q6.png" width="600">

#### 2. `config/deploy.yaml` misconfigured or not edited — please carefully read the Installation Guide – Edit Installation Configuration.
<img src="assets/question/q7.png" width="600">  
<img src="assets/question/q17.png" width="600">  
<img src="assets/question/q27.png" width="600">  

#### 3. For PC users, manually select the client platform as `Windows`. For emulator users, please fill in the Serial.
<img src="assets/question/q1.png" width="600">

#### 4. On PC, enable `Game Resolution Compatibility Mode` in the settings, and disable Compatibility Mode in the game's shortcut properties.
<img src="assets/question/q2.png" width="600">
<img src="assets/question/q26.png" width="600">

#### 5. NKAS must be run as Administrator.
If you see “Access Denied”  
<img src="assets/question/q3.png" width="600">  
Or if the launcher’s “Start” button is stuck  
<img src="assets/question/q12.png" width="600">

#### 6. Provide the correct launcher path.
<img src="assets/question/q4.png" width="600">

#### 7. Screen resolution not supported — see the PC Usage Guide for solutions.
<img src="assets/question/q5.png" width="600">  
<img src="assets/question/q25.png" width="600">

#### 8. Game settings not adjusted, Auto HDR disabled, or color issues caused by software. Refer to PC Usage Guide – Recommended Game Settings.
<img src="assets/question/q8.png" width="600">

#### 9. Run `update.bat` again. If no errors occur, use the release package ending with **full**.
<img src="assets/question/q9.png" width="600">

#### 10. Store purchase error — check if the item name is entered correctly.
<img src="assets/question/q10.png" width="600">

#### 11. Update button not working or update page looks like below — try deleting the `.git` folder and running `uoppdater.bat`.
<img src="assets/question/q11.png" width="600">

#### 12. Press Ctrl+R to refresh, reopen `nkas.exe`, reinstall NKAS, or restart the computer.
<img src="assets/question/q13.png" width="600">  
<img src="assets/question/q14.png" width="600">

#### 13. Launcher UI appears vertical — read the small text under the **Game Client** option carefully.
<img src="assets/question/q15.png" width="600">

#### 14. If your system user is Administrator, you don’t need to check “Run as Administrator”.  
If the window flashes and closes instantly when “Run as Administrator” is enabled, but opens normally when unchecked, it may be because the extraction path is on the C drive.  
(No image)

#### 15. Refer to **Installation Guide – Edit Installation Configuration** to modify `config/deploy.yaml`.
<img src="assets/question/q16.png" width="600">

#### 16. Manually run `updater.bat` twice.
If you see an **Unlink xxxxxx** error  
<img src="assets/question/q18.png" width="600">  
or if `nkas.exe` disappears.

#### 17. Reinstall **NKAS**.
<img src="assets/question/q19.png" width="600">

#### 17. Manually run `updater.bat` or modify `PypiMirror` in `config/deploy.yaml` to `https://pypi.org/simple`.
<img src="assets/question/q20.png" width="600">

#### 18. Incorrect launcher path, game path, window process, or title.
<img src="assets/question/q21.png" width="600">  
<img src="assets/question/q22.png" width="600">  
<img src="assets/question/q23.png" width="600">

#### 19. May be caused by an accelerator (network booster).
<img src="assets/question/q24.png" width="600">

#### 20. Open `\toolkit\Git\git-bash.exe` under the script path and execute the command in the second red box.
<img src="assets/question/q28.png" width="600">

---

### Old Version FAQ
#### Q0: Join QQ group 823265807 for feedback if you encounter other issues.

#### Q1: “Failed to load resource” when running NikkeAutoScript.exe
**A1**: This may be due to an incomplete update when running `updater.bat`. Try re-extracting the package and run `updater.bat` again.

#### Q2: The main window is blank except for the top bar.
**A2**: Some dependencies may be missing. You can manually install them via CMD:  
`.\toolkit\python.exe -m pip install -r requirements.txt -i https://pypi.org/simple`

#### Q3: `updater.bat` closes instantly.
**A3**: This happens when GitHub is unreachable. You can set a proxy in the `GitProxy` field in `config/deploy.yaml` or modify your hosts file.

#### Q4: Unable to consult any NIKKE in Consultation Tasks.
**A4**: Check the NIKKE graphics settings. Ensure both “Bloom Effect” and “Color Grading” are enabled, and that you have favorited the NIKKE you want to consult.

#### Q5: Task clicks in the wrong position.
**A5**: This happens if the emulator’s resolution is `1280x720` but runs NIKKE in portrait mode. Set it to `720x1280` and try again.

#### Q6: Update page shows “None”.
**A6**: Git not initialized — run `updater.bat`.

#### Q7: Stuck on updating screen.
**A7**: Same cause as Q3.

#### Q8: `BaseError: ...apk not found` during scheduler execution.
**A8**: This occurs if NIKKE was downloaded from Google Play. Uninstall it and reinstall from QooApp.

#### Q9: “Network Error – Failed to load store checkout info” when entering the shop.
**A9**: Likely caused by a missing Google Play login on the emulator. Log in to your account and try again.

#### Q10: `FileNotFoundError: ...\ch_PP-OCRv4_det_infer.onnx does not exist.`
**A10**: Copy `bin\deploy\ch_PP-OCRv4_det_infer.onnx` to the reported path.
