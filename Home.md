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
While viewing movie details, SWIPE left or right to browse between the other movies in your list.  Click on the floating action button (the circle with the star in it at the bottom right of the screen) to add or remove a movie from your favorites.  Note that the button fades in and out as the details view is swiped up and down.  If a movie has any videos, you can click the video thumbnail image to watch the video.  Next to each video is a share button, just click it to send a link of that video to a friend.  Click the button labeled Show All Credits to see a scrollable list of all the credits for a movie.  Unfortunately I had to get this project done, so I limited the number of credits to four when viewing favorite movie details, but at least you still get to see the images for those four cast members when offline.  Note that some movies have no videos, and some have no reviews.
     
**Favorites Screen**    
The app will start on this screen if it detects that there is no connection available to themoviedb, AND if you have at least one favorite saved.  You can also navigate to the Favorites Screen by choosing it from the toolbar menu in Home Screen.  Just like in Home Screen, simply click a movie thumbnail to view it\'s details.  Clicking UP from here will take you back to Home Screen.

### Technical Notes

 
