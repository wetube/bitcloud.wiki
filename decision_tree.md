I am going to try to built a decision tree here.

something like the below:

     A.Where do we want to go?
        Α1 Lets go ahead :15 votes
           Β And if we go ahead, what to do next?
               Β1 Lets drink a beer:  20 votes
               <hidden>
                 Β2 Lets eat: 3 votes
               </hidden>
        <hidden>
        Α2 Lets go back: 4 votes
             C And if we go back, what to do next?
               C1 Lets sing a song: 60 votes
        Α3 Lets go left : 3 votes
        <filter>
         A4 the sun is grey: 0 votes
        </filter>
        </hidden>


what I really need is something like this
http://www.mediawiki.org/wiki/Extension:ShowHide
or that
http://www.mediawiki.org/wiki/Manual:Collapsible_elements

and i wonder how can i implement it here in github's wiki.

***Please comment below if you have any idea***

