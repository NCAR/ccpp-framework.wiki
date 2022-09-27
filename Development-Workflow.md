# Table of Contents
1. [Open an Issue](#Open-an-Issue)
1. [Develop new feature or bug fix](#Develop-new-feature-or-bug-fix)
1. [Test! Test! Test!](#Test-Test-Test)
1. [Submit Pull Request](#Submit-Pull-Request)
1. [Code Merged to Main](#Code-Merged-to-Main)
1. [Post-merge Testing](#Post-merge-Testing)

## Open an Issue

All development, whether for a new feature, bug fix, re-engineering task, or documentation or data update, MUST begin with opening an issue. An open issue allows for transparency, developer and community input, assignment of the task, and progress tracking.

To open an issue, [follow these steps](https://github.com/NCAR/ccpp-framework/wiki/How-to-ask-a-question,-report-a-bug,-or-ask-for-a-new-feature)

## Develop new feature or bug fix

Coding should take place in a branch, or ideally, in a fork

## Test Test Test

tests/ is for ccpp_prebuild.py
test/ is for ccpp_capgen.py

**THIS SECTION IS OUT OF DATE, PLEASE IGNORE - UPDATE TO FOLLOW**

### NEMSfv3gfs regression testing on Cheyenne (work in progress)
Prerequisites:
* access to public repositories ccpp-framework, ccpp-physics and FMS (under http://www.github.com/NCAR)
* access to private repositories FV3, NEMS, NEMSfv3gfs (under http://www.github.com/NCAR)
* password-less GitHub access via https from Cheyenne

How to set up password-less GitHub access on Cheyenne
* search the web for `git config credential.helper store` or `git config credential.helper cache`
* make sure to load the git module before making those changes: `module load git/2.10.2`

Instructions (on Cheyenne):
* check out the latest version of ccpp-framework from http://www.github.com/NCAR/ccpp-framework
* go to `ccpp-framework/test/nemsfv3gfs` and adjust the configuration file `regression_test_nemsfv3gfs_cheyenne.cfg`\
  (see documentation in `regression_test_nemsfv3gfs.py`)
* load the git module via
```
. setenv_cheyenne.sh       # for bash
source setenv_cheyenne.sh  # for csh/tcsh
```
* (recommended) start a screen session (see https://linuxize.com/post/how-to-use-linux-screen)
* execute
```
./regression_test_nemsfv3gfs.py --config=regression_test_nemsfv3gfs_cheyenne.cfg
```
* go for lunch or (recommended) a lunchtime run as running the tests will take some time
* once the tests and the run are done, watch out for a line reading
```
REGRESSION TEST WAS SUCCESSFUL
```
or
```
REGRESSION TEST FAILED
```
* the compile logs and the output for the individual regression tests can be found in
```
$BASEDIR/rt_YYYYMMDDTHHMMSS/tests/log_$MACHINE.$COMPILER
```
where `$BASEDIR` is configured in the regression test config file described above, $MACHINE is the name of the system (_cheyenne_, _theia_, ...) and $COMPILER the configuration option _compiler_ in the regression test config file.

**How to make adjustments and rerun the tests manually?**

While most of the wonderful development made by ccpp-framework developers will pass the tests right away, it may occasionally be necessary to make adjustments and rerun the tests manually (instead of rerunning the script `regression_test_nemsfv3gfs.py`). This is the procedure:
- locate the work directory `$WORKDIR=$BASEDIR/rt_YYYYMMDDTHHMMSS`, which is the top-level directory of the NEMSfv3gfs main repository
- regression test run directories are located in `$WORKDIR/FV3_RT/rt_$$` where $$ stands for a unique PID
- replace/update code as needed in the main repository or the submodules
- change to `$BASEDIR/rt_YYYYMMDDTHHMMSS/tests` and execute
```
ACCNR=$ACCOUNT NEMS_COMPILER=$COMPILER RUNDIR_ROOT=$RUNDIR ./rt.sh -l $RTCONF 2>&1 | tee rt.log
```
where `$ACCOUNT` corresponds to the configuration option _account_ in the regression test config file, `$COMPILER` to , $RTCONF to the configuration option _config_, and `$RUNDIR` to `$BASEDIR/rt_YYYYMMDDTHHMMSS/FV3_RT`, or, for convience, to `$PWD/../FV3_RT` when executing `rt.sh` from `$BASEDIR/rt_YYYYMMDDTHHMMSS/tests`
- this will create a new regression test directory `$WORKDIR/FV3_RT/rt_$$` (see `rt.log`)
- it is also possible to manually run the compile command instead of executing `rt.sh`; however, this is more complicated as the compiler options may depend on which test is failing (contact a GMTB developer in this case)

## Submit Pull Request

To submit a pull request, use GitHub's "New pull request" button and set the proper `compare` (your development) and `base` (the branch on this repository to which to merge your development).
- Enter a short description in the title bar
- In the description text box, enter a longer description with information about the change.
- Using proper syntax, enter the issues which are resolved by this pull request (e.g., fixes #42). If there is no issue, create one to describe the problem this PR is solving.
- Add appropriate labels
- Add an appropriate set of reviewers including, at least, the [CODEOWNERS](https://github.com/NCAR/ccpp-framework/blob/main/CODEOWNERS).
- Assign the PR to yourself or to a member of [CODEOWNERS](https://github.com/NCAR/ccpp-framework/blob/main/CODEOWNERS).

If you are assigned as a reviewer of a pull request, please review the code as soon as possible. If you feel that you do not have the time or expertise to review the PR, you may remove your name from the list of reviewers **unless you are the last reviewer from your organization**. One person from each participating organization must review each PR.

## Code Merged to Main

## Post-merge Testing