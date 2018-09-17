### Workflow
To make changes to the website you need to commit changes to the master branch. While developing it is best to make a new branch that is named after the update or change. This way no big mistakes make it through to the live version without being checked over.

You can use any text editor to make the changes but if you need a starting place Atom is a good one that is very simple to use. After making changes you can commit the changes and then push them to GitHub. Afterwards you can merge the development branch with the master to push the changes to the live version.

### File Structure
This website is build with Jekyll, a static site generator. In other words it takes files with markdown and renders them into basic html pages. It can do a bunch of cool things like compile Sass or include logic statements and loops. This hardly scratches the surface of what is possible but you get the point.

If you don't have Jekyll installed already you can do so using a command in terminal.

`$ gem install bundler jekyll`

That should install all the necessary packages for you. Then you just need to navigate into the folder of the version of the website on your computer, known as the local repository. Then type the following command to have Jekyll run the website locally on your computer.

`$ jekyll serve`

This will host the website on a specific port that should be listed in the log after launching it. This log will let you know of any issues that Jekyll can find. Most of them deal with missing files or incorrect syntax so it is very helpful.