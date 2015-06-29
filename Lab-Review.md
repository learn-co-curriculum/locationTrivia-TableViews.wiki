# locationTrivia-TableViews wiki

 JIM'S Review for iOS-0615 class: https://vimeo.com/131024274

 JOE'S Review for iOS-004 class: https://vimeo.com/119993001

* Create two Table View Controllers, embed the first one into a Navigation Controller. 
* Attributes Inspector within 1st TVC (Table View Controller), set the Table View Cell STYLE to "Right Detail"
* In that same area where you set "Right Detail", set an Identifier ("locations") so we can reference this particular protoype cell in our code later.
* Create two ViewControllers - FISLocationsTableViewController & FISTriviaTableViewController.
* Back to the storyboard, set the custom class of the TableVC's to the respective VC set in Step #3
* Option drag from the protoype cell in the first TableVC to the second one (which will represent the Trivia)

* Set the accessibility labels in code in viewDidLoad (For TEST purposes),
    ```obj-c
    self.tableView.accessibilityLabel = @"Locations Table";
    self.tableView.accessibilityIdentifier = @"Locations Table";
    self.tableView.accessibilityIdentifier = @"Trivia Table"; 
    self.tableView.accessibilityLabel = @"Trivia Table";
    ```

* Create Dummy Data, just copy/paste what I have below into viewDidLoad
* Provided with various methods to use when sublcassing UITableViewController.
* Need to implement the "numberOfRowsInSection" method.  This will produce the amount of rows in a particular section (which in this case there's only 1 section, we don't need to implement that method as it defaults to 1, you will see later where you will utilize sections')
* A certain of amount of items, how do we know how many we have?  We have our items/locations in this case inside of an array, what method would we call to see how many items are in this array? 

    ```obj-c
   return [self.locations count];
    ```

*   Next is implementing the cellForRowAtIndexPath.  Here (as you know) is where the cells DATA/INFORMATION is filled out.  We've already established the amount of cells (from the count above).  But we aren't creating EVERY SINGLE cell all at once.  As you've seen in lecture, you create a Table View Cell as follows :
     ```obj-c
     UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"locations" forIndexPath:indexPath];
     ```
 Important to note is making sure the Identifier matches your prototype cell.  AS WELL, we are not alloc/init'ing a cell (as you're familiar with alloc/init'ing objects you've made in previous labs).  YOU MUST use the dequeueResuableCellWithIdentifier" , it's not filling out EVERY SINGLE CELL all at once, this method gets called continuously as you scroll down.

* Grab out the location we want to use to FILL out the current cells info as this method is called.  A property on NSIndexPath contains the .row and the .section - as this method gets called, it is like enumerating through any other loop you're familiar with as in for (int i = 0 ; i < 3 ; i++) i in this case is able to be used in this for loop example, think of the .row property on NSIndexPath in the SAME WAY.  The first time this method is called, .row is 0, the second time .row on indexPath is 1 and so on and so on.  With this info, we can grab the appropirate data from our ARRAY holding the locations as such.
    
    ```obj-c
    FISLocation *currentLocation = self.locations[indexPath.row];
    NSUInteger amountOfTriviaItemsInLocation = [currentLocation.trivia count];
    ```
 Since we setup our prototype cell as "right detail" we can access the textLabel and detailTextLabel here in in this method.  Since we have a location in hand now, we will use that info to set the textLabel and detailTextLabel.text properties.

    ```obj-c
    cell.textLabel.text = currentLocation.name;
    cell.detailTextLabel.text = [NSString stringWithFormat:@"%ld", amountOfTriviaItemsInLocation];
   ```

* After all of this, we will "return cell" as we filled it out to our liking with the specific location object in hand.

