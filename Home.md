The controller application is responsible for the orchestration of all the services that the app concerns.
It includes an adapter layer.

	@WebMethod List<Park> getAllParks();
Returns the list of parks with all the parks present in the DB.

	  @WebMethod List<Park> searchParks(String name);
Returns the List of parks that satisfy the search algorithm implemented on the DB side of APP1

	  @WebMethod Park searchPark(Integer id);
Returns the PARK with the given ID

	  @WebMethod List<Shed> getAllSheds();
Returns the list of all the sheds present in the database

	@WebMethod List<Shed> searchSheds(String name);
Returns the List of sheds that satisfy the search algorithm implemented on the DB side of APP1

	@WebMethod Shed searchShed(Integer id);
Returns the SHED with the given ID
	
	@WebMethod Integer registerUser(User user);
Register a user in the System. Returns it's generated ID

	@WebMethod List<User> getAllUsers();
Returns all the users in the system.

	@WebMethod User searchUser(Integer userId);
Returns the user with the given ID

	@WebMethod List<User> searchUsers(String name);
Returns the list of users by the search algorithm implemented in the APP3

	@WebMethod void setUserPreference(Integer userId, boolean parks, boolean sheds);
Set the user preferences (Park/Shed)
	
	@WebMethod void postReview(Integer userId, Review review);
Add a new review into the system.

	@WebMethod List<Review> getParkReviews(Integer parkId);
return all the reviews of a given park by its ID.

	@WebMethod List<Review> getShedReviews(Integer shedId);
return all the reviews of a given shed by its ID.

	@WebMethod List<Review> getUserReviews(Integer userId);
return all the reviews written by a given user by its ID.

	@WebMethod void addVote(Integer userId, PlaceVisited visited);
Add a new vote (visit) into the system

	@WebMethod Double getParkVote(Integer parkId);
return the vote % 0-1 of a given park by its ID.
	@WebMethod Double getShedVote(Integer shedId);
return the vote % 0-1 of a given shed by its ID.
	
	@WebMethod Suggestion getSuggestion(Integer userId);
return a set of suggested places for a given user.
Suggestion contains also weather obtained from an external source.
Weather Source uses the REST protocol

# OpenWeatherMap
For a complete description of the weather API
[https://openweathermap.org/forecast5](https://openweathermap.org/forecast5)
Weather is obtained in JSON form and mapped to it's relative entities
Entities have been automatically generated from a sample JSON response.

# Suggestion
	List<SuggestedItem> suggestedItems;
The list of suggested items, usually 5.
	String message;
The message for tomorrow, this is based on the weather forecast

# Suggested Item
	Park park;
Suggested Park entity
	Shed shed;
Suggested Shed entity
	String reason;
Reason for this suggestion
	The suggestions are based on 3 factors:
	Randomly biased/weighted on interests
	Popular locations with good votes
	Based on similarities with the reviewed or liked location of the user. Similarities are calculated base on location, overlapping of "comuni" and altitude.