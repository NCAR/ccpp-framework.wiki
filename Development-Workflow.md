This page describes the development process for contributions to the CCPP framework from start to finish.

# Table of Contents
<div id="user-content-toc">
  <ul>
    1. <a href=#Open-an-Issue>Open an Issue</a><br>
    2. <a href=#Develop-new-feature-or-bug-fix>Develop new feature or bug fix</a><br>
    3. <a href=#Test-Test-Test>Test! Test! Test!</a><br>
    <ul>
      a. <a href=#continuous-integration-ci-tests>Continuous Integration (CI) tests</a><br>
      b. <a href=#updating--running-individual-tests>Updating & Running Individual Tests</a><br>
    </ul>
    4. <a href=#Submit-Pull-Request-to-develop-branch>Submit Pull Request to develop branch</a><br>
    5. <a href=#Code-Merged-to-develop-branch>Code Merged to develop branch</a><br>
    6. <a href=#Merging-code-to-main-branch>Merging code to main branch</a><br>
    <ul>
      a. <a href=#main-vs-develop-branch>`main` vs `develop` branch</a><br>
      b. <a href=#Release-branches>Release branches</a><br>
    </ul>
  </ul>
</div>

## Open an Issue

All development, whether for a new feature, bug fix, re-engineering task, or documentation or data update, MUST begin with opening an issue. An open issue allows for transparency, developer and community input, assignment of the task, and progress tracking.

