## High-fidelity prototype

Following iteration, this round FridgePrint began to incorporate functionality of the features outlined. This prototype was then evaluated to assess the interaction experiences FridgePrint aims to foster. 

To create an interactive and functional prototype, a web application was created so that it could be accessed on large touch devices (e.g. tablet computers, iPad) that reflect the size of the FridgePrint device that would be attached to the fridge door. 

![](https://github.com/anisa9/foodwaste-project/blob/master/Documentation%20Resources/HFP.png)

### Features & Functionality 

#### HOME PAGE
* #####	Recent Activity
   * Houses the notifications and reminders that FridgePrint provides to the users about housemate activity (e.g. adding item, commenting) and expiry.
  * Different people interact with the fridge and therefore notifications are made visible  to inform housemates of each other’s activity.
* ##### Expiring Soon
  * This tab includes the items that are in the ‘red’ category and are expiring in 1-2 days. In this way it makes it visible apparent to users as they walk past the fridge items that need to be attended to. This area uses bright colours, expanding animations and periodic sounds to alert the users with a warning sign and persuade and nudge their behaviours.
  * In this way it encourages users to engage with the expiry in the interface in that every time they walk past the fridge it will show them the impeding items. 
* ##### Most Wasted WatchList
  * Display the top items that were wasted(thrown out) the most last month so that housemates closely watch these items as they are likely to get wasted again. Users, when making consumption choices,  in addition to considering expiry dates, also consider foods that are wasted the most. This helps to track and therefore prevent the same food waste behaviours.
  * Providing an alert when the user has added an item to the fridge that is on the watchlist – as a reminder
  * Items that are on the watchlist multiple times begin to become visually darker to discern to users. 
*  ##### Today’s Notes
   * This section provides a place where the housemates can have a central and collective interaction and communication about the meal plans and use of items. It reflects the social practices that revolve around making meal and consumption decisions as a collective in a share house and integrates this into its reasoning. 
#### FRIDGE PAGE
*  ##### Category organisation: 
  * manage and track the items in the fridge with a display that reflects that of the actual fridge organisation by food categories for ease of use and incorporation within one’s lifestyle.
* ##### Expiry Dates
  * Track expiry dates by colour
     * Red: food item expiring in 1-2 days
     * Orange: food item expiring in <1 week
     * Green: food item expiry is > 1 week
  * Items are organised in the associated digital shelves by expiry – red to the left, and green to the far right. This reflects common habits identified from research that are present in pantry organisation and also that in grocery shops where fresher items are placed at the back to be used after the items that are of more importance and need to be used first.
  * Expiry dates are presented in a easy to understand format – DD/MM/YY can be too overwhelmed for items that are close to their expiry (red and orange) as users struggled to know how many days are left on them and didn’t have the time while prepping in the kitchen to calculate. Therefore, the approach used to the display of expiry dates is in the form: “expires in X days”, “eat within 6 days”, as this is easier for users to integrate and understand. 
  * Items once opened have a ‘new’ expiry in the form of ‘consume within 4 days after opening’. Considering this, for foods in the categories of Dairy, Meat and Other, the user when they select to ‘eat’ the item for the first time, also are ‘opening’ it which results in FridgePrint updating the expiry to so that is has to be consumed within 4 days. FridgePrint has a system in the back that would have these dates. 
*  ##### Ownership Tags
   * Coloured tags representing each of the housemates. Users can ‘tag’ food items they have a specific use for or are theirs. 
   * This ensures clear visibility of who’s item is what and whether they can use it.
   * If a user wants to use some of an item that is owned by another person, they have to comment on that item and ask. 
*  ##### Add Items to Fridge Inventory 
   * Items are added into the inventory for tracking through a simple process of a few clicks. Users select the items from the recently added pages (ensuring quick process) that reflects an interface similar to the Coles self-check outs which list elements – making it universally understood the process.
   * Then if required (based on the item), they may need to input an expiry date by voice to edit the current predicted expiry. After, they mark any items they added with an ownership if needed. 
   * FridgePrint considers the efficient use of expiry dates to reduce manual entry. It does so by having a system that has expiry dates pre-computed for certain food categories including: 
     * Leftovers - have 5-day expiry based on the fact that they should be consumed in a short period of time after cooked- 
     * Fruit & Vegetables – have pre-set expiry based on guidelines.
   * In this way, it reduces input by users, however users have the opportunity to ‘edit’ these dates if they feel the expiry is too short as such when they are adding the items. FridgePrint uses this method that is used by other systems where a user adds something, and the system computes based on a database and calculations and then outputs a result that is mostly accurate, but users have the chance to modify. In this way, not enforcing strong expiry dates also doesn’t put the user such as if the expiry is only one day off – as highlighted in user evaluations.
   * However, for items in the food categories of Dairy, Meat and Other, while the system calculates expiry based on predictions, the user is prompted to verbalise the expiry as these items are found to be more critical in terms of expiry and more variable.	
*  ##### Remove Items from Fridge Inventory 
   * Items are easily removed by either “throw” or “eat all” options. This removes the item from the system while also taking note of whether the user consumed the item. This statistic is then utilised in calculating the foodprint to provide the household of visual representation of their tracking over the month.
   * When users select “eat some”, the system takes this and notes that is has been consumed a bit and leaves the item in the system until it is finished (when a user either throws or eats it all).
*  #### FOODPRINT PAGE
   * Display of household food waste for the last month, displaying how many items and what was wasted by each member and the household as a collective. Visually ranking this for comparison to evoke responsibility and feelings to motivate behaviour change. 
   * This months goal section based on what foods they wasted the most – so have something to work towards
   * Last months message section – based on how well the household did in ‘saving’ food from the watchlist


## Overall Evaluation Feedback

-	Comments on need to provide context or labels as to what some colours and sections mean to serve as a reminder. In particular the expiry colours and also the different expiry categories in adding items – so that known what it’s doing.
-	The expanding expiring soon section with change of colour and movement was considered good by users. However, to reduce the amount of ‘flashing’ and make the expanding slower as some users thought it was too overwhelming and not something, they would like to see flashing all the time in the kitchen.
-	A user pointed out the confusion of the plus icon on the item to add ownership. They thought it was to change the image. Potentially now consider a worded label, however this was not a common issue that arose.
- Incorporation of some rules around the app - make apparent what the procedures if want to use item owned by someone else. 


## Key Considerations & Changes to be made in Response
-	Addition of information with clearer tooltips to provide context as to what the expiry auto added and manual meant. Likewise, rewording of labels and headings to allow for clearer understanding. ( for Today’s notes, mark mine, add sentence to Add Items, Recently Added)
-	Lessen the animations for the expiring soon to make it less overwhelming – reduce colour contrast and sound volume
-	Maybe consider same approach took to expiring soon items for the watchlist – if item is on the watchlist more times, the colour gets darker – visible sign and awareness.
- Likewise, incorporation of household rules to make apparent the procedures that should be followed - especially considering share houses where user's don't know each other well - to prevent issues with social relationships. 
