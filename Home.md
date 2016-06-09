## **Welcome to the wiki for MovieBot5000!**
#### my second project in the Udacity Android nanodegree program
After the screenshots is a section with my thoughts and some usage/technical notes.    
       
         !!!! ANYONE RUNNING THIS APP: YOU NEED TO HAVE A THEMOVIEDB.ORG API KEY !!!!    
         They are free and require minimal info to sign up, only requires a username and email address.   
         If you want to sign up: https://www.themoviedb.org/account/signup
    
         After signing up, go to account and click the API link, there you will find your key.    
    
         You need to put the key in your computer's user directory 'gradle.properties' file.     
         On my PC, this was located in [user home]\.gradle\gradle.properties     
         If this file does not exist, you must create it.     
         Finally, you need to add the following line: MyMovieDbApiKey="[your personal api key here]"    

         This is the line in the build.gradle file that will inject your key into the code:
         it.buildConfigField 'String', 'THE_MOVIE_DB_API_KEY', MyMovieDbApiKey

### Phone screenshots
![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wX2d5R0VkYVV4UEk)
_Above Left_: ActivityHome hosting FragmentMovieFiltersSpinner and FragmentMovieGrid, _Right_: genre spinner dialog

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wT3lBTlZWa1JDZlU)
_Above Left_: ActivityMovieDetailsPager hosting FragmentMovieDetails with FloatingActionButton indicating 'saved favorite', _Right_: ActivityMovieDetailsPager mid-swipe between ViewPager fragments

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wLU9oV3BsRUdDSFE)
_Above Left_: ActivityMovieDetailsPager hosting MovieDetailsFragment (Pulp Fiction), _Right_: share dialog to share a link to a video

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wakxkZGRoLUpZSE0)           
_Above_: ActivityHome hosting FragmentMovieGrid and FragmentMovieFiltersSpinner

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72weVVSN1VQVHRJRm8)        
_Above_: ActivityMovieDetailsPager hosting FragmentMovieDetails (King Kong)

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72weFA1TTVreFlFY00)        
_Above_: ActivityFavorites hosting FragmentMovieGrid showing user's favorite movies, available without internet

### Tablet screenshots
![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wWkFXb0ZkWVcxMGc)        
_Above_: ActivityHome hosting FragmentMovieFiltersSpinner and FragmentMovieGrid (left pane), and FragmentMovieDetails (right pane), the toolbar above the left pane is also the support action bar, the FloatingActionButton in the right pane indicates the movie is NOT currently saved as a favorite

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wNVVPOW9oU09XcUU)        
_Above_: Same as previous but with different filter selections

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wZTNPaUc3ekhFUE0)        
_Above_: Same as previous, right pane shows video (click thumbnail to watch video in YouTube web or app) and icon to click to share the video link

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72waVBYMlpYV3lpVHM)        
_Above_: ActivityFavorites hosting FragmentMovieGrid (left pane) and FragmentMovieDetails (right pane), available offline

![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wdTVpb2Y4ZzJrcWc)        
_Above_: DialogFragmentFavoritesSortby showing different ways user can sort their own personal favorites selection, available offline

