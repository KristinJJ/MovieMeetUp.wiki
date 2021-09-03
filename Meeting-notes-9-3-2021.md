# What we Did
* Deployment
* Optimization
  * Certificate Manager
  * S3
  * Route 53
  * CloudFront
* Authentication
  * Cognito
  * JWT
  * AuthGuard
  * AuthService
* TopNav

# Discussion
* Deployment
  * Github Actions
  * Troubleshooting
  * Added custom error message
* Prod vs Dev 
  * Github
  * Cognito
* Demo 
* Tie breaker

# Next Steps
* Cognito Prod vs Dev
* BUGS 
  * TopNav is showing when not logged in on the Intro page
  * When making multiple events, movies stack (need to clear the array!)
  * Back button on Home page allows Users to sign-in without logging out 
* UX/UI
  * Color for movie card background
  * Make movie cards taller
  * View for tied movies
  * View for no User rankings submitted
  * Home page table view for Host 
    * Get rid of Final Rankings buttons
    * Create buttons for invite emails
    * Display how many users have voted
    * Display names of users who have voted
  * Not all movie titles fit under movie cards
  * SASS - custom theme
* Optimization
  * New Events are not showing on the Home page unless refreshing
  * Update getMovieEvents Lambda to QUERY
* DEMO