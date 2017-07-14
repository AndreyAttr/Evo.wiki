### Fork & push problem in WebStorm
There is possible source of problem about pushing changes after fork repo. I had this one:
> 12:48	Push rejected: Push MY_BRANCH to origin/MY_BRANCH was rejected by remote

The deal was I couldn't push any changes to my forked repo from WebStorm. Inspite I had in my git settings:
> [user]
> user=...
> email=...

it appears WebStorm couldn't login to git with my credentials. The deal is the password also needed to first login(WebStorm remember it for future commits/pushes etc.) but WS doesn't show me a login popup. To make it show that login popup where I must have put my user_name/email & **password** I added to git settings following(according to this answer on stackoverflow: https://stackoverflow.com/a/40069457):
> [credential]
>   helper = osxkeychain
>   useHttpPath = true

**Then I tried to push again and popup appeared. I put my credentions & password and push was succeed.**