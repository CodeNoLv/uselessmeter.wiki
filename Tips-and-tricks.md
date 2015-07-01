# Run shell scripts in Windows
* Open Cygwin Terminal
* CD to .sh file directory
* Execute `bash ./<your_shell_scriptname>.sh`
* If error shows '/r' at the end of the commands, open file with notepad++, find \r and replace \n and check "wrap around" and extended(\n, \r, \t...) options.
# Delete cache
* Open CMD at project root
* Execute for Production eviorment > `php app/console cache:clear --env=prod`

or

* Execute for Development eviorment > `php app/console cache:clear --env=dev`
[Reference](http://symfony.com/doc/current/cookbook/console/usage.html)