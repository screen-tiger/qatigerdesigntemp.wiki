there are 3 kind of snapshots
* "Note" snapshot 
* "Bug" snapshot
* "Test Case/Step" snapshot 

*a Note and Bug snapshot only has title , and content area  
* the Test Case/Step snapshot has additional two area:
** Previous Test Case/Step Snapshot (this will show the title of previous one )
** choice to create which kind  (Test Case, Test Step)
** rules related to this . 
** the first Test Case/Step snapshot should be a Test Case 
** when previous is a test Case
*** choose "Test Case" will create a new Test Case (Previous Test case has no detail test Step)
*** choose "Test Step" will create the first Test Step for previous Testcase
** when previous is a test Step
*** choose "Test Case" will create a new Test Case (Previous Test Step will be the last teststep of its parent TestCase)
*** choose "Test Step" will create another TestStep next to previous one. 


for detail UI　Design 
* [[https://github.com/screen-tiger/qatigerdesigntemp/blob/aa980659334f0cb03a5bca1b4a0aed0e79c0462a/addsnapshotnode.png]]
** change  above "Summary and detail" to "Ｔｉｔｌｅ"　ａｎｄ　"Content"


