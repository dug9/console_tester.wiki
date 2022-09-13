side-by-side visual regression tester for desktop graphics programs

program requirements: 
1. must take test file path on command line
2. and a --geometry 800x800+800+0 or equivalent commandline option to set window size and screen position
3. currently windows 10/11

Setup:
put paths to 2 or more exe versions in version_list.txt
put paths to one or more test_list.txt in test_suite.txt
- version_list.txt and test_suite.txt are in folder with console_tester.exe
list scene files in test_list.txt in folder where scene files are

running console_tester:
after starting, adjust size position of console window so minimum height at bottom of screen
answer question prompts:
enter integer index to exe for left and right
enter integer index of test suite to run
Will pass test file path to both left and right exe, wait a few seconds for keyboard scoring or control key by human operator, then kill both programs and repeat with next test scene file.

keyboard scoring - any CAPS key, suggestions: D for difference, A for one side aborts B for blackscreen
-- no keyboard hit by convention means two program versions look the same, no bug to investigate

keyboard control - a few lower case keys, see code for latest: ESC to exit early, p for pause/resume toggle, n next (early advance), b back, f faster, s slower, w wait - give up keyboard/mouse capture to other programs

when program ends, it shows scoring on screen and in test_report.txt. Programmer then manually runs and investigates difference / problem / bug.

Screenshot:
![console_tester_screenshot_fw_fw.png](https://drive.google.com/file/d/1m272prs7mg5tvMQokYXFPyZc3EYuau0c/view?usp=sharing)
