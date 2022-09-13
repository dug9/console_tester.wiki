side-by-side visual regression tester for desktop graphics programs

program requirements: 
1. must take test file path on command line
2. and a --geometry 800x800+800+0 or equivalent commandline option to set window size and screen position
3. currently windows 10/11

Setup:
* put paths to 2 or more exe versions in version_list.txt
* put paths to one or more test_list.txt in test_suite.txt
* - version_list.txt and test_suite.txt are in folder with console_tester.exe
* list scene files in test_list.txt in folder where scene files are

running console_tester:
1. after starting, adjust size position of console window so minimum height at bottom of screen
2. answer question prompts:
* enter integer index to exe for left and right
* enter integer index of test suite to run
Will pass test file path to both left and right exe, wait a few seconds for keyboard scoring or control key by human operator, then kill both programs and repeat with next test scene file.

keyboard scoring - any CAPS key, suggestions: D for difference, A for one side aborts B for blackscreen
-- no keyboard hit by convention means two program versions look the same, no bug to investigate

keyboard control - a few lower case keys, see code for latest: ESC to exit early, p for pause/resume toggle, n next (early advance), b back, f faster, s slower, w wait - give up keyboard/mouse capture to other programs

when program ends, it shows scoring on screen and in test_report.txt. Programmer then manually runs and investigates difference / problem / bug.

Screenshot:
![console_tester_screenshot_fw_fw](https://user-images.githubusercontent.com/2261647/189942922-639b55d5-6725-48d8-8186-a21898a66297.png)

File formats explained with examples  
version_list.txt - where you put the program versions you want to test  
example:  
P ../../../freewrl/freex3d/projectfiles_2022/x64/Debug_glew/  
G "-g %dx%d+%d+%d"  
O --pin TT -J sm  
E freeWRL_beforeGeomRep.exe  
E freeWRL.exe  
o  
g  
p  

explanation:  
P, p - push and pop path  
G, g - push and pop commandline geometry format string, will be used in sprintf as format string  
O, o - push and pop additional commandline options for the program version  
E - executable program version (will get a separate index for each one in a list in console_tester)  

test_suite.txt - where you put a list of test_list.txt  
example:  
\# \#=comment, P=push path prefix p=pop path prefix F=scene file E=executable S=path to another suite_list.txt  
T 4000  
C 0  
P C:/Users/dougs/Documents/dev/source2/tests  
S test_list_all.txt  
S test_list_51.txt  
S CubeMapTexture/test_list.txt  
p  
P C:/Users/dougs/Documents/dev/source2/freewrlwebpages/htdocs/tests  
S test_list.txt  
p  
P https://freewrl.sourceforge.io/tests  
S test_list.txt  
P numbered  
S test_list.txt  
p  
p  
c  
t  

explanation:  
\# - comment line  
T, t - push and pop default time in milliseconds between scene file changes  
C, c - push and pop flag to show console 1 or hide console 0. Depends on program, most need console, so start with 1  
P, p - push and pop path (or part path to be concatonated) to test_list.txt folder  
S test_list.txt name (can be different names)  

test_list.txt - where you list the scene files to test, usually in same folder as test scenes  
example:  
P EntityDiscovery  
R run2.bat  
F A.x3d  
F B.x3d  
p  
F x.x3d  

explanation:  
P, p push and pop relative path (will be concatonated)  
F - a scene file - the normal way to do it  
R - a .bat that takes 2 full paths to executables (one for left, one for right), rarely used, for more complex 
scenarios such as running 2 scenes for left, and 2 for right, for scenes that communicate with each other  
