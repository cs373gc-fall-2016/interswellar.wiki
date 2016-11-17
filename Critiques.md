# Critique of Interswellar.me  

### What did we do well?  
If we had to choose only one thing we did well to show off, we would have to show the world the creative work done by our front end team. We believe that the aesthetic theme and design our Interswellar should capture the similar feeling of star watching. We put lots of effort into creating a visual balance of many objects in harmony in addition to having simplistic navigation and organization. We handpicked our background images to ensure we would have only the highest quality images that also agreed with our theme.  

### What did we learn?  
In the span of several weeks, we learned a lot about the work necessary to put together a database and a website. We can point out certain design implementations that we experimented with, but we feel that the knowledge we've learned about organizing our work and teams are much more important. When it comes to building a project in the real world, we have to be more conscious about documentation, work hours, schedule conflicts, and a lot more. Although Interswellar may be just a simple school project for SWE, it simulated a much closer experience to the real world than many other school projects. 

### What can we do better?  
We can definitely improve our design by taking more into consideration mobile users. Our background images are of great quality, but that kind of resolution is wasted on tiny phone screens. It may force the unwanted consumption of unnecessary bandwidth and waste the user's time waiting for the image to load. We could definitely improve mobile friendliness, but that's more on convenience and usability. It has relatively low priority compared to the properly implementing the functionality of the website.

### What puzzles us?  
Beside the obvious answer of confusing behavior, we would sometimes get even more confused about the lack of documentation over said behavior. For example, we had conflicting data between the data shown on a host site and the data we get from an API call. We tried debugging and consulting the documentation. In the end, we resolved the issue using uncommon tools and were very surprised to find the solution to be as simple as it was. If only the author of the documentation had written one more sentence about the nature of the calls, we would have saved hours of trouble. It's possible that even the author wasn't aware of the bug and we'll give them the benefit of the doubt. Still, if the issue was known, it would have been preferred that they written about it since the problem would have been easily avoidable.

# Critique of GreekMythology.me  

### What did they do well?  
They had an interesting visual style choice of imitating ancient Greek vases and urns to display their data on Greek mythology. It feels like the website maintains consistency with ancient Greek culture.

### What did we learn from their website?  
*Everything is relative.*

### What can they do better?  
It seems like they could implement their search bar, and implicitly their API. As of 11/16/16 11:13, the deployed website and the Apiary documentation seem to dictate that the data was programmed statically. The search engine provided by the table was a default feature and only enables searching for a particular model. I decided to check up on it again and it seems to be down (502 bad gateway). The unit tests that they run also doesn't function properly on the about page.

### What puzzles us about their website?  
Their pagination algorithm doesn't seem to be consistent. Some pages load more elements than other pages.