### Activity/Fragment diagram
![](https://drive.google.com/uc?export=download&id=0B8gBPER4i72wa2FUUnRsTUh5cjA)        
_Above_: Basic fragment bossing diagram
        
        
### Usage Notes
**Home Screen**    
When first started, MovieBot5000 will show an arrangement of the most popular movie posters, with no additional filtering.  The list of movies can be updated by changing the filters above the movies.  Clicking on a movie shows the details of that movie.  Note that it is possible to select movie filters that are too restrictive, and no movies may be found.  If this happens a message will be shown.  The toolbar menu can be used to see your Favorite Movies collection.  Note that you can still view your favorite movies even if you have no internet connection.
    
**Details Screen**    
_Note that the following applies only to phones and smaller devices, the tablet usage notes are very similar but without any mention of the ViewPager swiping._    
While viewing movie details, SWIPE left or right to browse between the other movies in your list.  Click on the floating action button (the circle with the star in it at the bottom right of the screen) to add or remove a movie from your favorites.  Note that the button fades in and out as the details view is swiped up and down.  If a movie has any videos, you can click the video thumbnail image to watch the video.  Next to each video is a share button, just click it to send a link of that video to a friend.  Click the button labeled Show All Credits to see a scrollable list of all the credits for a movie.  Unfortunately I had to get this project done, so I limited the number of credits to four when viewing favorite movie details, but at least you still get to see the images for those four cast members when offline.  Note that some movies have no videos, and some have no reviews.
     
**Favorites Screen**    
The app will start on this screen if it detects that there is no connection available to themoviedb, AND if you have at least one favorite saved.  You can also navigate to the Favorites Screen by choosing it from the toolbar menu in Home Screen.  Just like in Home Screen, simply click a movie thumbnail to view it\'s details.  Clicking UP from here will take you back to Home Screen.

### Technical Notes
MovieBot5000 was the second serious attempt I have made to write an Android app.  Just like I did in my first app, I decided I should make it better and more useful than the basic requirements laid out in the project rubric.  I also wanted to make it intuitive, and to try very hard to make it behave like a professional app.. in short, I wanted to create something I could be proud of.  I put a lot of effort in commenting and documenting my code, it's something I am very particular about, please feel free to browse through it for a much more detailed explanation of all the meaty parts of my app.  If you are running this app from Android Studio, use 'N8LOG' to filter the logcat output, if you want to see the basic inner workings of my app.    
     
I am mostly happy with the way this app turned out; however there are a few things I would change if I had infinite time.  First, the adding and removing of favorites is not robust enough.. ie if you rapidly click the FAB favorites button, one of the images may not end up being saved to the local device.  I believe I need to write a customer executor for Picasso, because as I understand it, the default Picasso singleton instance only uses 3 threads. Either that or maybe just prevent further clicks from doing anything while the last click is still executing.  Similarly, I had trouble getting Picasso to download a bunch of images to save locally, like when a movie has 70 credits and each one has an image, Picasso just wasn't handling it well.  I am ashamed to admit that I just limited the number of favorites credits to 4.   
       
The other big-picture design mistake I made was relying too heavily on the sqlite database.  In stage one of this app  I used a singleton to manage almost all the data.  This worked rather well I thought.  After reading up on the use of singletons, it seemed to me they are rather controversial (at least on StackOverflow), so I decided to avoid using them entirely.  I regret that.  Constantly querying the db through the ContentProvider is just kind of clunky, and slower.  I should query and update the db as infrequently as possible, like when new movie data comes in from an API fetch, or when populating the movie grid.  Ironically I ended up passing a list of movieIds around between the fragments anyway, and it would have been nice if I just had a single class to keep track of all the currently displayed movies, and their data.

### Third Party Libraries Used
[Picasso](http://square.github.io/picasso/)     
[Butterknife](http://jakewharton.github.io/butterknife/)

### Design Highlights
* added movie filter options that update the movie list in real time: genre, rating, and release date
* arrays that back the spinners for genre and rating are programmatically updated each time the app is started from dead, this guarantees that the selectable list is up to date with themoviedb.org
* added credits with thumbnail images of each cast member
* saved movie poster, backdrop, and the first four credits thumbnail images to local device storage, so that the app can be used to view favorites even without internet
* app startup logic starts the app in ActivityFavorites (as opposed to ActivityHome) if it detects that there is no connection to themoviedb.org server AND if the user has at least one favorite saved
* placeholder images are used everywhere Picasso is used to insert an image into the layout, which (in my experience) keeps GridView happy and less glitchy, and also makes the UI look nicer when a particular cast member does not have a thumbnail image
* redundant network calls are minimized, two examples: rotating the device does not just fire off another async task to fetch data from themoviedb.org, and changing a movie filter setting to the same setting (ie clicking the same genre twice in a row) will not fire off another async network fetch task
* saves your last app 'state': app keeps track of your last selected favorite and non-favorite movie, and if possible, will show you the same movie even after the entire process has been killed off by Android
* in tablet mode, the second pane (the details view) will never start 'empty': first it will try to show your last viewed movie, but if it can't (because perhaps the user removed that movie from their favorites list and never selected another), it will show the first movie in the grid
* implemented a ViewPager in phone mode, allowing the user to swipe left and right to go through all the details views of all the movies that were in their grid, both for favorites and non-favorites
* I am aware that there are 3rd party tools that can be used to make content providers, but I needed the experience, so I wrote my own database contract class and content provider
* sqlite database uses four tables to keep track of movie data: movies (each record is constrained to be unique based on the movieId), credits, reviews, and videos (no unique constraint on the last three tables)
* Loaders are used to query the db
* custom FloatingActionButton.Behavior class that fades the FAB in and out as the details layout is scrolled
* ActivitySingleFragment is a base class I used to reduce some repeated fragment transaction code, subclassing activities can choose what fragment it should display, and if desired, what layout it should use

### Attention to Details
* custom 9 patch image is used to animate the movie filter spinners, which match the color scheme of the app
* split toolbar in tablet mode: the toolbar above the movie grid is set as the support action bar, while the toolbar above the movie details pane is used to show the movie title and tagline
* loss of internet while using app displays an appropriate message to user, as opposed to just showing a blank screen
* movie details sections that contain no data are stripped from the layout, for example if a movie has no reviews associated with it, the entire reviews section is removed from the screen
* app goes to full screen in phone landscape when viewing movie details or the full credits list, which I thought worked well, especially considering how easy it is to swipe left and right with the ViewPager
* if a movie lacks a tagline, the title is centered in the second pane toolbar, because otherwise it looks off center
* the array that is used to populate the release date filter spinner is computed every time the app starts from dead, and it auto updates to include the current year as needed