## **Welcome to the wiki for MovieBot5000!**
#### my second project in the Udacity Android nanodegree program
After the screenshots is a section with my thoughts and some usage/technical notes.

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
MovieBot5000 was the second serious attempt I have made to write an Android app.  Just like I did in my first app, I decided I should make it better and more useful than the basic requirements laid out in the project rubric.  I also wanted to make it intuitive, and to try very hard to make it behave like a professional app.. in short, I wanted to create something I could be proud of.  If you are running this app from Android Studio, use 'N8LOG' to filter the logcat output, if you want to see the basic inner workings of my app.    
     
I am mostly happy with the way this app turned out; however there are a few things I would change if I had infinite time.  First, the adding and removing of favorites is not robust enough.. ie if you rapidly click the FAB favorites button, one of the images may not end up being saved to the local device.  I believe I need to write a customer executor for Picasso, because as I understand it, the default Picasso singleton instance only uses 3 threads. Either that or maybe just prevent further clicks from doing anything while the last click is still executing.  Similarly, I had trouble getting Picasso to download a bunch of images to save locally, like when a movie has 70 credits and each one has an image, Picasso just wasn't handling it well.  I am ashamed to admit that I just limited the number of favorites credits to 4.   
       
The other big-picture design mistake I made was relying too heavily on the sqlite database.  In stage one of this app  I used a singleton to manage almost all the data.  This worked rather well I thought.  After reading up on the use of singletons, it seemed to me they are rather controversial (at least on StackOverflow), so I decided to avoid using them entirely.  I regret that.  Constantly querying the db through the ContentProvider is just kind of clunky, and slower.  I should query and update the db as infrequently as possible, like when new movie data comes in from an API fetch, or when populating the movie grid.  Ironically I ended up passing a list of movieIds around between the fragments anyway, and it would have been nice if I just had a single class to keep track of all the currently displayed movies, and their data.

 
