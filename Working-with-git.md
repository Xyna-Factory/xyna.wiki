# Working with git in Xyna

## Overview
Setup is explained in [[Git-Integration-Plugin]].

### Motivational scenarios: 
* You want to build Xyna applications repeatedly (e.g. gitlab) from git state only
* You have multiple Xyna development environments that need to be synchronized
    * Multiple Development teams
    * Personal containerized development

### Usecases
There are multiple levels of possible integration of Xyna Workspaces. For each, separate between
* Synchronization between Xyna and the file system and
* Synchronization between the file system and git

It also makes sense to differentiate between 
* **Incoming** changes: What to do after git pull when something changed that Xyna doesn't know about yet? and 
* **Outgoing** changes: How to propagate changes in Xyna to the file system and/or git?

This comes together in the following overview of top level use cases:


**1. Synchronize all modelled content (XMOM Objects) with git**
* Synchronize with file system
    * outgoing: This happens automatically in the revisions directory
    * incoming: ./xynafactory.sh refreshworkspace and manual deletes
* Sync with git
    * outgoing: Use symbolic link of revisions directory + git commit/push
    * incoming: git pull

**2. Synchronize Workspace meta information with git**
* Sync with file system
    * outgoing: ./xynafactory.sh createworkspacexml -split fine
    * incoming: Via CLI manually - this is where the gitintegration GUI shines
* Sync with git
    * outgoing: Config directory in revisions dir contains output of createworkspacexml command
    * incoming: git pull

**3. Synchronize application.xml with git (needed for build process, contains version number of application)**
* Sync with file system
    * outgoing: ./xynafactory.sh createapplicationxml
    * incoming: Nothing to do (relevant Xyna changes are contained in "workspace-xml")
* Sync with git:
    * outgoing: Copy file into git manually
    * incoming: Nothing to do

## Details
The following adds more details on how to handle changes with or without usage of the gitintegration GUI (only called "GUI" later in this article). The GUI is available at "Factory Manager" -> Bottom left "GitIntegration".

### Outgoing: How do you commit changes in modelled objects in Xyna and push them into git?
Lets assume you have a set of modified (or added/deleted) XMOM objects.

**GUI:**
* Click "Push" button, wait for the modified objects to be shown. 
* Select the objects you want to commit & push. 
* Enter a commit message and press "Push selected files".
Modelled objects show up as "saved/XMOM/path/to/object.xml"

**CLI:**
```
    cd path/to/git/workspaces
    git status
    # see whats changed
    git diff path/to/object.xml
    # add changed object to staging (the set of objects that are to be committed soon)
    git add path/to/object.xml
    # add/rm other other changes
    # check you changes are what you want
    git diff --stashed
    # commit the changes
    git commit -m "my message"
    # push
    git push
```
 
### Incoming: How do you publish remote changes in modelled objects to Xyna?
**GUI:**

Press "Pull". The output will tell you which changes were found ("Pull: ...") and applied to Xyna ("Exec: ...").
Pull will _not_ automatically apply changes from workspace-xml to Xyna.


**CLI:**
```
    cd path/to/git/workspaces
    git pull #or fetch+merge
    # for each new or modified object it is enough refresh the xyna workspace once (refreshes all objects in the workspace and redeploys them if necessary)
    path/to/xynafactory.sh refreshworkspace -workspace WS_NAME -d
    # deleted objects have to be deleted manually
    path/to/xynafactory.sh removexmomobject -workspaceName WS_NAME -fqName path/to/deleted/object
```


### Outgoing: How do you commit changes to the workspace meta data and push them into git?
These changes can include:
* Changes to Workspace dependencies
* Changes to Application Definition (one per Workspace)
    * Changes to Dependencies
    * Changes to Application Definition (Which objects belong to the application, explicitely or implicitely?)
    * OrderType config changes: Capacity Mappings, MonitoringLevel, etc
    * Storable config changes: Metadata about how storables are stored in the database (their table and column names, etc)

**GUI:**

* Click the button "config" next to the workspace entry.
* Assuming all incoming changes were handled earlier, click "Overwrite workspace-xml with current config"
* Now click the global "Push" button and select the config files that are part of the config you want to commit.
* Enter a commit message and press "Push selected files".

**CLI:**
```
    # update files under path/to/git/workspaces/WS_NAME/config
    path/to/xynafactory.sh createworkspacexml -workspaceName WS_NAME -split fine
    # then check these changes and commit/push them
```

### Incoming: How do you publish remote changes to the workspace meta data to Xyna?
**GUI:**
* Press "Pull". The output will tell you which changes were found ("Pull: ...") and applied to Xyna ("Exec: ...").
* It can happen that not all incoming changes were applied to Xyna. In that case you can handle them using the Workspace-XML diff lists (see below).

**CLI:**
```
    cd path/to/git/workspaces
    git pull
    # look for all changes in path/to/git/workspaces/WS_NAME/config
    git log path/to/git/workspaces/WS_NAME/config/
    # note git commit hash that changed the file
    git show <commit hash> -- <file> # what changed in <file> in commit?
    git diff <commit1> <commit2> -- <file> # what changed between both commits?
    # for each changed config object the commands to be executed may be different
    # e.g. for capacity mappings execute
    /path/to/xynafactory.sh help requirecapacityforordertype
    # or
    /path/to/xynafactory.sh help removecapacityforordertype
    # for monitoring level changes the command is "setmonlvl" or "removemonitoringlevel"
    # for storable config changes the command is "setxmomodsname"
    # for dependency changes: "changeruntimecontextdependencies"
    # and so on (check ./xynafactory.sh help)
    # alternatively the factory management GUI also allows changing these configuration settings for each ordertype.
```


