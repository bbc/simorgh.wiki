# FSEvents error when running npm test

## The error

```
No tests found related to files changed since last commit.
Press `a` to run all tests, or run Jest with `--watchAll`.

Watch Usage
 › Press a to run all tests.
 › Press p to filter by a filename regex pattern.
 › Press t to filter by a test name regex pattern.
 › Press q to quit watch mode.
 › Press Enter to trigger a test run.
2018-06-06 12:36 node[1855] (FSEvents.framework) FSEventStreamStart: register_with_server: ERROR: f2d_register_rpc() => (null) (-22)
2018-06-06 12:36 node[1855] (FSEvents.framework) FSEventStreamStart: register_with_server: ERROR: f2d_register_rpc() => (null) (-22)
events.js:183
      throw er; // Unhandled 'error' event
      ^

Error: Error watching file for changes: EMFILE
    at _errnoException (util.js:992:11)
    at FSEvent.FSWatcher._handle.onchange (fs.js:1359:9)
npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! simorgh@0.0.1 test:unit: `razzle test`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the simorgh@0.0.1 test:unit script.
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     /Users/phillee/.npm/_logs/2018-06-06T11_36_49_329Z-debug.log
npm ERR! Test failed.  See above for more details.
```

## The cause

To build our application we are using Razzle; Razzle's unit testing framework is Jest; Jest has a dependency on "watchman" which isn't a node package. Further details at https://github.com/facebook/jest/issues/3436. 


## The fix

First ensure you are running the latest xcode, this can be done by going to the App Store and first checking it installed on your local machine and secondly if it needs an upgrade. It is possible that the version of OS you are running may stop xcode from being updated, in this case either update the OS first or attempt to install xcode via https://developer.apple.com/xcode/downloads/. Also on installation of xcode you may need to accept the license `sudo xcodebuild -license accept`.

Now that xcode is up-to-date it should be a simple case of installing watchman:

```
brew install watchman 
```