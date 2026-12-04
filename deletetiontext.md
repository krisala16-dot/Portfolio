# GitHub "Delete Repository" Pop-Up Fix

- Document type: UX Microcopy Audit  
- Target demographic: Inexperienced GitHub Users  
- Problem: Confusion and cognitive overload  
- Goal: Effective communication fix with no ambiguity and lessening the cognitive load on the user

***

## GitHub "Delete Repository" Confirmation Modal (Before)

> Delete `<USERNAME>/<REPOSITORY_NAME>`
>
> Unexpected bad things will happen if you don’t read this!
>
> This action cannot be undone. This will permanently delete the `<USERNAME>/<REPOSITORY_NAME>` repository, wiki, issues, comments, packages, secrets, workflow runs, and remove all collaborator associations.
>
> Please type `<USERNAME>/<REPOSITORY_NAME>` to confirm.

***

## The Problems
Outlined are the limitations of this modal:
- Ambiguity in outlining exactly what the bad things are leaves the users confused and frustrated
- Both sentences in the second paragraph are assigned the same level of importance due to a lack of visual hierarchy
- Separation by a comma in a block of text makes the users skip some items due to cognitive friction

***

## GitHub "Delete Repository" Confirmation Modal (After)

> Delete `<USERNAME>/<REPOSITORY_NAME>`?
>
> **WARNING: This action will permanently delete the selected repository**
>
> The following will be removed if you proceed with the action: 
> - `<REPOSITORY_NAME>` repository
> - wiki
> - issues
> - comments
> - packages
> - secrets
> - workflow runs
> - all collaborator associations
>
> To confirm, type `<USERNAME>/<REPOSITORY_NAME>` below:

***

## The Fixes
Below are the reasons behind the changes made:
- Clear explanation of what happens if the user proceeds with the action
- Replaces the block of text with bullet points to reduce cognitive friction
- The user is still made to type out the repository name in order to avoid accidental deletion due to muscle memory
- Doesn't lead with the action first for confirmation in case the user stops reading halfway