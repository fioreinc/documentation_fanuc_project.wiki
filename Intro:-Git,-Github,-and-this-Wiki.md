# Why these tools?

Git is one of the most popular flavors of a Version Control System (VCS). A VCS simply tracks changes to files and lets you manipulate and query these changes. Spend anytime writing software on a large project and it will quickly become apparent there needs to be some way to track changes made to the code. This is the quickest and most direct way of understanding the history of the project and why certain design decisions were made. Think back to projects you have worked on where you or others have been writing code without a VCS. Inevitably files start to be named `try_*.`, `version12_final_*.`, `final_for_real_this_time_*.`, etc. you get the idea. Early on software developers found this really clogs up the wheels of development and so they created VCSs. Git is the most popular VCS currently. 

Github is website/community that allows users to host their git projects online. By doing this, they have created a huge community of users (GitHub reports having over 9 million users and over 21.1 million repositories) and have created the environment for collaboration on large open source projects such as the Linux kernel source tree with over 500,000 commits and over 5,000 contributors. By having an account on Github we have a space to easily view all of our projects, the history of those projects, and make use of open source projects such as ROS. All this from the same platform (Github) and using the same tool (git).

With every project on Github we have the ability to create a wiki. To gain some appreciation for the power of a wiki one simply needs to turn to Wikipedia. A wiki is a great way to create living documentation of a project. By living I mean, documentation that can be easily changed as the project changes. Think back to projects you have worked on where a prior team has a created a large printed report. As soon as the report is printed, it is out of date and no longer documents new changes to the project. Not only that, there isn't an inviting way to make changes. A wiki is different because it comes with tools to easily change it. This invites the user to take ownership of the documentation and truly use it as a tool. 

## Using Git

Git is blessed with an uncommon amount of places one can start to learn how to use git. On top of that, Github has wrangled up the best of the starting places: [Github's list of resources for learning git.](https://help.github.com/articles/good-resources-for-learning-git-and-github/) Start there. Learning git is extremely important for this project. I highly recommend [this interactive resource.](http://try.github.com/)

## Using the wiki

One of the easiest ways to see how wikis work is to click the edit button at the top of any page. This will take you to the raw text that makes up the wiki. There is a tab at the top that let's you preview what that raw text will be turned into. Flipping between the two will show you how things are done.

Next check out this documentation:
* [Wiki User Documentation](https://help.github.com/categories/wiki/)
* [Markdown Basics](https://help.github.com/articles/markdown-basics/)

The wiki is written in Markdown. Markdown is a very simple tool that turns raw text (what you see when you hit the edit button) into the beautiful page you are looking at. Checkout out the Markdown Basics link to learn more about Markdown.

### New pages

Wikis comes with a pages side bar. It simply sorts all the pages in alphabetical order. When naming new pages, follow this pattern: The word before the colon describes the type of page. The words after the colon should refer to the specifics of that page. In this way, we will group pages with a similar concept and make navigating the wiki easier. 

### Adding Images 

We are using a combination of Google Drive and Github Wiki to make tracking and updating images on this wiki painless. Using the fioreintern Google Drive account we can make diagrams, spreadsheets, word documents, etc. and publish them to web. For more information on this feature of Google Drive see [this YouTube video.](https://www.youtube.com/watch?v=eHVeMKlEk8A) After you publish some content to the web, Google Drive gives you a URL that you can embed in this wiki using the Markdown insert image syntax. 

The truly amazing thing about inserting content this way is that if you make changes to the Google Document then those changes are automatically pushed to the same URL you were given by Google Drive. In effect, the content on this wiki will be updated automatically. 

### Adding pdf files

Google Drive does not allow you to publish documents that are not a Google Document, such as pdf files. We use many pdf files in this project, mainly manuals containing specification of the hardware components. In the repository associated with this wiki we have a docs folder where pdf files are stored. In order to add or remove files from the repository, you must clone the [repository](https://github.com/fioreinc/documentation_fanuc_project.git) and manipulate it like you would in any other git repository. 

We can not link directly to the pdf files in the doc folder. So if you wish to reference a pdf file from the doc folder in the wiki, link the the folder containing it. Use something like `[docs folder](https://github.com/fioreinc/documentation_fanuc_project/tree/master/docs)` and then say the name of the file. 


 

