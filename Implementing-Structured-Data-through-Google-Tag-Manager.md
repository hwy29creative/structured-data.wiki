**Update Template with Client Info**

Each structured data template is setup with JSON-LD and is set to the specifications required. Templates have client data that needs to be filled in. These are represented with text in all caps between brackets. For example, within the Winery template, we have:   

"name": "[NAME OF VINEYARD]", 

- we would want to update the [NAME OF VINEYARD] to be the name of the client that structured data is being implemented for without brackets. For Baldacci Vineyards, this would be 

"name": "Baldacci Family Vineyards"

Each piece of all caps text within the bracket needs to be updated.

**Implementing Through Google Tag Manager**

Once you have the templates filled in with client data, navigate to Google Tag Manager - https://tagmanager.google.com/ - Select the container for the client you are working on:

![](https://user-images.githubusercontent.com/69822549/90831342-bbe3e000-e300-11ea-8d2d-78fa48994d03.png)

On the left side, navigate to "Overview"

![](https://user-images.githubusercontent.com/69822549/90831354-c0a89400-e300-11ea-9c7d-c16829edec4f.png)

Next, click "New" to create a new tag

![](https://user-images.githubusercontent.com/69822549/90831366-c4d4b180-e300-11ea-84cc-d647f91c1720.png)

Name the tag that you are creating based on the structured data that is being implemented, for example "Structured Data - Winery"

![](https://user-images.githubusercontent.com/69822549/90831384-d027dd00-e300-11ea-9f30-1e37d384458a.png)

Click within the main box on the tag

![](https://user-images.githubusercontent.com/69822549/90831389-d453fa80-e300-11ea-8056-acb0717b1fc6.png)

Select "Custom HTML Tag"

![](https://user-images.githubusercontent.com/69822549/90831398-d7e78180-e300-11ea-9ac0-24011ffad884.png)

Within the HTML box, paste in the corrected structured data template with the client information included

![](https://user-images.githubusercontent.com/69822549/90831405-dcac3580-e300-11ea-9401-bb8123b235ac.png)

Next, scroll down and click within the window for "Triggers"

![](https://user-images.githubusercontent.com/69822549/90831421-e2a21680-e300-11ea-8d79-62013e9f5847.png)

Click the + sign in the top right corner to create a new Trigger

![](https://user-images.githubusercontent.com/69822549/90831429-e766ca80-e300-11ea-843a-9895b2a3e613.png)

Name your Trigger based on the page that is being implemented for

![](https://user-images.githubusercontent.com/69822549/90831433-ea61bb00-e300-11ea-8d71-020cab094df9.png)

Click within the Trigger Configuration Window

![](https://user-images.githubusercontent.com/69822549/90831440-ee8dd880-e300-11ea-91d9-1911d4c894d9.png)

Select "Page View" as the type of Trigger you are creating

![](https://user-images.githubusercontent.com/69822549/90831444-f2215f80-e300-11ea-88ca-c9ebbbe7176d.png)

Select "This Trigger Fires on Some Page Views" Select "Page URL" in the next drop down and "contains", then type in the parameters for the pages in which the structured data should be implemented

![](https://user-images.githubusercontent.com/69822549/90831450-f5b4e680-e300-11ea-9f7b-72282c6a7586.png)

Click "Save" in the top right corner for both the Trigger and the Tag

![](https://user-images.githubusercontent.com/69822549/90832472-13834b00-e303-11ea-8ae5-5817377bc911.png)

Click "Submit" in the top right corner

![](https://user-images.githubusercontent.com/69822549/90832478-17af6880-e303-11ea-965a-0fdaa505945f.png)

Click "Publish"

![](https://user-images.githubusercontent.com/69822549/90832485-1aaa5900-e303-11ea-9513-a8790166c77f.png)

Test your structured data by putting the pages you have implemented to on https://search.google.com/test/rich-results to ensure that there are no errors or warnings. Adjust as necessary. 