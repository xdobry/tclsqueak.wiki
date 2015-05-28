Tclsquak uses own (not file based) code repository. 
Indeed it is sql repository (per default sqlite).
It works perfectly local but it lack functionality for distributed team work and merging.
So there was big need to integrate with file based repositories like git.

So I decided to map the repository structure to file structure.
The main idea is to create one file for every artifact.
And also meta files for additional information.

This way the complete Tclsqueak repository results ~9000 files. The files are mostly very small
and git seems to have no problem with it.

After I have made it I have looked at big brother smalltalk. How they do it.
And indeed they do exactly the same and found structures from pharo project (squeak fork)
https://github.com/pharo-project/pharo-core
The smalltalker even creates a standard file structure for such file based repositories
https://github.com/CampSmalltalk/Cypress

If the smalltalker is doing it it is not bad.
Anyway I do not need program something like Monticello.

Now TclSqueak can produce file based repo.
All git stuff I do manually.

What I miss
* Update sql based repo from file repo. It should work only on sql level the code should be similar to
IDEFileRepoToSqliteRepo but first check if there is a difference.
* Nice would be a diff browser which let you first show the differences and when copy them update them.
* Some git support (for git add, git commit, git push, git pull)
* I am not sure if the TclSqueak needs be aware of git commits and only update from commit information
or It need also to check the change origin

## Visions

I seems that every language or project has own component repository 
* Tcl Tea
* Perl Cpan
* Ruby Gems
* Squeak (Monticello, SqueakSource)

Very important is the possibility to easy install/uninstall components in runtime.
What about using github for it.
The project needs only to be in some standardized format and there also need be somewhere a list
of all available projects.
This point is so good also the problems with quality. Perhaps can some kind of github tagging be used
to get all of such projects.
It seems that smalltalker are going to do it with the Cypress.
Anyway is it possible to use Cypress also for TclSqueak (is it language neutral)?
