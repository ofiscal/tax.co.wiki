# Git and Github

Git is a version-control system. It's used mostly by coders but you could use it for any kind of text document. Git makes it easy to track when you changed what, keep alternate versions of things, and collaborate.

Github is a place where a lot of people keep their Git repositories.

[The Github website](https://github.com/) provides a friendly introduction to both.


# Python, iPython, and some Python libraries

tax.co is written in [Python](https://www.python.org/).

iPython is a browser-based development environment good for exploring data visually and creating pretty documents. Here is a list of [iPython shortcuts](https://www.webucator.com/blog/wp-content/uploads/2015/07/IPython-Notebook-Shortcuts.pdfa).

[SciPy](https://www.scipy.org/) is a collection of libraries handy for data science.


# Docker and DockerHub

[Docker](https://www.docker.com) is a container system for software. When someone builds a Docker image, anybody with Docker (regardless of what operatinig system they're running) can run that container and expect the same behavior.

[DockerHub](hub.docker.com) is a place where a lot of people keep their Docker images.


# Freeplane

[Freeplane](https://www.freeplane.org/wiki/index.php/Home) is an open-source application for mapping knowledge as a tree of foldable natural language objects (words, sentences, paragraphs) called |vertices". It is useful for organizing non-tabular information, such as plans, requirements, or how to use a dataset.

## Installing Freeplane

On Linux it is easily installed via apt; on other operating systems you'll probably have to download a binary or build from source.

## Making Freeplane cooperate with Git

Freeplane stores data in a verbose XML format, which can interact badly with a version control system. 

The problem is that by default, Freeplane saves a parameter in each vertex indicating whether the vertex is folded or not. Therefore simply viewing the document can appear to change the structure of the document, bloating the size of its history in Git.

The solution is easy: In Preferences, under "Save folding", select "Never". Now save those preferences: click "Save" at the bottom of the Preferences window, name the file something like "options", and leave it in the default path provided (which will be something like "~/.config/freeplane/1.6.x/"). Last, restart Freeplane.