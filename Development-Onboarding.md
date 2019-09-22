# Onboarding

This is the onboarding for members who are new to the UC Berkeley IEEE web committee. This walkthrough will get a local version of ieee.berkeley.edu running on your local machine, and then will give you a few simple tasks to help you get accustomed with the web committee’s developmental workflow.

## Pre-requirements:

* sudo or admin access (for setup)

* The ability to work with some sort of a terminal

* Github account (send your username to the committee director(s))

## Setup

1. Install Node.js: https://nodejs.org/en/. Node is a server framework that is written in Javascript. 

2. Clone the Github repository: https://github.com/IEEEBerkeley/react-ieee. There are lots of online resources to learn Git, so if you aren't familiar with it try looking for resources online.

3. Once you clone the repository, navigate in a terminal to the directory, i.e. "react-ieee". Once inside, type "npm install" and press enter. Inside the project you just downloaded is a "package.json" file, which tells Node all of the libraries we are using. The npm install command downloads the right versions of these libraries for you.

4. Type in "npm start" and press enter. This should open a local version of the site in your browser, i.e. "[http://localhost:3000](http://localhost:3000)"!

## Setup development workflow

These steps are our development workflow. You should do this every time you want to make changes to our repository.

<table>
  <tr>
    <td>**command**</td>
    <td>**description**</td>
  </tr>
  <tr>
    <td>git pull origin master
</td>
    <td>Update your local repo version
</td>
  </tr>
  <tr>
    <td>git checkout -b my_first_branch
</td>
    <td>Create a new branch with a descriptive name
</td>
  </tr>
  <tr>
    <td>Now do whatever it is you need to do, from within my_first_branch.
</td>
    <td>All changes should be within this new branch
</td>
  </tr>
  <tr>
    <td>git commit 
</td>
    <td>Commit your changes periodically so you don't lose any progress. Make sure everything still works. Take screenshots where needed.
</td>
  </tr>
  <tr>
    <td>git push origin my_first_branch
</td>
    <td>Push your local changes within your branch.
</td>
  </tr>
  <tr>
    <td>git rebase -i origin/master
</td>
    <td>If needed, use this command to reword or combine your commits. If you use this step, you need to force push (`git push -f`) after successfully rebasing. 
</td>
  </tr>
  <tr>
    <td>Create a pull request.
</td>
    <td>Make sure to write a descriptive title, description, and include screenshots where needed. Please read the PR Formatting Guidelines on the Issue and Pull Request Formatting Page. Do not merge your own pull request.</td>
  </tr>
  <tr>
    <td>Delete your branch after the pull request has been merged.
</td>
    <td></td>
  </tr>
</table>
## Common Issues and Bugs
<ul>
  <li>Issues with Node.js</li>
  <li> </li>
</ul>

## Explore

In this section, we explore some parts the repository together. You should be on your own branch here, just in case something gets changed here. 

<table>
  <tr>
    <td>command</td>
    <td>description</td>
  </tr>
  <tr>
    <td>ls</td>
    <td>Notice how there are two directories, client and node_modules. 
node_modules is where npm will install packages to
client is where our website source code is

</td>
  </tr>
  <tr>
    <td>cd client
ls
</td>
    <td>We see src, public, and node_modules.

</td>
  </tr>
  <tr>
    <td>cd public</td>
    <td></td>
  </tr>
  <tr>
    <td>Open index.html in your preferred text editor

</td>
    <td>This source is the exact same as if you were to view the raw page source of ieee.berkeley.edu (in chrome, type "view-source:https://ieee.berkeley.edu//" into the search bar)

Line 29: <script src="../src/index.js"></script> tells us to look somewhere else

</td>
  </tr>
  <tr>
    <td>cd ../src

ls

</td>
    <td>Lots of *.js files!

</td>
  </tr>
  <tr>
    <td>Open App.js, Main.js, and index.js

</td>
    <td>Welcome to React

This walkthrough is not a React tutorial, so feel free to look through some of these links to learn how these files are relevant to each other, and so on:
https://reacttraining.com/react-router/
https://www.npmjs.com/package/react-router-dom
We also have a react textbook if you’re interested in learning more

</td>
  </tr>
  <tr>
    <td>cd assets

</td>
    <td>This is where all images, CSS, resources, etc, live
We’ll explore this soon!
</td>
  </tr>
  <tr>
    <td>cd ../views

</td>
    <td>Now we’re into the juice of our website!
All the react files are here

</td>
  </tr>
</table>


## Self Exploration (Challenges)

Do the following on your own branch (refer to the previous development workflow section). This section challenges you with a few tasks, to let you further self explore the repository!

1. Edit/add an officer image or links (https://ieee.berkeley.edu/about/leadership)

2. Edit the homepage text (https://ieee.berkeley.edu/)

3. Add an image to the banner (https://ieee.berkeley.edu/)

4. Add another sponsor to the sponsor page (https://ieee.berkeley.edu/industry/sponsors)

**Solutions:**

Solutions are in the solutions page.