# **Testing Summary**

We wrote 6 test classes for our functions. In the final version, all test cases are passed.

## ButtonCreateTest

In the test class ButtonCreateTest, we attempt some scenarios of adding a new button in the android. It tests whether the button is successfully created (not null) and whether it successfully accepts the corresponding value passed when creating the button, through built-in methods button.getText() and button.getTag().

![clip_image001](uploads/942823e4236519fe1c97272a68f724f3/clip_image001.png)


## RSSFeedParserTest

Firstly this test class tests whether we can successfully stream information from the internet. Secondly, it also tests whether each RSSElement produced by the parser contains the corresponding XML element for "title" (title of news), "link" (URL of the news), and "pubDate" (date & time of when the news were published).
Should either fails, it will return false.

![clip_image003](uploads/15761c1cbc55bcc265852d0d4ea9885c/clip_image003.png)


## SortTest, SearchTest and FilterTest

Each of these test classes contains several scenarios that test every method related to sort, search and filter:
1.  Sort news by putting the newest published first
2.  Sort news by the title of the news
3.  Sort news by putting the oldest published first
4.  Filter news that are published in the last hour
5.  Filter news that are published today
6.  Filter news that are published this week
7.  Find news that contain a specific search term (search news)

Each of these methods underlies the corresponding menu on the app. Should any are falsely implemented, it will return false.

![Screen_Shot_2019-10-18_at_11.17.46_pm](uploads/8757991478874995a8c1fbac47f64ca2/Screen_Shot_2019-10-18_at_11.17.46_pm.png)