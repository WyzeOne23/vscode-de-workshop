# Pre-work: set up VS Code before Monday 7 December

On Monday morning you'll move from JupyterLab to **VS Code**, the editor most data engineering teams (including Aviva's) work in, and try **GitHub Copilot**, an AI assistant that runs inside it.

Please do this set-up before Monday workshop starts. It takes about 20 minutes. If anything doesn't work, note what you saw (a screenshot of the error is ideal) and tell your trainer on Monday morning.

---

## 1. Install VS Code

You already have Anaconda Navigator, and it can install VS Code for you.

1. Open **Anaconda Navigator** and stay on the **Home** tab.
2. Find the **VS Code** tile. If it says **Install**, select it and wait for it to finish. If it says **Launch**, VS Code is already installed.
3. Once it is installed, close Navigator and open VS Code the normal way: from the Start menu on Windows, or from Applications on Mac. You don't need Navigator to open it again.
4. Check the version in VS Code: **Help > About** (Windows) or **Code > About Visual Studio Code** (Mac). If you see an update button or **Help > Check for Updates** offers one, install it, then restart VS Code.

**Mac**: press `Cmd+Shift+P`, type `shell command` and choose **Shell Command: Install 'code' command in PATH**.

**Windows**: you'll check the `code` command in step 3. If it isn't found, or the Install button in Navigator doesn't work, use the website installer instead. Download the **User Installer** from <https://code.visualstudio.com/download>. On the "Select Additional Tasks" page, keep **Add to PATH** ticked and tick both **Add "Open with Code" action** boxes.

## 2. Install two extensions

In VS Code, open the Extensions view (`Ctrl+Shift+X` on Windows, `Cmd+Shift+X` on Mac). Search for each of these and select **Install**. Check that the publisher is **Microsoft**.

- **Python** (installs the Python Debugger and Pylance with it)
- **Jupyter**

## 3. Set up the terminal

VS Code has a terminal built in. On Monday we use Bash, as in Friday's Linux session.

**Windows: make Git Bash the default, and let it find conda**
1. Open the Start menu, find **Anaconda Prompt** and open it. Type this and press Enter:

       conda init bash

2. Close the Anaconda Prompt.
3. In VS Code, press `Ctrl+Shift+P`, type `default profile` and choose **Terminal: Select Default Profile**. Pick **Git Bash**.
4. Close VS Code completely and open it again.

**Mac**: nothing to change. The terminal uses zsh, which the Anaconda installer has already set up for conda.

**Check it works (both).** In VS Code, open a terminal with **Terminal > New Terminal**. Type each line and press Enter:

    conda --version
    python --version
    git --version
    code --version

Each one should print a version number. If `conda` gives "command not found", go back over step 3.

## 4. Check your Python packages

In the same terminal, type:

    python -c "import pandas, sqlalchemy, psycopg, dotenv, pytest; print('All good')"

If it prints `All good`, you're done with this step. If it says `No module named ...`, install the packages and try again:

    pip install pandas sqlalchemy "psycopg[binary]" python-dotenv pytest

## 5. Sign in to GitHub and turn on Copilot Free

You'll use your existing GitHub account. Copilot Free costs nothing and needs no card.

1. In VS Code, look at the **Status Bar** along the bottom of the window. Hover over the **Copilot icon** and select **Use AI Features**. (If you've already signed in to GitHub in VS Code, it may say **Set up Copilot** instead.)
2. Choose to sign in with **GitHub** and follow the steps in the browser. Allow VS Code to access your account.
3. Back in VS Code, the Copilot icon should no longer show a warning.

**Check it works.** Press `Ctrl+N` (`Cmd+N` on Mac) for a new file, then press `Ctrl+K M` (`Cmd+K M`) and choose **Python** as the language. Type:

    def add_two_numbers(a, b):

and press Enter. Within a second or two, grey "ghost" text should suggest the rest. Press `Esc` to dismiss it, and close the file without saving.

**Please don't use Copilot Chat before Monday.** The free plan has a small monthly allowance for chat, and we need it for the workshop. Inline suggestions, like the one above, are fine.

## 6. Check your GitHub login works from VS Code

On Monday you'll clone a repository and push to it from VS Code. VS Code uses the GitHub account you signed in with in step 5, so there's nothing more to do, unless you normally push from the terminal with a different account. In that case, tell your trainer.

---

## Checklist

- [ ] VS Code installed and up to date, and `code --version` works in the VS Code terminal
- [ ] Python and Jupyter extensions installed (publisher: Microsoft)
- [ ] Windows only: Git Bash is the default terminal, and `conda --version` works in it
- [ ] `All good` from the package check
- [ ] Signed in to GitHub in VS Code, and a Copilot suggestion appeared