### Conflicts
It may happen that incoming remote changes are incompatible (i.e. default 3-way merge produces a conflict) with local changes to the same files. There are two types of conflicts that can occur:
* conflicts with unpushed commits
* conflicts with uncommitted changes

On the CLI you'd typically execute `git pull`, which will either abort directly if conflicts with uncommitted changes are detected. Or it will start the `git merge` process, which will then let you resolve the conflicts manually: You have to check all conflicted files and fix their contents by deciding yourself what the new content should be. Afterwards you add the resolved files to the staging area (`git add`) and commit everything to complete the merge. `git status` outputs/messages typically do a good job guiding that process.

If uncommitted changes prevented the merge to start in the first place, you'd either create additional commits (and go on with the above), or stash (e.g. `git stash push -u`) changes that are not ready to be committed. But after the pull you still have to reintegrate (`git stash pop`) the stashed files. This can again create conflicts, similar to the ones described above. Read the output of `git stash` commands to understand what you have to do: Rename files or decide on file or line level what to keep and what to discard.

Be aware that `git stash pop` does not clean up after failure. That means a second execution may show different problems, because the partial execution of the command created files that are in the way of the second execution. A possible solution is to clean the working set before each retry of `git stash pop` with 
```
    # go back to the state of the last commit
    git reset --hard HEAD
    # delete untracked files
    git clean -fd
```

Tips:
```
    # show diff between stash and working set
    git stash show -u -p
    # list modified files in stash
    git stash show -u
    # clear stash
    git stash clear
```

**GUI:**

The GUI will execute `git stash push -u` automatically before pulling and applying the stash afterwards. If the GUI shows an exception like:

```
  Exception during pull: Applying stashed changes resulted in a conflict
```
You now have to follow the conflict resolution as described above.

If the merging of files would result in conflicting files that contain the merge conflict markers (">>>>>>>>>>>>", "<<<<<<<<<<<<", etc), this merge will be aborted and the files will be shown in the textual output after "Conf:". 



### Workspace-XML Diff Lists:
How to figure out from the GUI whether there is something to sync:

* If one of the workspacexmls shows [[state | Git-Integration-Plugin#managing-the-workspace-configuration]]
    * "local changes": -> "Overwrite workspace-xml with current config"
    * "remote changes": -> Make sure that you pulled the latest remote changes and then resolve the workspace-xml changes: "Compare workspace-xml and current config"+Resolve
    * Out of sync: -> First pull, then "Compare workspace-xml and current config", then look at the changes and resolve incoming changes. At the end "overwrite workspace-xml with current config".

Example of workspace differences list entry: 
```
    0 ordertype MODIFY test.TestWF
        inheritancerules
          DELETE MonitoringLevel::17
        capacities
          CREATE GUI Operation:1
```
	  
**DELETE** means the workspace-xml in the filesystem/repo does NOT contain this entry, but in Xyna it is configured. Resolving it would mean to DELETE this entry in Xyna.

This has 2 possible interpretations:
1. This entry has been added locally recently and is not yet written to workspace-xml or
2. This entry has been deleted remotely and this change has not been told to Xyna yet (not resolved).

**CREATE** means the workspace-xml in the filesystem/repo DOES contain this entry, but in Xyna it is not configured. Resolving it would mean to CREATE this entry in Xyna.

This also has 2 possible interpretations:
1. This entry has been deleted locally but the entry is still present in the workspace-xml or
2. This entry has been added remotely and this change has not been told to Xyna yet (not resolved).


Depending on the interpretations you can either apply both changes to Xyna ("Resolve"), or apply all the changes (inverted) to the workspace-xml by clicking "Overwrite workspace-xml with current config". If you need to handle one change as incoming (resolve) and the other as outgoing (overwrite workspace-xml) or vice versa, this is not possible with the GitIntegration GUI. Instead you must apply the incoming chances manually (Factory Manager or CLI) and refresh the diff lists afterwards.


## References
Some Xyna objects require code libraries to work. These include:
1. shared libraries
2. datatypes/service groups
3. trigger
4. filter

When GitIntegration pulls changes to one of these objects, or a new workspace connection is being set up, GitIntegration inspects the references, provided by the workspace-xml, to deploy them. References can be inspected, created and removed using the GUI or CLI. The GUI automatically lists objects that require references, even if none are configured yet. Multiple references can be defined for a single Xyna object.

A reference consists of a type and a path. The type defines what Xyna has to do in order to get the library and the path points to the location for this reference. The path is relative to the git repository root.

For example, assume your repository is located at /opt/xyna/xyna_001/git and is named examplerepo with the following structure:
<pre>
    /opt/xyna/xyna_001/git/examplerepo
    |- rtcs
    |  |- examplertc
    |  |  |- workspace.xml
    |  |  |- XMOM
    |  |  |- filters
    |  |  |  |- Examplefilter
    |  |  |  |  |- Examplefilter.jar
</pre>
To add a reference for the examplefilter, you would call `./xynafactory.sh addreference -workspaceName examplertc -objectName ExampleFilter -objectType FILTER -path rtcs/examplertc/filters/Examplefilter -refType lib_folder`. When using the GUI, only refType and path need to be supplied. WorkspaceName, objectName and objectType are set automatically. 

## Missing usecases or documentation:
* Container initialization from git
* "External dependencies": How to handle an application which is needed as a library only (not as workspace)
* Handling of source code for Xyna artifacts (Coded Services, Filter, Trigger, etc)
* Unified Release Creation: How is the git content translated into an installable package?
