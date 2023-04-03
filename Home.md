# Welcome to the visualpython wiki! 🥰

# For contributers
## Check Git workflow
### Mainly used branches

- main
- devops
    
    All commits/changes will be merged on devops branches from contributors forked branch.
    
- release
    
    After the release of new version, it will be pushed to release branch
    

### Workflow details

1. **Fork** visualpython repository as your remote repository
    
    On Github, you can just fork it clicking 'Fork' button on the upper-right side of the page.
    
    ![image](https://user-images.githubusercontent.com/83636412/229453341-f6a554ee-a7f3-48b8-a982-1b85fb64086c.png)

    
2. **Clone** your forked repository on local environment
    
    ```bash
    $ git clone [your-repository-link]
    ```
    
    - Where to get **repository link**?
        
        Copy link on github clone part, or copy your url from brower link box.
        
        ![image](https://user-images.githubusercontent.com/83636412/229453440-e123d22b-95b4-40d5-93e7-7cf4a4878de7.png)

        
    - Where to **clone**?
        
        We recommend to make a symbolic link(soft-link) under **jupyter nbextensions' directory** and make seperated developing environment.
        
        - How to find jupyter nbextensions' directory?
            - for anaconda
                1. search list of conda environments
                    
                    ```bash
                    $ conda-env list
                    
                    # output
                    # conda environments:
                    #
                    base                     C:\Users\UserName\anaconda3
                    env2                  *  C:\Users\UserName\anaconda3\envs\env2
                    ```
                    
                2. get path of asterisked one (*)
                    
                    C:\Users\UserName\anaconda3\envs\env2
                    
                3. add this given path after that
                    - given path : \share\jupyter\nbextensions
                    
                    ⇒ **FULL PATH** : C:\Users\UserName\anaconda3\envs\env2\share\jupyter\nbextensions
                    
        - How to **make a symbolic link on Windows**?
            
            ```bash
            > mklink /d "link_path/link_name" "original_path"
            ```
            
        - How to make a symbolic link on Linux?
            
            ```bash
            $ ln -s original_path link_path/link_name
            ```
            
3. Work on 'devops' branch
    
    ```bash
    $ git checkout devops
    ```
    
4. Add original repository as upstream
    
    ```bash
    ## check remote repository list
    $ git remote -v
    ## add upstream
    $ git remote add upstream https://github.com/visualpython/visualpython.git
    ```
    
5. Stage your changes and Commit it
    
    ```bash
    # check status
    $ git status
    
    # stage all changes (or specific files' path)
    $ git add .
    
    # commit all changes
    $ git commit -m "#issue_number - commit comments..."
    # example
    $ git commit -m "#54 - Frame fixed"
    ```
    
6. keep in touch with upstream(original repository) by fetching it
    
    ```bash
    ## fetch upstream
    $ git fetch upstream
    ## rebase before push (after commit all changes you made)
    $ git rebase upstream/devops
    ```
    
- 6-2. If something's wrong with rebase operation?
    
    reference : [[link](https://medium.com/@shreyawhiz/how-to-undo-a-mistaken-git-rebase-life-saver-2977ff0a0602)](https://medium.com/@shreyawhiz/how-to-undo-a-mistaken-git-rebase-life-saver-2977ff0a0602)
    
    1. check your last commits and its commit number
        
        ```bash
        $ git reflog [branch_name]
        
        # for example
        $ git reflog devops
        ```
        
    2. find commit number to go back, and copy it.
        
        ( exit this screen with :q)
        
        ![image](https://user-images.githubusercontent.com/83636412/229453885-87165ae2-8916-46ed-ab04-1bc400cffe7f.png)
        
    3. reset that rebase
        
        ```bash
        $ git reset --hard [commit_number]
        
        # for example
        $ git reset --hard e5e87e3
        ```
        
7. Push codes and Request merge
    
    ```bash
    $ git push origin devops
    ```
    
    Request merge on GitHub page with detailed description of commits.


# For supporting
## > Support Visual Python
Love Visual Python? Caffeine keeps us awake and do the work ☕
THANK YOU for your support! 👍

<a href="https://www.buymeacoffee.com/visualpython" target="_blank"><img src="https://img.buymeacoffee.com/button-api/?text=Buy me a coffee&emoji=&slug=visualpython&button_colour=ffa238&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00"></a>