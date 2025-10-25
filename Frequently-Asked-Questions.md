## Frequently Asked Questions

### If `nkas.exe` opens a blank white window or only shows an icon in the tray, read the Installation Guide first.

#### 1. Wrong archive downloaded — read the Installation Guide.
<img src="assets/question/q6.png" width="600">

#### 2. `deploy.yaml` misconfigured — see Installation Guide (Edit Configuration).
<img src="assets/question/q7.png" width="600">

#### 3. PC users: select `Windows` platform; emulator users: enter Serial.
<img src="assets/question/q1.png" width="600">

#### 4. Enable “Game Resolution Compatibility Mode” in settings.
<img src="assets/question/q2.png" width="600">

#### 5. Run NKAS as Administrator.
Access denied or “Start” button stuck.  
<img src="assets/question/q3.png" width="600">  
<img src="assets/question/q12.png" width="600">

#### 6. Provide correct launcher path.
<img src="assets/question/q4.png" width="600">

#### 7. Screen resolution not supported — see PC Guide.
<img src="assets/question/q5.png" width="600">

#### 8. Game/HDR/Color issues — see PC Guide for recommended settings.
<img src="assets/question/q8.png" width="600">

#### 9. Run `update.bat`. If successful, use the “full” release package.
<img src="assets/question/q9.png" width="600">

#### 10. Store purchase error — check item input.
<img src="assets/question/q10.png" width="600">

#### 11. Update button not working — delete `.git` and run `uoppdater.bat`.
<img src="assets/question/q11.png" width="600">

#### 12. Press Ctrl+R or restart `nkas.exe` / system.
<img src="assets/question/q13.png" width="600">
<img src="assets/question/q14.png" width="600">

#### 13. Launcher UI appears vertical — check “Game Client” option.
<img src="assets/question/q15.png" width="600">

#### 14. If logged in as Administrator, no need for admin mode.  
Otherwise, disable “Run as Admin” if the window closes instantly.

#### 15. Refer to **Installation Guide – Edit Installation Configuration** to modify `config/deploy.yaml`
<img src="assets/question/q16.png" width="600">

#### 16. Manually run `updater.bat` twice
If you see an error like **Unlink xxxxxx**  
<img src="assets/question/q18.png" width="600">  
or if **nkas.exe** disappears

#### 17. Reinstall **NKAS**
<img src="assets/question/q19.png" width="600">

#### 17. Manually run `updater.bat` or modify `PypiMirror` in `config/deploy.yaml` to `https://pypi.org/simple`
<img src="assets/question/q20.png" width="600">

---

### Old Version FAQ

#### Q0: Join QQ group 823265807 for feedback.

#### Q1: “Failed to load resource”
**A1**: Run `updater.bat` again or re-extract package.

#### Q2: Main window blank except top bar
**A2**: Missing dependencies — install via:  
`.	oolkit\python.exe -m pip install -r requirements.txt -i https://pypi.org/simple`

#### Q3: `updater.bat` closes instantly
**A3**: GitHub unreachable — set proxy in `deploy.yaml` or edit hosts.

#### Q4: Unable to consult NIKKEs
**A4**: Enable “Bloom” and “Color Grading”; ensure favorites exist.

#### Q5: Task clicks wrong positions
**A5**: Use `720x1280` portrait resolution.

#### Q6: Update page shows None — initialize Git by running `updater.bat`.

#### Q7: Stuck on updating — same cause as Q3.

#### Q8: `BaseError: ...apk not found`
**A8**: Use non-Google Play version (e.g., QooApp).

#### Q9: Store “Network Error”
**A9**: Log in to Google Play account.

#### Q10: Missing `ch_PP-OCRv4_det_infer.onnx`
**A10**: Copy from `bin/deploy/` to reported path.