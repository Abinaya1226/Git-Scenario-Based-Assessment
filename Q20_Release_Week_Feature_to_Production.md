Step 1: Create feature branch
git switch -c feature/invoice


Step 2: Commit invoice changes
git add invoice.c
git commit -m "Add invoice generation"


Step 3: Fetch latest changes
git fetch origin


Step 4: Merge latest main
git merge origin/main


Step 5: Resolve conflict in invoice.c

Manually edit the file and keep both developers' changes. Remove all conflict markers.

Step 6: Stage and complete merge
git add invoice.c
git commit -m "Merge origin/main into feature/invoice"


Step 7: Push feature branch
git push -u origin feature/invoice


Step 8: Switch to main and update
git switch main
git pull --ff-only origin main


Step 9: Merge with a visible merge commit
git merge --no-ff -m "Merge feature/invoice into main" feature/invoice


Step 10: Push main
git push origin main


Step 11: Delete local feature branch
git branch -d feature/invoice


Step 12: Delete remote feature branch
git push origin --delete feature/invoice