To open an issue, [follow these steps](https://github.com/NCAR/ccpp-framework/wiki/How-to-ask-a-question,-report-a-bug,-or-ask-for-a-new-feature)

## Develop new feature or bug fix

Coding should take place in a branch in your GitHub fork. If you have not yet created a fork of ccpp-framework, you can create one at https://github.com/NCAR/ccpp-framework/fork by selecting your username from the "Owner" dropdown menu.

The new branch should be descriptive of the work being done on that branch. For example, for a bug fix involving local variable names in capgen:

`git checkout -b bugfix/local_var_names_in_caps`

## Test! Test! Test!
A number of tests are **required** to pass prior to a PR being merged, and it is highly recommended that you run as many of these tests as possible *prior* to opening your PR.

### Continuous Integration (CI) tests
CI tests (found in `ccpp-framework/.github/workflows/`) are set to run automatically once a PR is opened. These are mainly unit tests for exercising various parts of the framework system, but there are also "smoke tests" for certain components, such as the `ccpp_track_variables.py` script. More testing may be rolled into continuous integration in the future.

Tests specific to "prebuild" (`ccpp_prebuild.py`) are contained in the top-level `test_prebuild/` directory. Other tests, including those specific to "capgen" (`ccpp_capgen.py`), are contained in the top-level `test/` directory. To run these tests, navigate to the appropriate directory and run the test scripts; in `test_prebuild/` this script is `./run_all_tests.sh`, in `test/` these scripts are `run_fortran_tests.sh` and `pylint_test.sh`. You will need to have all of the framework prerequisites installed (Python 3.8 or higher, a compatible C and Fortran compiler, with MPI enabled) as well as `cmake`, `make`, and the python package `pytest`. When running pytest, you'll also need to set the `PYTHONPATH` environment variable to include the `$ccpp-framework/scripts` and `$ccpp-framework/scripts/parse_tools` directories. You can refer to the `.github/workflows/python.yaml` configuration file on how to run the pytest tests.

### Updating & Running Individual Tests
You may find, in the course of your development, that you want to update and run a single test. If the test is a python test, you can run it via pytest. If the test is a fortran test, it will contain a “run_test” script. To preserve the generated files when running the test, run with “./run_test --cleanup NEVER” and the build files will be kept in the associated build directory (for example, in “at_build” for the advection test).

### Regression tests
Because the CCPP framework does not generate data on its own except to create software caps, regression testing is done in the context of a host model utilizing the framework. When opening a PR to the develop branch, you should ensure regression testing is passing (or at least, has expected differences with no errors) in one or more host models with your latest code. It is not necessary that *all* regression tests be run for a given PR (this will be done when contributions are merged from `develop` to `main`), but all tests that are run must pass.

#### SCM
The CCPP Single-Column Model (SCM) has a regression test that is run automatically on all PRs that are opened to the [SCM repository](https://github.com/NCAR/ccpp-scm). To run the tests manually, you can reference the [GitHub CI file for running the tests](https://github.com/NCAR/ccpp-scm/blob/main/.github/workflows/ci_run_scm_rts.yml)

#### UFS Weather Model
The UFS Weather Model has a regression test documented here: https://github.com/ufs-community/ufs-weather-model/wiki/Running-regression-test-using-rt.sh

#### CAM-SIMA
CAM-SIMA regression testing is currently run manually. It is documented here: https://github.com/ESCOMP/CAM-SIMA/wiki/CAM-SIMA-testing in the “Regression Testing (Manual)” section.

## Submit Pull Request to develop branch

To submit a pull request, use GitHub's "New pull request" button and set the proper "compare" branch and fork containing your development. The "base" branch should be set to `develop` by default: All development should be committed to the `develop` branch outside of special cases (like release branches).

 - Enter a short description in the title bar
 - In the description text box, enter a longer description with information about the change.
 - Using proper syntax, enter the issues which are resolved by this pull request (e.g., “fixes #42”). If there is no issue, create one to describe the problem this PR is solving.
 - Add appropriate labels
 - If you do not have permission to add labels, list the labels you’d like to include in your PR description
 - Developers listed in the [CODEOWNERS](https://github.com/NCAR/ccpp-framework/blob/main/CODEOWNERS) file will automatically be assigned to review your Pull Request. If your contribution should be reviewed by anyone else, assign those reviewers manually
 - Be sure to check in on the PR regularly to respond to comments/questions/reviews!

Developers may open a PR in “draft” mode, although the PR title should have the text “DRAFT:” at the beginning.  A draft PR will not be tested/reviewed until it is brought out of draft, although a developer may request a review from a particular Github user if they add a comment to the PR using the Github notification method (e.g. @username).

A developer may also convert an open PR into draft, but if that is done the title must be edited with the “DRAFT:” text at the beginning, and a comment must be added to the PR notifying everyone that it has been turned into a draft PR.  It will also be assumed that the review and testing requirements will be reset for the PR, and won’t be restarted until the PR is brought out of draft again.

### Guidance for code reviewers

In order for a PR to be approved for merging to the develop branch, it must receive at least one approval from a developer representing each dynamical core: UFS, CAM-SIMA, and NEPTUNE. Reviewers should review open pull requests as they are able, but if a PR has gone a week or more without receiving the necessary reviews, a code manager may directly contact reviewers to request they provide a review.
If you are assigned as a reviewer of a pull request, please review the code as soon as possible. If you feel that you do not have the time or expertise to review the PR, you may remove your name from the list of reviewers **unless you are the last reviewer from your organization**. One person from each participating organization must review each PR.

## Code Merged to develop branch
After a PR has received the required approvals, and there are no additional requested changes or failing tests, the PR author or a code manager should merge the PR to the develop branch. If the PR author does not have permissions to merge the PR, the code manager should perform the merge as soon as all criteria are satisfied. Otherwise, the PR author (or other designated person if the author is unavailable) should merge the PR once all criteria are satisfied. If an approved and ready PR has not been merged after several days, the code manager may step in and perform the merge. If, for some reason, the PR author does not want the PR merged right away, it should be [converted back to a draft](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#converting-a-pull-request-to-a-draft); however, if any changes are made, the PR must be re-approved before merger.

Merges to `develop` should be performed via the "[Squash-and-Merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github#squashing-your-merge-commits)" method. This method keeps the commit history concise–with only one commit per pull request–allowing for an easy-to-navigate code history. It also makes subsequent merges to the main easier (see next section). 

The person who merges the PR should manually close any linked issues that are resolved by that PR.

## Merging code to main branch
After a PR is merged, the changes have been incorporated into the develop branch. However, most host models will not point to the top of `develop` directly, but rather to tags or hashes from the `main` branch. This `main` branch is updated occasionally (on a weekly-to-monthly basis) when a stable hash is available that can pass required tests (regression tests and any others as specified by each host's code management policies). These changes should be made via a pull request from the `develop` branch to `main`. However, when merging a PR for these main-branch updates, the traditional merge strategy should be used, to preserve the history of each pull request as a separate commit in the main branch.

### `main` vs `develop` branch

The `develop` branch represents the "latest and greatest" CCPP Framework developments. While the top of develop should have passed all [framework-specific tests](https://docs.google.com/document/d/1iMh_iKsUrB_mOMF6lGkFggG85JV62NFkTjKJboqWvV8/edit#heading=h.fmuwdrw6sjgv), it has not necessarily been tested with all host models. Because it is a heavy lift to run all regression tests for the hosts, especially the UFS Weather Model, the `main` branch will only occasionally (on a weekly-to-monthly basis) be updated with the latest contributions to `develop` by a code manager. At this point, all unit tests and regression tests should be passing.

#### Tagging
Dynamical cores making use of the CCPP Framework may desire stable tags in the framework repository from time to time; e.g. for simplifying documentation and/or code development. These tags may be created by any developer with write access, so long as they follow the standard naming convention “YYYY-MM-DD” (for tags on the main branch) or “YYYY-MM-DD-dev” (for tags on the develop branch). 

### Release Branches
Dynamical cores making use of the CCPP Framework may desire release branches from time to time, to coordinate and simplify public code releases or other major code base events. These may be created with the approval of code managers at the regular CCPP Framework developers’ meeting. They should follow the naming convention “[dycore]_v[version]”, where [dycore] is the accepted abbreviation for the relevant dycore (see below) and [version] is the numerical version of the release, in “#”, “#.#”, or “#.#.#” format, as desired. Fewer digits is preferable, since minor releases should ideally stem from the same branch as a major release.

