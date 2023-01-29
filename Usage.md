<h3>Mandatory part</h3>

open a terminal window in the project directory
~~~
$> make
~~~
for mandatory part you can execute commands like
~~~
$> bin/pipex "infile" "command1" "command2" "outfile"
~~~
and you can find the output in the outfile exist in the root directory of the project

<h3>bonus part</h3>

open a terminal window in the project directory
~~~
$> make bonus
~~~
for bonus part you can execute commands like
~~~
$> bonus/bin/pipex "infile" "command 1" "command 2" ... "command n" "outfile"
~~~
and you can find the output in the outfile exist in the bonus directory

<h3>Cleaning</h3>

to delete object file
~~~
$> make clean
~~~

to delete object files and executable file

~~~
$> make fclean
~~~