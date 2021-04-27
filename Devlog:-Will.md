### 04.27
# Hays - Dialectics of Glass and Steel

_This video talks about architectural paradigms - the Greek temple the architectural paradigm for Antiquity, the cathedral for medieval times, the palazzo for the Renaissance, the turbine factory for the turn of the 20th century.
What about now? What building (specific or broad type) do you think represents the architectural paradigm for our present day?  Riff away._

Hays mentions the idea that these architectural paradigms were arrived at through their relationship to the prevailing social or cultural zeitgeist in Europe at the time. The cathedral is the architectural paradigm of the Medieval period because of it's relationship to the Church, the seat of power. The palazzo, because of it's association with the aristocracy. The turbine factory served as an icon of modern capitalism. So following that logic, if there is an architectural paradigm for our current moment it must have some relationship to whatever social or cultural force holds sway (in the global West) right now. I once had a college professor who once proclaimed that the zeitgeist of the contemporary moment is plurality itself. That the outstanding characteristic of our culture is it's very lack of a singular, normalizing feature. So the same could be said about the architectural paradigm of our present day: that it is a paradigm of multiplicity, complexity, fluidity. A paradigm of meshes, networks, and topologies. It's difficult to see the edges of things these days.

This is the Blur Building, a pavilion at the 2002 Swiss Expo designed by Diller Scofidio + Renfro:
![](https://cdn.sanity.io/images/q2tdbkqz/production/4ef0d451dcc8a25cee6abf2a9a3aae1a7c39eac4-2949x1467.jpg?w=1500&fit=max&q=90)
[https://dsrny.com/project/blur-building](https://dsrny.com/project/blur-building)

_Coming on the home stretch of the project, how's it going now?_

It's going pretty well. We've got a good thing going with the modules. I think we've arrived at a much more interesting layout than the original spiral, and this way we can lean on the level structure itself to provide interest, rather than worrying about filling it with "content" or props or whatever. People seem to be responding really positively to the minimal, restrained approach to the visuals and it's been an interesting challenge figuring out how to do "realistic" materials that don't interfere too much with that sensation. I think we've landed on a good approach: I'm using PBR materials but then either completely removing the albedo texture and just using a flat color, or photoshopping the albedo to be really low-contrast and desaturated. It's creating a nice look where the space still looks "abstract" but you're also getting those nice specular effects and you've got normal and height maps adding texture and detail. It also allows us to use otherwise very disparate-looking materials side by side. 


### 04.20
# Deus Ex - Making of Mankind Divided

_What techniques did Eidos Montreal use to design the world of Mankind Divided that you are applying to your own work?   Or, what would you want to apply from their approach?_

In our final we're also using modular environmental assets built on a standardized grid, although our game is so much smaller that we're not really concerned with the same kind of optimization issues as they were. At more of a design level, I'm trying to fill my thesis game with lots of little secret areas to reward player exploration in the same way that they mention briefly in the paper. And I've also been dealing with the issue of hiding the "edge" of the world, although I've gone with the old-fashioned "just make it an island and surround it with water" trick. My environment is already so unrealistic that it's not an issue if the layout doesn't "make sense" as there's no explicit real-world referent to compare it to. Nonetheless, I think the "island" trick is getting a little played out and it's definitely worth thinking about more subtle ways to hide world edges in game levels.

_Project check-in.  How's it going??_

Ok! We've got our modules mostly settled and we're moving in a more "realistic" direction with our materials. We've also ditched the spiral layout and I've added modules with branching paths, so now the whole thing is turning into more of a maze, which feels cool. I was concerned about keeping the experience interesting when the level was just a single path, as we don't have a lot of "stuff" to fill our building with right now. We're mostly relying on the atmosphere and the architecture itself to be compelling in its own right, and the more complex layout is really helpful in that regard.

### 04.13
# What Happened Here? Environmental Storytelling

_Look around a room you spend a lot of time in. Any room will suffice. If someone were to go in that room, name one or two items that they might see that would give an indication of who lives there.   (example: pictures, plants, musical instrument, posters, old jacket, singing fish, etc)_

Piles of books stacked against the walls on the floor, and on the surfaces of the desk and dresser. A mattress on the floor, with clothes scattered around. The curtain over the window is nailed to the frame, rather than being hung on rods.

_Why were those items put there?  What purpose do they serve?_

Laziness? Money problems? A lack of interest in maintaining a social facade? The person either can't be bothered or can't afford to buy a bookshelf and a bed frame. Scanning the books, they characterize someone who is academic and also a little nerdy (lots of graphic novels and science fiction mixed in with theoretical texts and classic literature). With the number of books they have, it's likely they _could_ afford to buy a bookshelf to display all their books, but they just can't be bothered. Same with the bed. The mattress on the floor doesn't quite communicate "poverty" or a tight budget, as there's plenty of other furniture and other costly stuff in the room (the expensive gaming laptop, for example). So we have to assume they just never bothered to buy a bed frame and instead threw their mattress down on the floor when they moved in. They seem to tend to do the same with their clothes as well, and the haphazardly hung curtain over the window reinforces this idea. We can guess this person is young (not trying to impress anybody with their home decor, still maintaining some adolescent housekeeping habits that they haven't quite shed yet) and a bit of a lazy academic type.

### 04.06
# How To Light a Level

_When you thinking about lighting a scene, what media do you look to for inspiration?  Games?  Photographs?  Film?  Paintings?  Architecture?  Feel free to riff here, or post an example in your log._

Lately I've been watching this YouTube channel where this art history guy does these deep dives into specific Magic: The Gathering card artists and their larger bodies of work. This one was on my mind when I was messing around with volumetrics this week: [https://www.youtube.com/watch?v=76nChQJGMP4](https://www.youtube.com/watch?v=76nChQJGMP4). The video highlights this specific artists use of pure, white light in all his work, even in paintings that are otherwise really dark and shadowy, he finds a way to hit the full value spectrum within each individual piece. Of course, like Robert mentioned in the GDC talk, this is easier done in 2D media where you have more control over the viewing angle, but I like the basic principle. It's sort of antithetical to the approach we're taking with our level right now, where we're keeping our value range pretty limited so everything appears soft and somewhat washed out, but I wonder if we're losing some degree of drama or vitality when we do that? I think if I can get some volumetric lights set up right that might be a way to push up the value range.
    
_Final check-in - how's it been going?  Any unforeseen challenges or smooth sailing or what?_
Varun has been having git lfs issues all week and I've been trying to catch up with my thesis, so we haven't made a whole lot of progress. He's been working on the plants a lot, however, and I went through the level and cleaned up a bunch of geometry and organized my "modules" into prefabs to test out this "modules rising out of the sea as you approach" thing that we've discussed. I think it's going to require some particle effects and a good amount of sound design in order to make the effect really work. And then I've also been messing with the lighting, but we have a fairly simple setup that mostly just relies on the directional light from the sun and some strategic post processing/ambient occlusion. So I've started looking into volumetric lights and messing around with this free asset I found on the asset store, but it's proving a bit difficult, so I might look into one of the cheaper paid options if there's one that stands out.


### 03.30
# Texturing Values for Environments

_Was there a particular revision Corey did that you found relatable or could serve you in your own work?_

Looking at the scene in black and white to check the values is a nice trick. The black and white image can be thought of as a kind of "under painting" and evaluated accordingly. It's nice to know that, behind all the high end tech, this work is still very much based on familiar visual principles about range, balance, contrast, etc.

_Now that you've settled on your final project, what aspects are you looking forward to most?  What is causing you the most concern?_

I'm excited to experiment with this texturing approach that we've settled on. I think the Matthew Lyons stuff is a good reference point to start from, and we'll just see how far along we get with the tools we have. We of course won't be able to go quite as deep with it as he has, but I think we can do a half decent approximation, or at the very least use this reference material as a jumping off point for our own, unique take. I've tried a similar texturing approach before, in a Studio 1 game last year, but I didn't spend enough time working through the problem and I was never totally happy with the way the art came out for that game, so this is also an opportunity for me to give it another shot and maybe even go back into the previous piece after school and rework it if we have more success this time around. That said, my previous experience with attempting something like this also make it the thing I'm most concerned about. I know how easy it is for this kind of approach to fall flat, especially on a tight deadline like we have here. And it feels even more important as we're going to be leaning on the "success" of this visual style to make the level stand out. It's not a very geometrically complex level and it doesn't have particularly exciting or involved mechanics or gameplay, so the visual appeal is going to be an even bigger factor.

### 03.22
# Fallout 4's Modular Level Design: GDC Talk

_What specific techniques mentioned in the video stood out for you as particularly impressive?_

The localized grid for rotated kit pieces was pretty cool. It makes a lot of sense and it seems like a great way to get curves or odd angles in your game without losing the grid snapping that's integral to this modular approach. Also I like the idea of using 'taxonomies' to define your kits, rather than locations or building types. It's something I've been trying to do on my thesis (although it's less apparent there as I only have one type of building right now anyway) but never bothered to formalize the idea in this way. Also I liked the notion of breaking down modules into even smaller component parts. 

_Would you see yourself using the 'Bethesda' workflow for your own level design  practice?  Why or why not?_

Not for my thesis. Or at least, not the "breaking down modules into smaller components" thing. I've been trying this approach with mixed results for most of the year, and it just doesn't work well in a top down 2D game that relies on tilemaps. The sprite sorting is a mess and you end up with this huge pile of tilemaps that you have to constantly switch between in order to construct something, making it really difficult to then delete or reposition that thing later on when you're iterating, as it's made up of a number of discrete tiles, rather than being a single object. And it probably also doesn't make sense for this final. Although my project is using a "modular" layout, it's too small scale to warrant building up all these workflows and tools around it. I certainly like the modular approach overall though, and the video gave me a lot of clarity about what I was doing wrong with my thesis and how to move forward with the level design there.

_Switching gears to your own final, why did you pick the project you're doing?  What interests you about it, and what do you hope to learn through the process?_


### 03.09
# Form, Space, and Order, Ch. 6 Proportion and Scale

_Did any examples from the book make you consider new ways of thinking about proportion and scale in your mid-term?_

I'm fairly locked in on the big proportions of my level - Corbusier's plan calls for square modules, and it'd be difficult to achieve the same effect if I were to experiment with different proportions for them. However, at the detail level, there's definitely more leeway and it would definitely be interesting to try to apply the Modulor system here just to see where it gets me. However, I am already a bit familiar with Corbusier's 'Modulor Man,' as well as the numerous criticisms leveled against the system from contemporary readers. Firstly, his Man was 6 feet tall - by no means the "average" height for men at the time. It also didn't account for any other body types, most notably women or children. It was a classic Modernist system - an attempt at some kind of universal, utopian scheme that inevitably ended up full of holes and failed to account for the reality of daily life. But his drawings are really charming, I love the wiggly little man. 

_Now that you have at least one playtest under your belt, what's your next goal for this mid-term?_

I want to get all the mechanical stuff in, so I can have a sense of how that's going to affect the facade. I think it's going to be important to maintain the visual clarity of Corbusier's original plan here, so I'm a little worried that adding in the mechanics (the moving platforms and walls) is going to muddy the waters visually and I'll lose the 'punch' of the original parti. So I think it's just a matter of getting all the mechanical stuff in now and then doing a visual pass afterwards to try and clean it up and maintain the visual integrity of the space.

### 03.02
# The Architecture of Fumito Ueda

_How do you feel about Ueda's approach to architecture in level design, taking into account the other examples we've looked at so far?  (Naughty Dog, Witness, Half Life, Bruder Klaus Chapel, etc)_

I love the enigmatic quality of his architecture, the post-modern mashup of different motifs that seem drawn from a variety of sources (Geller's revelation that Ueda had never seen a real castle before actually makes a lot of sense). And then of course the melodrama of it all, the dramatic lighting and monumental forms and epic, sweeping vistas - It's difficult not to like that stuff. Also I'm very much behind the idea of building the world and then carving out the 'level' within that. Like the notion that the environment "already" exists and that, by setting it in a ruin, he can map out these complex traversal puzzles and level layouts from there, destroying stairs or walls as needed, and grafting new structures on top of old ones. It's like the level designer simulates the building's history, the layering of construction and reconstruction, of ruin and re-appropriation, where old spaces take on new lives and change over time.


_What do you feel are the biggest challenges for you on this mid-term right now?_

Probably integrating the mechanics in a natural way. Especially after seeing the Ueda video, I feel like I've got a higher standard to hold myself to now. The layout of the building seems to lend itself to some kind of tightly interlocking labyrinthine puzzle, but it's going to be tough to put something like that together and also retain the original integrity of the form, which is very logical and straightforward and ordered.



### 02.23
# Form, Space and Order, CH. 5 Circulation

_Which space are you going to be the subject for your midterm? _

_The Museum of Unlimited Growth_ was an architectural project of Le Corbusier's that he developed for a period of several decades, and would eventually implement in the 1950's in three buildings: The Museum of Western Art in Tokyo; The Government Museum and Art Gallery in Chandigarh; And Sanskar Kendra in Ahmedabad. I'll be looking at all three buildings as references, but my main source of inspiration will be the original speculative plans.

_What draws you to that space? _

I think it's an interesting opportunity to explore the affordances of the medium. Virtual architecture can be unbound by the physical laws that govern real-world architecture. It gives us an opportunity to realize and explore otherwise impossible spaces. Corbusier's original scheme was abstract, idealized - almost algorithmic in it's modular, logical construction. The idea of an ever-expanding building, slowly spiraling outward indefinitely is obviously not very practical to try to build in real life, but it's well suited for a virtual space, where the idea can be fully and freely explored.

_What mechanics will you use?_

Pushable Blocks, Destructible Terrain, Moving Platforms

_This week's reading offers a treasure trove of inspiring architectural techniques to facilitate movement through space.  Which examples and techniques presented in the book might you consider using for your midterm project?_

Well I literally got my midterm from this weeks readings. I'd never heard of the Museum until I saw a plan view of it in the PDF, it's one of the examples of a spiral path in the 'Configuration of the Path' section. The spiral shape caught my eye and then when I read the name in the caption I got curious and started reading about it.


### 02.16
# Level Design Workshop: Architecture in Level Design

_Are there any architectural techniques or stylistic approaches used in Bruder Klaus Chapel, or the Hadid's London Aquatic Center, that you might consider applying to your own work?  If not, then what other spaces inspire you?_

Yeah for sure. I love the simplicity and elegance of the Chapel, there's a real economy to it. The 'effect' is this really stirring, spiritual space but the tools used to get there are just form, light, and material. Definitely a reference point for what I'd like to achieve with my work. It's also notable that the power of the chapel comes as much from the surrounding environment as it does from the form of the building itself. The open sky above, the surrounding wheat field. It 'belongs' to the site while also standing out within it. It feels both ancient and new at the same time.

_Find a picture on the internet of a space, structure, an interior of a real-world room. It needs to be architecturally distinct, that you feel has potential as a gameplay space._

_In your devlog, post a picture of the room/structure._
_Describe three gameplay sequences a player could do in the space and see if you can weave them together to form a coherent gameplay experience._


This is the Glenstone Museum, outside D.C.:

![](https://www.glenstone.org/wp-content/uploads/prod/2018/06/AV_Architecture-Hero-2433-1722x1080.jpg)

It's characterized by big, open spaces as you approach the exterior of the main complex: 

![](https://www.glenstone.org/wp-content/uploads/prod/2018/11/Patio_HERO850-1.jpg)

And a "water court" with seasonal plant life and a large deck on the interior, surrounded by the museum's pavilions, which are connected by a glass-enclosed walkway that looks out onto the water court from every angle. 

![](https://www.glenstone.org/wp-content/uploads/prod/2018/06/Glenstone-Water-Court-2171-1609x1080.jpg)

I think it'd be a natural space to feature a series of encounters in the various pavilions that eventually lead to a final event on the deck, overlooking the water court. It's a similar effect to the Half Life level we looked at the other day - the player skirts around a primary focal point during the course of the level, possibly passing through it as they complete a series of tasks that eventually leads them to the center for some kind of resolution. The specifics of the gameplay mechanics are almost incidental - it could work as a structure for a series of narrative events just as easily as a series of combat encounters. Either way, the space lends itself to a specific kind of narrative arc, drawing the player in to the center of something.



### 02.08
# Level Design Workshop: Blockmesh and Lighting Tips

_Which tips did you find most useful in the video and how would you see yourself using these tips in your own practice?_

I think they're all useful as just formalist things to keep in mind while working. Coming from a graphic design background, it all seems like fairly common advice that can translate across any visual design discipline. Specifically, using color during the block out stage has proven to be helpful for keeping things clear, even just for my own sake. Also I've tried to make good use of leading lines. Especially since I'm working on an open-ended layout, where the 'correct' path is less obvious or there are multiple ways to get to the same place. It's useful to have big lines in the architecture that just point in the direction I want the player to go.

_Were there any tips or techniques that personally didn't resonate with you, or you felt yourself wanting to try differently from how Naughty Dog used them? _

I always find the stuff about different basic shapes triggering explicit emotions or feelings at some sort of primordial, lizard-brain level to be fairly unconvincing. This kind of thinking crops up a lot in a number of different design disciplines, I've seen a few videos of graphic designers or UX designers espousing the same theories before. I think it has to do with a broader project among a certain ilk of designers to try and justify or rationalize the discipline into something scientific and reproducible. But to me it comes off as close-minded and prescriptive. Squares and triangles and circles don't _mean_ anything intrinsically. At least, nothing universal or objective. Even if there is some physical evidence that, when presented with an image of a square, specific neurons fire in our brains that are related to "shelter" or "stability." Shapes mean different things across different times and cultures. Malevich used a red square to symbolize the Bolsheviks, while El Lissitzky famously used a red triangle or wedge. It turned out that, within the specific context of Russian Constructivism, the color red was more important than the shape it happened to take.




### 02.02
# Naginsky: Column and Wall

_After seeing the video, do you personally feel more drawn to the more traditional approach of engaging in architecture pre-Wittkover? Or are you more interested in in how Wittkover abstracted everything in Alberti's projects?_

Wittkower's schematic approach to interpreting Alberti's "project" is historically interesting, but unfortunately I don't think I buy into it. It's very Structuralist in its attempt to reduce Alberti's architecture to a system of discrete parts, a kind of modular lexicon of base semiotic elements. Of course, such attempts at formalizing universal systems of meaning often run into the same problem: meaning is always culturally and historically dependent. We can't look at a building or a book or a painting without considering the material conditions of its conception: When it was made, who made it, how it was funded, etc. And even this kind of reading can't go as far as illuminating an original, objective "intention" in the artist, as Wittkower seems determined to do for Alberti.

A comparative project that comes to mind is Campbell's _Hero With a Thousand Faces_. Campbell, too, takes a systemic, structuralist approach to his globe-spanning project, aggregating myths from around the world and breaking them down into discrete 'mythemes' to arrive at a similar kind of typology as the one Wittkower attempts to formalize. However, the key difference here is that Campbell's work ends up highlighting the importance of cultural and historical context. Yes, there were trickster god myths that were conspicuously similar between traditional cultures that had never met, but in identifying such a commonality, Campbell eventually arrives at a position where he's all the more able to elaborate on the key differences, the cultural contexts and historical details that distinguish, as an example, Loki from Anansi. So there's an opportunity for this kind of reductionist approach to 'round the horn' and come full circle, emphasizing the very aspects of the subject matter that Wittkower seems determined to disregard. Unfortunately, it doesn't seem like he ever quite gets there, and we're left with a somewhat dated theory that doesn't quite find its way out of late Modernism/Postmodernism.


_Can you think of a building where you live near or visited where its appearance is at odds with its purpose? Where the architectural form clashes with its use? Feel free to riff a bit here. Picture would be nice but optional._

I live in Bushwick, surrounded by small, three-story apartment buildings that probably were all originally built as single-family homes. My third-floor walk up, for example, is currently being used as a three bedroom apartment, although my room is the only one that's connected directly to the main space. The other two rooms have separate entrances in the hallway, and my roommates have to go out into the hall and come in to the apartment through the front door to use the bathroom or the kitchen or whatever. The three rooms are, however, connected to each other through a series of doors that we keep closed. It's clear that the original intention was for my room to be some kind of den or study, which you would pass through from the living room to get to the single real bedroom at the front of the apartment. And that the third room, which is much smaller, would have been some kind of storage area or maybe even a second bathroom.



