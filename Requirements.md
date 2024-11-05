# Interview Questions

## Functional

1. What amount of detail users should be able to provide? (Like images, videos, links etc.)
1. Should the posts have categories / tags on them? (kitchen item tag etc.)
1. If so, who moderates those tags?
1. Should people search other objects on the website?
1. Can they filter their searches?
1. Should there be a "solved!" tag for the solved posts?
1. Can users upvote/like posts? 
1. Can users comment on these posts, or do they need to fill a some kind of form and submit to answer posts?
1. Can users add images, links etc. to their comments?
1. Should there be a rank system for helpful users?
1. Do visitors have to be registered to use the website?
1. If so, what kind of restrictions should be there for visitors?
1. Should there be a moderator user-type?
1. When registering to the website, what kind of info users should provide? (Like e-mail, phone number etc.)
1. Should there be a third-party log-in option? (Like Google login)

## Non-functional

1. What are the expectations for the website's performance? (response time etc.)
1. Should there be a mobile support?
1. Should there be a multi-language support?
1. For the design of the website, what should be the main color?
1. What about fonts?
1. What about night mode / light mode?
1. Are there any design example -like a website example- can you give?
1. Should user data be encrypted?
1. Can users delete their data and account? 
1. Should there be automated backups?

# Gathered Requirements

1. Description (Asker): vague or precise attributes of the object. Some attributes:\
    a. Material \
    b. Size\
    c. Text and language\
    d. Color\
    e. Shape\
    f. Weight\
    g. Description of parts\
    h. Location\
    i. time period\
    j. smell\
    k. taste\
    l. texture\
    m. hardness\
    n. pattern\
    o. brand\
    p. print\
    q. images/icons\
    r. handmade\
    s. functionality
1. Hints (Responder)
1. Questions (Responder)
1. Answers (Any Entity: Asker or Responder)
1. Resolution -mystery solved (tag) :history or music etc. tag
1. Login to post, otherwise everything is open. No need for a login.
1. Filter search
1. Image Search- possible but not required
1. Questions can be tagged.
1. There is a chronology to the thread
1. This is a domain specific application, avoid creating a generic forum.
1. We need to compare in dates, difference between two dates, so all the information should be computational.
1. Only covers about objects, nothing else is the priority
1. It should be machine processable.
1. Users can delete their accounts but they can not delete threads
1. Users can post anonymously but the mods can see their id.
1. Top contributor → people should have intensives to become a better contributor.
1. It can not be only popularity and quantity, but quality.
1. Interaction!!!!
1. Profession, bio in profile
1. posts, comments and their tags are available
1. moderators can add tags etc.
1. Do we want a feed page? Yes.
1. No direct messages required.
1. It’s a thread. Can reply to messages.
1. Handmade objects! It has to be a physical property.

**Tech stack:** You can use Java Spring/Spring Boot or Python Django as framework. For database PostGRESQL or MySQL.


# Mock-up Screens

Home page:\
<img width="758" alt="image" src="https://github.com/user-attachments/assets/b2dd45f4-843c-4ea5-b791-2bd8b64aacad">

Create a post page:
<img width="1128" alt="image" src="https://github.com/user-attachments/assets/e5039d76-83ae-4888-a257-6e8f20b55e5d">



# Mock-up Scenario

While cleaning now-deceased grandparents' houses, John Doe finds an interesting looking artifact in one of the dust covered boxes. It has a near perfect square shape, very light and smells terribly plastic. Couldn't understand what this artifact is, John searches internet. After landing on a website about identifying antiques, John searches previous identified objects, hoping that maybe someone already made a post and asked. Seeing no direct results, John creates an account. He enters his email and writes a minimum 8-lenght password. Clicks create a post and writes:

**User:** johndoe2009\
**Post Title:** Found this black square shaped thingy!\
**Post Description:** 
>Hello people! I was cleaning my grandparent's attic and in one of the boxes I found this black square! My grandma was a software engineer so I think it may be related to computers? My grandpa was a lawyer so its definitely not related to him I think!!😂 Any help is appreciated!

**Images:** \
![image](https://github.com/user-attachments/assets/2637cfe2-0cf9-4e7f-8ff2-49380626cd7d)

**Comments:**\

**User:** malloc72
>That’s a 3.5-inch floppy disk, a type of storage device from the 1980s and 1990s. People used them to store files before USB drives and cloud storage became popular. 

**Likes:** 27

_malloc72 tagged the post "#technology" "#storage"_

**User:** oldguard
>Haha this post made me feel old! It is indeed a floopy disk, an old type of storage device. You could insert them into your computer and put files in it to tranfer to other computers. It could hold up to whole 1.5 mb storage ha ha!!

**Likes:** 23

**User:** johndoe2009 **OP** 
>Thank you for your answers! What does the metal part do btw?

**Likes:** 1

**User:** malloc72
>The sliding metal part is a protective cover that when you insert it into your computer it moves and reveals the disc. Nowadays it is hard to find a floppy disk reader, but if you can find it you can check the files inside, if there is any. (and if the disc isnt damaged.)

**Likes:** 19

_malloc72 tagged the post as **SOLVED**_ \
_malloc72 locked the post._
