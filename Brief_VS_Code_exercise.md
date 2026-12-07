# Exercise: VS Code on your own (20 minutes, 10:45–11:05)

You'll do a small piece of work from start to finish without leaving VS Code: fix a bug with the debugger, set the repository up for your team, and open a pull request.

Work in the `vscode-de-workshop` repository you cloned this morning. Work on your own, but ask your neighbour before you ask the trainer.

**You're done when** your pull request exists on GitHub and `python pipeline/late_fees.py` prints the expected output below.

---

## Task 1: Make a branch (1 minute)

Click the branch name (`main`) at the left of the Status Bar, choose **Create new branch...**, and name it:

    fix/late-fees-<your initials>

for example `fix/late-fees-jd`. The bug you fixed together in the debugger session comes with you onto the branch.

## Task 2: Find the second bug with the debugger (8 minutes)

`pipeline/late_fees.py` now runs without crashing, but its answer is wrong. Run it in the terminal:

    python pipeline/late_fees.py

The totals look far too low. The **expected output** is:

    5656 rentals, total late fees £5,980.00
    Top five customers by late fees:
      Eleanor Hunt              £30.00
      Karl Seal                 £30.00
      Danielle Daniels          £29.00
      Jeffery Pinson            £28.00
      Neil Renner               £28.00

Find out why with the debugger, not by guessing:

1. Click in the margin to the left of the line `fees[name] = fee` to set a breakpoint (a red dot).
2. Open the **Run and Debug** view, choose **Python Debugger: Current File**, or press `F5` with `late_fees.py` open.
3. Each time it stops, look at `name`, `fee` and `fees` in the **Variables** pane. Press `F5` to continue to the next stop.
4. It stops thousands of times, so make the breakpoint smarter: right-click the red dot, choose **Edit Breakpoint...**, pick **Expression**, and type:

       name == "Eleanor Hunt"

   Now it only stops for her rentals. Watch what happens to her total in `fees`.

When you see the problem, stop the debugger (`Shift+F5`), fix the line, and run the script again until the output matches.

## Task 3: Install the company snippets extension (3 minutes)

The repository includes a small extension, as a company might hand one out: `extensions/df-pagila-snippets-0.1.0.vsix`.

1. In the Explorer, right-click `df-pagila-snippets-0.1.0.vsix` and choose **Install Extension VSIX**. (Or: Extensions view > `...` menu > **Install from VSIX...**)
2. Create a new file, `pipeline/db.py`.
3. Type `df-engine` and press `Tab`. You get a `get_engine()` function that reads your `.env`, the same code you wrote by hand in Python for Pipelines.

## Task 4: Recommend extensions to your team (3 minutes)

Anyone who clones the repository should be offered the same extensions you use.

1. Press `Ctrl+Shift+P` (`Cmd+Shift+P` on Mac) and run **Extensions: Configure Recommended Extensions (Workspace Folder)**. VS Code creates `.vscode/extensions.json`.
2. Fill in the list with the extension IDs. Find an ID on the extension's page in the Extensions view, next to its name, or right-click the extension and choose **Copy Extension ID**:

   ```json
   {
     "recommendations": [
       "ms-python.python",
       "ms-toolsai.jupyter"
     ]
   }
   ```

3. Add one more extension you'd want your team to have, from this morning's list.

## Task 5: Commit, push and open a pull request (5 minutes)

1. Open the **Source Control** view (`Ctrl+Shift+G`). Click each changed file to see its diff before you stage it. You should see `late_fees.py`, `pipeline/db.py` and `.vscode/extensions.json`, and **not** `.env`.
2. Stage the files (the `+` next to each, or next to **Changes**), write a message such as `Fix late fee totals; add db.py and recommended extensions`, and select **Commit**.
3. Select **Publish Branch**.
4. On GitHub, open your fork and select **Compare & pull request**.
   **Check the base repository.** On a fork, GitHub sets the base to the original repository. Change it to **your own fork**, with base `main`, before you select **Create pull request**.

---

## Stretch: resolve a merge conflict

A colleague has raised the late fee on a branch called `rate-change`. Bring their change into your branch:

1. `Ctrl+Shift+P` > **Git: Merge...** (it may show as **Git: Merge Branch...**) > choose `origin/rate-change`.
2. `late_fees.py` now has a conflict. Open it and select **Resolve in Merge Editor**.
3. The two versions of the `LATE_FEE_PER_DAY` line are side by side. Accept the colleague's new rate, keep the comment that makes most sense, and select **Complete Merge**.
4. Commit and push. With the new rate, the total becomes **£8,970.00**.

If you get stuck, the menu entry **Git: Abort Merge** puts everything back as it was.
