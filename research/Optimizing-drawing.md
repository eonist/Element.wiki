**All graphics data needs to be read from simple variables**
- if a graphics needs to change, then only this graphics will change, and not all graphics in all NSViews.
- a hasStyleChanged Boolean will be set to true if graphic style has changed
- then the cached style data will be updated
- a hasPathDataChanged Boolean will be set to true if path data has been changed
- then the cached pathdata will be updated