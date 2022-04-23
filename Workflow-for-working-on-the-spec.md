This is a collection of tips from David and Deyan on using git from the command line and working with the spec.

## Git workflow
You can either clone the repo with the command line:
```
git clone git@github.com:w3c/mathml.git
```
or fork the repo:
* In the upper right hand corner of `https://github.com/w3c/mathml`, there is a fork command. This creates your private copy of the repo which you would then clone. The advantage of a fork is that you can share your changes with others so they can see them before pushing them back to the repo.

After forking and cloning, you probably should link your copy to the original ("upstream"):
```
git remote add upstream https://github.com/w3c/mathml
```
When you start to work on something, especially if you only cloned the original, then you need to work on a branch so that people can compare what you have done to the original (which is `gh-pages`):
```
git checkout -b my-branch-with-changes
```
Before you start work on something, it is best to do the following:
```
git fetch upstream --all
git rebase upstream/gh-pages
```
This will get you in sync with the upstream version and minimizes conflicts down the line.
It is even more useful to do this rebase **immediately before** you push your changes back to github - which ensures the smallest necessary difference will show in the Pull Request interface.

You may need to resolve conflicts during the rebase, if so
do so in your text editor, then, `git add` the files and then
```
git rebase --continue
git push origin my-branch-with-changes
```
Try to avoid git merge unless absolutely necessary.

## Working and viewing the spec locally
The MathML 4 draft is marked up using respec markup, so the sources are "almost HTML" (also as a convenience the sources are also well formed XML, although respec does not require that) The respec JavaScript processes the "live" sources giving the HTML rendering as seen at github pages. To find out what is available, see [the respec manual](https://respec.org/docs/).

While editing it helps to have a local webserver. On windows you can use the built-in IIS server (which may be enabled from the start menu) and in general apache or any other server may be used. If you have python a simple webserver is available. From the mathml directory, run
```
python -m http.server 8080
```
Then view the draft at `http://localhost:8080/index.html` in your browser. Because there is MathML in the draft, using Firefox or turning on Chrome/Edge's MathML rendering is advised. To turn on rendering in Chrome/Edge:
`chrome://flags/#enable-experimental-web-platform-features` or `edge://flags/#enable-experimental-web-platform-features` and click on the button to enable the features.

## Working on the MathML notes
Working on the notes is similar to the above. The repository is at `https://github.com/w3c/mathml-docs` and the notes in particular are found in there at (surprise) `notes-on-mathml`.

Currently, working on the notes is very informal and PRs are not necessary.

The notes are in markdown and allow TeX for math.
