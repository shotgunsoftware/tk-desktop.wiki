The tk-desktop engine is an application to let you easily run your Toolkit apps.
It is a system tray based window that makes it easy to get started with Toolkit,
setup Projects for Toolkit, and access your Projects' pipeline.

This doc is a short users guide for the Desktop app.  If you are looking to download
the Desktop app or for a guide on how to get started with Toolkit, please see our
documentation on setting up your first project:

LINKBOX_DOC:1:Setting up your first Project

If you have already set up your first project and you are looking for help
configuring it to meet your needs, see our 'next steps' documentation:

LINKBOX_DOC:55:Beyond your first project

# Architecture

## Site configuration and Project configuration


<center>
<img src='images/processes.png' class='drop-shadow'>
</center>

When you launch the desktop application, it will startup the tk-desktop engine
for your site configuration.  This configuration is usually automatically managed,
although it is possible to disable that behavior and take control over what
is in that environment.

One of the fundamental principles of Toolkit is that projects can be completely
isolated from each other.  This is usually done to make sure that changes made to
one project cannot adversely effect another project (possibly nearing delivery).
In order to offer this project isolation, the desktop engine makes sure that
whenever you are looking at the commands for a particular project, you will run
them in a separate python interpreter that has been initialized just for that
project.

When you click on a project, a python interpreter is launched in the
background.  This python interpreter is the one the project has been configured
to use and on startup will initialize the tk-desktop for that project.  That
instance of the engine will communicate back to the GUI what commands it can
launch.

When you click on a command, that background python process is responsible for
launching the command.  This makes it possible (for example) to have one project
running python 2.6 while testing python 2.7 on another project.
