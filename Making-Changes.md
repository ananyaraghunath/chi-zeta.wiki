### Workflow
To make changes to the website you need to commit changes to the master branch. While developing it is best to make a new branch that is named after the update or change. For example, if you are updating some links you can title the branch 'updating links' or if you are adding more brothers you can title it 'adding new brothers'. This way no big mistakes make it through to the live version without being checked over.

You can use any text editor to make the changes but if you need a starting place Atom is a good one that is very simple to use. After making changes you can commit the files and then push them to your branch. Then you can create a pull request with the master to push your changes to the live site.

### Getting Started
This website is built with Jekyll, a static site generator. In other words it takes files with markdown and renders them into basic html pages. It can do a bunch of cool things like compile Sass, include logic statements and loops, and a lot more. This hardly scratches the surface of what is possible but you get the point.

First thing you want to do is clone the repository to your local machine.

`git clone https://github.com/ymsimei/Chi-Zeta.git`

Then navigate into the directory.

`cd Chi-Zeta`

Now that we are inside the directory you can host a local version of the site with Jekyll.

`bundle exec jekyll serve`

In your browser, navigate to localhost:4000. You should see your own version of the site. From here you can open the folder containing this repository inside of your favorite editor.

When you are done making changes you can stage all updated files using Git.

`git add --a`

Then put your staged files into a commit.

`git commit`

Finally you can push your changes to the branch.

`git push`