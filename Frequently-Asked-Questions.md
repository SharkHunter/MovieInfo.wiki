### How do I get to the Movie info?
> In the folder with your video files there is a virtual directory named "#--MOVIE INFO--#".  Select that folder and you should see a your list of filenames again as folders.  Select the folder and inside is an IMDB INFO folder.  Select the IMDB INFO folder to see the information items that you selected in the configuration file.

***
### Why is the #--MOVIE INFO--# folder empty?
> Make sure you have placed the MOVIEINFO.conf file in the UMS source code directory.  On Windows this is usually in the Program Files(x86)\Universal Media Server\ folder.

***
### How does the IMDB plugin look up the information?
> It takes the filename and scrubs out the values from the _Filter=_ item in the configuration file then does a google search with those values against the IMDB website for titles.  Right now the search is often returning odd results if it is trying to search with garbage from the filename.  The plugin will return the information from the first result in the list which normally should have been the one most likely to match the movie in question.
> If the filename based search does not return any results, the plugin will try a second search with the directory name.

***
### Why was there no IMDB Info folder after I selected the filename?
> A live search is conducted when the file name is selected from inside the MOVIE INFO folder.  The IMDB Info folder will only appear if the search described above returns a result and does not generate an error.