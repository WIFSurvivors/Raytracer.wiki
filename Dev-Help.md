# How to:
## MERGE to main:

1. All your changes should be committed and pushed to the remote branch.

2. Create a pull Request to merge your branch to main via GitHub. 

   - Solve Merge Conflicts in GitHub if there are some. (optional)

   - Solve listing problems on your files by committing changes to your branch. (optional)

Your Branch should be now merged to main.

## Rebase current branch: 

Rebase your branch so that your branch is up-to-date with main: 

At this step your local branch should be up-to-date with the remote branch:

Make main up-to-date

 1. ```git switch main```

 2. ```git pull``` 

Make your local branch up-to-date by pushing and pulling changes 

3. ```git checkout {branch name} ```

4. ```git pull ```

Rebase

5. ```git rebase main```

Now your rebase either has worked or you need to rebase interactively.

## Create Installer: 
In the CMakeLists.txt in ./Engine, commands to create the Installer using NSIS and CPACK are specified. You can create the Installer as follows: 
- First install NSIS 
- THEN:
1. ```cd Engine```
2. ```cmake -S . -B build -DCMAKE_BUILD_TYPE=Release```
3. ```cmake --build build --config Release```
4. ```cd build```
5. ```cpack```


