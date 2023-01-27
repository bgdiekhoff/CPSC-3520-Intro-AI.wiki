The 'cat' command in the *nix terminal is used to concatenate and display the contents of one or more files. It can also be used to create new files or to append the contents of one file to another. The command can be used in the following way:  
`cat [options] [file_name(s)]`

For example, to display the contents of a file named 'test2.txt', you would enter:  
`cat test2.txt`


## Flags and parameters  
### -n
The -n flag is an option for the 'cat' command that causes it to number each line of the output. This is useful when displaying the contents of a file, as it allows you to easily reference specific lines of the file. For example, if you wanted to display the contents of a file named 'test.txt' with line numbers, you would enter: 
`cat -n test.txt`

This would display the contents of the file with line numbers in front of each line, like this:


You can also use the command to concatenate multiple files and display the result, for example:  
`cat file1.txt file2.txt`