*   In the prepare for segue method which we want to UNCOMMENT, we want to access the tapped cell.  We can do this in two ways, accessing the info sent in through Sender (which here is a UITableViewCell *) or we can use a method on self.tableview indexPathForSelectedRow

    ```obj-c
    NSInteger selectedIndexOfTappedCell = [[self.tableView indexPathForSelectedRow] row];
    FISLocation *chosenLocation = self.locations[selectedIndexOfTappedCell];
   ```

    ```obj-c
    FISTriviaTableViewController *destVC = segue.destinationViewController;
    destVC.trivia = chosenLocation.trivia;
    ```

***Code to copy and paste:***
```obj-c
- (void)generateTestData {

FISLocation *jimsHouse = [[FISLocation alloc] initWithName:@"JIM TOWN"
Latitude:@40.7127
Longitude:@74.0059];

FISTrivia *jhTrivia1 = [[FISTrivia alloc] initWithContent:@"Won sexiest Mayor 5 straight years."
Likes:100];
FISTrivia *jhTrivia2 = [[FISTrivia alloc] initWithContent:@"Most Italian restaurants in the world."
Likes:5];

[jimsHouse.trivia addObjectsFromArray:@[jhTrivia1, jhTrivia2]];


FISLocation *tomsHouse = [[FISLocation alloc] initWithName:@"Tom Town"
Latitude:@25.1971
Longitude:@55.2741];

FISTrivia *thTrivia1 = [[FISTrivia alloc] initWithContent:@"In 2015, residents fled to Jim Town."
Likes:0];
FISTrivia *thTrivia2 = [[FISTrivia alloc] initWithContent:@"Voted most corrupt town on Earth."
Likes:100];

[tomsHouse.trivia addObjectsFromArray:@[thTrivia1, thTrivia2]];

FISLocation *neilsHouse = [[FISLocation alloc] initWithName:@"Pluto"
Latitude:@99
Longitude:@100];

FISTrivia *ndtTrivia1 = [[FISTrivia alloc] initWithContent:@"Light takes 6 hours to travel to Earth."
Likes:55];

FISTrivia *ndtTrivia2 = [[FISTrivia alloc] initWithContent:@"Is smaller than Earth's Moon."
Likes:65];
FISTrivia *ndtTrivia3 = [[FISTrivia alloc] initWithContent:@"Hates Neil deGrasse Tyson."
Likes:1];

[neilsHouse.trivia addObjectsFromArray:@[ndtTrivia1, ndtTrivia2, ndtTrivia3]];


self.locations = @[jimsHouse, tomsHouse, neilsHouse];
}
```




# TRIVIA PORTION

* in the .h portion of the VC, set up a property.  NSArray *trivia
* in the .m portion of the VC, import the "FISTrivia.h" class"

* Similiar to the other VC, setup the MAIN methods of dealing with a table view controller.  Returning the count of the items in the arraw in the numberOfRowsInSection.  As well, in creating a cell you want to do the following: 
    ```obj-c
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"locationsDetail" forIndexPath:indexPath];

    FISTrivia *triviaItem = self.trivia[indexPath.row];

    cell.textLabel.text = triviaItem.content;

    return cell;
    ```

##JOES NOTES (this was Joes response to the above wiki on Slack)


* On Before you get into the TVC methods…do a check for understanding. Ask the class…what are the three most important methods?
* On the enumeration point about what the `cellForRowAtIndexPath` method does. Do another check for understand. “If we have 15 locations….how many times does the `numberOfRows` method get called? How many times does the `cellForRowAtIndexPath` get called?"
* UITableViews were designed with Arrays in mind. Because of that…what do you think Apple had the first row start at?
* I love the “reduce to previously solved problem” stuff. We know how to interact with `UILabel`s…but we don’t know how to interact with `UITableViewCell`s. Thankfully, Apple new that and wanted to help us out….so a cell just has a label in it
* It’s not magic…it’s logical. They should be able to understand what the setting up the cell is
* As much as possible constantly be compiling and checking that it worked. Showing exactly what each line of code actually *does*
* Once you do the trivia portion…there should be a *ton* of checks for understanding. They should pretty muych write the code through your hands
* Also point out the pattern! this pattern is super consistent