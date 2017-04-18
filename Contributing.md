We are currently in the process of switching to a more streamlined workflow, described on this page.

### Setup
1. Go ahead and fork using the button on the top right
    - change members' permission for your fork as `READ` under `Settings -> Collaborators & teams`
2. Clone your fork to local and add a remote ref to this repo as `upstream`
    - by convention, your repo is referred to as `origin` and the main as `upstream`
```bash
$ git clone https://github.com/[YOUR_USERNAME]/berkeley-ios.git
$ cd berkeley-ios
$ git remote add upstream https://github.com/asuc-octo/berkeley-ios.git
```
3. CocoaPods
    - if you don't have pods, refer to their website for installation <https://cocoapods.org/>
    - run `$ pod install` to download the libraries project uses
    - **Note**: the `Pods/` directory will be ignored in the future, and you'll have to run `pod install` whenever he `podfile` gets updated

---

### Pull Requests
Once you've written some 🔥 code, you'll want it pushed (duh)

1. Divide pull requests into small tasks
    - other people need to read your code and approve it, so lessen the burden!
2. Push to your fork's relevant branch 
3. Submit a pull request into the this main repo's relevant branch
    - please include a **Markdown formatted** description of what you've changed
    - assign reviewers for approval

### Review and Approval
As a reviewer, you have a responsibility to thoroughly check pull requests.  
Preventing bad code from getting included is easier than tracking it down and refactoring.

1. Fetch the pull request
    - actually run the code locally
    - this [useful guide](https://github.com/TeamPorcupine/ProjectPorcupine/wiki/How-to-Test-a-Pull-Request) has some `git aliases` to make this process easier
2. Read through every line of code