
==Developing==
===Create a ticket branch===
Say your ticket is T41 then first you need to create the branch.
  git checkout -b T41 test   -b make the new branch 
  git push origin T41         this will push up the new branch to github

===Code===

# check in your code
  git status  //check what is being added (green) or not (red
  git add *  // this adds all
  git commit -m "T41: I did blah blah" //this commits what you have added with a message
  git push origin T41 //this after you commit will push all your new code up
