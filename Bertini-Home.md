
### Current bugs and issues

* **General note: (1) `check "Bertini"` and (2) `installPackage "Bertini"` have to pass without errors!**
* Have to find a way to handle variables like `x_(1,2,3)` frequently used by M2 users. Perhaps, change to `x_1_2_3`? In general, 
  * transform **all** unallowed symbols in variables names to `_`
  * check that all variables have distinct names
  * if not, introduce a new polynomial ring in the same number of dummy variables, run Bertini, map the polynomial output (if any) to the original ring. 
For the time-being, I added a note in the documentation about acceptable variable names  -Liz.
* The "banner" should be displayed at most once per session. 
* How to delete /tmp files at the end of the run? Should we do that by default.
* Revisit witness file parsing function: make sure correct number of hyperplane equations are grabbed.
* Error handling:
  * bertini not installed scenario
  * bertiniSample can't find a Bertini file describing a witness set
* Capture more output from bertini:
  * failure info: e.g., paths that diverged.   
* ~~Run (2) to see that two examples in the docs fail~~ Anton: Jose, I've commented out failing examples... you should fix these.
* ~~`bertiniRefineSols` should detect "sharpening failures" and mark points with `SolutionStatus=>RefinementFailure`~~
* ~~Some functions don't set `SolutionStatus=>...` in the output points. E.g., `bertiniTrackHomotopy`.~~
* ~~There is a lot of keys with no documentation: run `installPackage "Bertini"` to see.~~

* See directory `.../packages/Bertini/bugs/` for more known bugs.
