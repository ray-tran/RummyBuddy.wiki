## Workflow: Feature Branch Workflow

### **Branch strategy:**
We are choosing the feature branch workflow, which features one main repository and the project history is represented by the master branch. Every time a new change or commit is made to the project, a new branch is created. 

The stable game and stable AI are included in the master branch, while the developing AI is a separate branch, as well as each of the new game or UX feature. 


### **Merge (pull) requests:**
Instead of all of the project changes being committed to the master, they are committed to a branch that is connected to the central server (in other words, using pull requests). As a team we can look at and review individual changes before it becomes a part of the whole project. 


### **How conflicts are handled:**
When merging branches or pushing into a branch with new changes, conflicts can be handled using the the compare feature on Github, Github Desktop, or Atom editor.


### **Commit message guidelines:**
All commit has to have a good message
All work in progress commit needs to explain where are things left off
The point is anyone can read the commit messages and know exactly where to pick up without having to ask
