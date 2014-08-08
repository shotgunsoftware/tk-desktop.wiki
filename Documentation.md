# Introduction

The tk-desktop engine is an application to let you easily run your Toolkit apps.
It is a system tray based window that makes it easy to setup Toolkit, setup
Projects to be used with Toolkit, and access your Projects' pipeline (either
directly or by launching a 3rd party application in a pipeline aware way).

This doc is a technical document about how the desktop engine works.  If you are
looking for a setup guide for the desktop app, please see our documentation on
setting up your first project:

LINKBOX_DOC:57:Setting up your first Project

If you have already set up your first project and you are looking for help configuring
it to meet your needs, see our 'next steps' documentation:

LINKBOX_DOC:55:Beyond your first project

# Usage

## The system tray

When the application starts up it shows up as an icon in the system tray.  To show
the window, click the icon.  By default the window will be pinned to the system tray,
which means that if the window loses focus, it will automatically hide itself.

You can unpin the window by selecting "Undock from Menu" from the user menu or by
dragging the header away from the system tray.  When the window is unpinned it
will look like a regular window and will no longer hide itself when it loses focus.

While the window is undocked, you can hide it by clicking on the close button.
To show it again, click on the system tray icon.

## The project browser

<center>
<img src='project_browser.png' class='drop-shadow'>
</center>

The first main view of the app is the project browser.  Here you will see all the
projects in your Shotgun instance.  Your most recently accessed projects will be
listed first.

To see the commands you can launch for a project, click on the project, which
will bring you to the command launcher for that project.  To filter the projects
being shown, click on the magnifying glass to reveal the search box.

<center>
<img src='filtering_projects.png' class='drop-shadow'>
</center>

## The command launcher

Once you've clicked on a project you are taken to the command launcher for that
project.  This window will show whatever Toolkit apps are set up for the desktop
engine inside the project's configuration.  From here you can launch a command,
whether it is a custom tool or one of the built in tools, like the mutli-launchapp.

The command launcher can show the most recent commands you've launched so it is
easy to get at your most used tools.  It can also groups multiple commands under
a single button, which is useful for things like grouping multiple versions of
a 3rd party application together.

How commands are grouped, and what commands are collapsed together is completely
customizable.  See the documentation on the engine settings for details.

<center>
<img src='command_launcher.png' class='drop-shadow'>
</center>

## The console

You can launch the console from the user menu.  The logs from launching a project
are displayed here.  If you run into an error, the details of the error should
be shown here.

If you right click on the console, you are given a standard edit menu, allowing
you to select all of the text, copy your selection, or to clear the text in the
console.

<center>
<img src='console.png' class='drop-shadow'>
</center>

# Architecture

## Site configuration and Project configuration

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

When you click on a project, another python interpreter is launched in the
background.  This python interpreter is the one the project has been configured
to use and on startup will initialize the tk-desktop for that project.  That
instance of the engine will communicate back to the GUI what commands it can
launch.

When you click on a command, that background python process is responsible for
launching the command.  This makes it possible (for example) to have one project
running python 2.6 while testing python 2.7 on another project.