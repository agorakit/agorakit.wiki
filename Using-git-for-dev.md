Those are mainly internal notes for me to not forget the right workflow. This might be useful for external contributors who want to work the same way as I do.

Daily development happens in the dev branch which is considered unstable.
Once in a while, when I'm happy with the result of my work, I release a new version, by merging all my changes in dev to master.

Master is stable and always relates to the latest official/stable/you-name-it release.
By cloning, you will by default use master which is fine for production.

`git checkout master`
`git pull origin master`
`git merge dev`
`git push origin master`