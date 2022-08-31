# Intro
As shown in the user stories document, for the program to meet the minimum viable product, a user must be able to save their repertoire of tunes between different running of the program.

It has been decided that the best way to do this is to save the lists and tunes to a file, and to read that file back in on the next run of the program.
This document will lay out how this has been implemented.

# Repertoire method 
While the program is running, the user's repertory will be stored as on object called Repertoire. This object contains attributes for the master list, and the other lists in the repository.

The master list is a list of all the tunes in the repertoire. A tune cannot be in another list and not the master list, and all tunes in other lists point to the objects stored in the master list. This reduces the number of duplicate objects.

This object is responsible for saving and loading the repertoire from the disk


# File Organization
The user's piping repertoire will be stored in files with the custom extension .prl

Each file will contain one piping list, and all the tunes in it

There is a special default piping list, containing all the tunes added to the program. This enables the functionality of tunes being able to exist outside lists.

A list file will have the following structure:<br/>
`N:<nameOfList>/n                                                    //other metadata may be added with later features`<br/>
`N:<nameoftune>T:<TIMESIGS>S:<STYLE>L:<SheetMusicLocation>"/n`<br/>
`N:<nameoftune>T:<TIMESIGS>S:<STYLE>L:<SheetMusicLocation>/n          //new line for every tune on the list`

* A capital letter followed by an : designates an attribute
* a string enclosed in <> represents the content of the attribute
* /n is the end of a line


# Load()
## What it does
The file directory will first be searched for the master list, and a blank one created if not found. The tune objects for all the tunes will be created and added to the repertoire attribute.

If a master list has been found, the rest of the list files will be loaded in and the list items created and saved to the program as above.

## Error prevention
* If any file has a defect that doesn't fit the format, that file will be removed.
* If a list contains a tune that is not in the master list, it will be removed
* Reporting of errors to be dealt with when UI is made in a later iteration


# Save()
## What it does
All the lists stored in the repertoire attribute will be written to files.

Repertoire directory assumed to exist beforehand. It is responsibility of Load() method to ensure it exits, as you load first on program start before saving

Ability to save individual files when they are changed to be added later


## Error prevention
* If file cannot be saved, user is notified
* If Directory does not exist, it will be created
* If Master file does not exist, it will be created
* All files in directory are removed and re-written (may change later)
* any unrecognized files are removed