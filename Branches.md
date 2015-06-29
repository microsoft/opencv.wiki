| Name | Contact | Purpose | Action items |
|---|---|---|---| 
| master | mkostin | Default branch with [Appveyor CI](https://ci.appveyor.com/projects) badge added on top ||
| test-attach | EvgenyAgafonchikov | contains changes to make test runs available on WinRT ARM devices. Builds on WP 8.0,8,1; WS 8.0,8.1; Fails to run tests on WP 8.0 |  |   
| highgui_contrib | mkostin | highgui contribution branch with all changes aggregated in a single commit, pending [PR#4155](https://github.com/Itseez/opencv/pull/4155) merge. | |   
| highgui_winrt_latest | mkostin | Holds work on highgui module support with complete log of commits. | Implement keyboard/mouse events tracking, buttons (prototype is already there)|   
| vs2015-samples | EvgenyAgafonchikov | contains samples for VS2015RC + required pregenerated projects. Look [there](https://github.com/MSOpenTech/opencv/tree/samples-vs2015#vs2015-samples-branch) for more details |  |   
| test-contrib | EvgenyAgafonchikov | Branch for test support contribution; based on test branch | |   
| test-vs2015 | EvgenyAgafonchikov | Branch contains pregenerated VS2015RC projects for libraries and tests to make OCV available on Win10 + VS2015RC while there is no official support by CMake | |   
| contrib-enable | mkostin | Work to enable ```contrib``` module for WinRT, WIP. | |   
| videoio-old-sample | mkostin | Legacy version of Videoio sample. Left for reference. Contains a few bits that have not yet made it to OCV main repo (pending highgui [PR#4155](https://github.com/Itseez/opencv/pull/4155) merge). | |   
| videoio-camera-fix | mkostin | Attempts to fix issue with video failing to be displayed with [VideoCaptureXAML](https://github.com/MSOpenTech/opencv/tree/master/samples/winrt_universal/VideoCaptureXAML) sample | |   
| test | EvgenyAgafonchikov | Contains minimal (outdated for now, test-contrib is more up to date) set of updates to make WinRT tests run from console w/o APPCONTAINER | |   
| test_gtest_upd | EvgenyAgafonchikov | Contains OCV GTest updates (rebase on the latest GTest). There is also own [Itseez update](https://github.com/Itseez/opencv/pull/4157) that should contain rebase on the newer revision | |   
| update_py_script | EvgenyAgafonchikov | modules/ts/misc/run.py script update that allows to move resulting binaries to other directory for future comparison. UNIX update [declined by Itseez](https://github.com/Itseez/opencv/pull/3943#issuecomment-94553640) | |   
| winrt | mkostin | Legacy code based on solutions pregenerated with [Powershell script](https://github.com/MSOpenTech/opencv/blob/winrt/binWinRT/convertprojects.ps1). See [README](https://github.com/MSOpenTech/opencv/blob/winrt/README.md) for details. Latest version of this kind of approach before moving to using CMake only. Left for reference. | | 