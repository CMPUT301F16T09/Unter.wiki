# Terminology

User: Either a rider of a driver, each with their own user profile.

Rider: Someone requesting rides from drivers.

Driver: Someone providing rides to riders. 

User Profile: Contains the username, name, email and phone number of a user.

Trip: The act of a driver transporting a rider to the established start and end locations.

Estimated Fare: System generated amount suggested for a trip between two valid locations. 

Displayed Fare: The fare displayed on a request is not necessarily the estimated fare as the rider is able to edit this amount before creating the Ride Request. 

Valid Location: Must be within city limits and exist in the map. 

Start Location: A street address inputted by the rider to indicate where they wish to be picked up.

End Location: A street address indicating when a trip will be complete.

Ride Request: A posting made by a rider that will be visible to Drivers indicating the start and end locations and fare for a specific trip. 

My Requests: A list of Ride Requests that were created by a Rider and whom can view at any time.

Ride Offer: Driver Only action in response to Ride Requests to show that the Driver agrees to the given fare and trip plan. 

My Offers: A list of Offers made by a Driver whom can view the details of their offers at any time.

Status:  
	"Pending Driver Offers" : Rider has set up a request but no drivers have offered them a ride

	"Awaiting Approval" : Driver has sent out a ride offer to a specific ride request but the rider has not chosen them as the desired driver yet. This status is only visible to the driver.

	"Offer Made": Driver(s) have made an offer to a rider's ride request and the rider has to choose a driver. This status is only visible to the rider.

	"Awaiting Completion" : A driver has been selected by the rider and it is assumed the driver is on their way to pick the rider up from the start location.

Open Request: A ride request that has not reached the point of no return. Reflected by the "Pending Driver Offers" status and is visible to all drivers.

Completed Ride Request: A ride request is considered complete when the rider reaches their destination and completes their payment. 
Confirm Completion: A button the rider can press to indicate the ride request has been completed. The request can be discarded at this point.

Cancellation (of a ride request): Rider only action that can take place at anytime before the "point of no return."

Point of No Return: After a Rider has chosen a Driver, the trip is assumed to take place momentarily. Reflected by the "Awaiting Completion" Status. Drivers can continue to make Ride Offers before the "Point of No Return"

Choosing a Driver: A rider accepts a ride offer made by a driver. 

Fulfilling a request: After a driver is chosen, they must head out and meet the rider at the start location. 

Call Dibs : In the scenario where a Driver making multiple requests, the first rider to accept the Ride Offer has 'called dibs' on this driver and the driver will fulfill the ride request. This driver will no longer be available to be chosen in the other ride offers they have made. 

KeyWord: any arbitrary word the driver wants to search for in a list of requests 

Geolocation: location on the map 

Payment: Rider pays driver after the trip has been completed

Notification: Users are notified when there request/offer has been accepted

Offline Activity: requesting and offering rides while the user is offline. 
                  Drivers will be able to see MyOffers and see an outdated, offline copy of "Provide a Ride" which they can give offers while offline.
                  Riders will be able to see MyRequests and make new ride requests, while offline. These requests should show up in MyRequests with the status "offline" to indicate that the locations aren't validated yet.
             

Online Activity: requesting and offering rides while the user is online. 

Inconsistent Data: When Offline Activity is being pushed to the system but cannot be completed because the previous data has changed since the user was last online.

## Links of applications similar to Unter
>https://www.uber.com/?exp=hp-c <br>
>http://www.tappcar.com/ <br>
>http://beebom.com/apps-like-uber/
