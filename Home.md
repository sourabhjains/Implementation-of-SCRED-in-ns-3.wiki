# This is a wiki for assignment #GP3 in CS822
## Weekly Progress 
### Week 1 (September 15 - 21, 2016)
- Completed the setting up a GitHub repo for this project.
- Installed Mercurial, Git on ubuntu 16.04 O.S.
- learned basics on Github, taught by our course instructor, how to clone, push, check status, commit etc.  
- Uploaded ns-3 source code to the GitHub repository.

### Week 2 (September 22 - 28, 2016)
- Read the SCRED research paper.
- Consulted the course instructor to design the architecture.


### Week 3 (September 29 - October 05, 2016)
- Checked and reviewed how SCRED is implemented in ns-2.35.
- Generated sudo-code to implement SCRED in ns-3.

### Week 4 (October 06 - 12, 2016)
- Implemented the source code of SCRED in ns-3
- Added getter, setter for class variables.
- Added separate method to calculate m_maxP

### Week 5 (October 13 - 19, 2016)
- Added example to test SCRED.
- Updated example as per suggestion.

### Week 6 (October 20 - 26, 2016)
- Updated red-vs-scred.cc and red-queue-disc.cc as per discussion.
- New Example added.

### Week 7 (October 27 - November 2, 2016)
-  Updated red.rst.
-  Added test suite for SCRED

## Summary

Successfully completed the implementation of SCRED in ns-3.

#### List of files modified:

- `src/traffic-control/model/red-queue-disc.cc`
- `src/traffic-control/model/red-queue-disc.h`
- `src/traffic-control/examples/wscript`
- `src/traffic-control/doc/red.rst`
- `src/traffic-control/test/red-queue-disc-test-suite.cc`

####  List of files newly added:

- `src/traffic-control/examples/red-vs-scred.cc`