# Table of Contents
1. [Open an Issue](#Open-an-Issue)
1. [Develop new feature or bug fix](#Develop-new-feature-or-bug-fix)
1. [Test! Test! Test!](#Test-Test-Test)
1. [Submit Pull Request](#Submit-Pull-Request)
1. [Code Merged to Master](#Code-Merged-to-Master)
1. [Post-merge Testing](#Post-merge-Testing)

## Open an Issue

All development, whether for a new feature, bug fix, re-engineering task, or documentation or data update, MUST begin with opening an issue. An open issue allows for transparency, developer and community input, assignment of the task, and progress tracking.

To open an issue, [follow these steps](https://github.com/NCAR/ccpp-framework/wiki/How-to-ask-a-question,-report-a-bug,-or-ask-for-a-new-feature)

## Develop new feature or bug fix

Coding should take place in a branch, or ideally, in a fork

## Test Test Test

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

## Submit Pull Request

## Code Merged to Master

## Post-merge Testing