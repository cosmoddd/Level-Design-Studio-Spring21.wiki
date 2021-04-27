# Week 13 Devlog #

This video talks about architectural paradigms - the Greek temple the architectural paradigm for Antiquity, the cathedral for medieval times, the palazzo for the Renaissance, the turbine factory for the turn of the 20th century. 

**What about now? What building (specific or broad type) do you think represents the architectural paradigm for our present day?  Riff away.**

I believe the skyscraper represents the architectural paradigm of the present day, both from it's exterior appearance and its interior construction. It is a testament to our building power today, with many skyscrapers reaching dizzying heights. Despite the immense size of these structures that loom in cities, there is a certain delicateness that is built into them, as they make heavy use of nearly entirely glass exteriors all the way up. 

Aesthetically, this does a few things. The first is that the building on the exterior appears to be a testament to this building strength, to use glass rather than stone or even metal as the most prominent feature. Skyscrapers carry a certain lightness to them, and in the case where the glass utilized is blue-toned, it emulates the sky and the clouds in colour and in reflection during daylight hours. 

In the night as well, it does mirror this vision we have of the sky, pinpricks of light shining through some windows depending on which spaces are currently being utilized. Like stars they shine out of the darkened exterior, and perhaps ironically contribute to the light pollution that makes seeing true stars a greater difficulty for city dwelling individuals. 

On the interior, the sensibility of the building in condominiums is all about presenting a refined image to the public. Each unit is constructed to similar specifications in material, in color, and in how the space is filled. All the grandeur of the exterior is packed into small boxes inside, changing the fluidity into something confined. The same goes for office spaces, which often further subdivide the space with cubicles, and hotels which follow a a similar formulaic structure on the interior for any living spaces. 

![](https://s3.amazonaws.com/images.skyscrapercenter.com/thumbs/17530_500x650.jpg)




**Coming on the home stretch of the project, how's it going now?**

I think the biggest thing that stands out to me is that no matter how many things we add to the world, it still feels very empty at times. It makes me realize just how many items there are even just in my own room in real life, and we're multiplying that over a much larger scale both indoors and outdoors. I think as a team we are moving in the right direction, but at a slower rate than we had intended. Sketchfab is an absolute lifesaver in this regard, as there's not a chance we'd be able to custom make every model for this game. 

The biggest hurdle to overcome has been lighting. The transition from outdoor to indoor lighting has been a large  task that we are slowly overcoming. The interior of the temple is much better lit now, but some of the buildings could still use some work to make them feel a little more cohesive with the rest of the lighting scheme. 


# Week 12 Devlog #

**What techniques did Eidos Montreal use to design the world of Mankind Divided that you are applying to your own work?   Or, what would you want to apply from their approach?**

One of the biggest techniques my team is currently using is 'anything that can be repeated, should be repeated'. Part of our level build is a small town, and rather than trying to make every building unique in its own way, we are repeating a handful of buildings at varying orientations to get the sense of a cohesive city without having every building feel completely identical. Using this handful of models lets us build out enough of a space to feel like a town, while also acting as a bit of a time saving measure, since we no longer need to make over a dozen buildings to fill the space.

Another technique we are attempting is having those 'mini stories' inside of our spaces. In the article, one of the examples is of an apartment, where the player is never required to go, but that tells a little story of the people that lived there. Though non-essential to playing the level, we are attempting to build some micro-stories about the folks that lived in the town before it was abandoned. 

Something I wish I knew how to do was dynamic loading. Our level is small enough that it runs fine as a solo unit. However, it still contains a very large number of objects, and if the scope were to increase further, I could see it might have the potential to become slower (especially considering our use of fog, and future use of volumetric lights). Being able to dynamically load objects, but also certain lighting sources, could help cut down on memory and CPU/GPU costs in the long run.  

**Project check-in.  How's it going??**

We've made substantial progress! All of the CSG objects from the original have been replaced in the Unity build, save for one. There are also a few Unity Primitives still in the scene, and these are just interactable objects we have not yet replaced with other interactable meshes. 

Do still have some scope concerns - there is one additional mechanic that we as a team would like to add. But I think we have added many of the major necessary components that we wanted to preserve from the original level. 

Thanks to Greg's advice as well, lightmap baking has gone considerably smoother!  

# Week 11 Devlog # 

**Look around a room you spend a lot of time in.  Any room will suffice.**
**If someone were to go in that room, name one or two items that they might see that would give an indication of who lives there. Why were those items put there?  What purpose do they serve?**


The room I spend the most time in, currently, is my bedroom. This room also serves as my work room, since it has a desk, thus I spend the majority of my waking and sleeping hours there.

One item that would jump out at the bat is a small space heater attached to an extension cord. This would imply, at a glance, that the room is likely chilly, and not well insulated. It is cold in the winter, but in the warmer months, it would tell a different story - that the individual that stays there (me) is always cold, considering the temperature of the room in warmer months. It would also give an indication that it is a room that is frequented often, considering the fact that it is always plugged into the extension cable (even if the extension cable is not plugged into the wall), and it sits directly next to the chair at the work desk. It is a very deliberate position with the face of the heater pointed at the space underneath the desk, and at the side of the chair, rather than being tucked to the wayside. 

Additionally, another object of note would be a clear plastic tub of clothing. The clothing inside might be more indicative of age range, potentially due to the styles of certain articles of clothing, and general lack of business attire, save for a few select pieces. The tub itself, along with the tape name stuck to it, would give away the name of the owner (me again!) and would indicate that either the tub is moved often, or that the living arrangement is somewhat temporary. As well, it is there for practicality - lack of closet space means there is a need for another method of storage in the room. 

**Bonus question - was there ever a time you went somewhere and noticed a detail in that place that told an unexpected story?**

It was difficult to think of something to answer this question with after so long being indoors in my own home. 

Wracking my brain for an answer, I would have to perhaps say a vending machine partway up a mountain in Japan surprised me quite a lot. I knew they were very prevalent through the country, but I didn't expect to see them so far up a trail. It made me think a lot about the fact that someone had to install the machine partway up this mountain, and someone had to be coming back, on foot, to restock it. 


# Week 10 Devlog # 

**When you thinking about lighting a scene, what media do you look to for inspiration?  Games?  Photographs?  Film?  Paintings?  Architecture?**

Most of the media I look to for inspiration lands in the games, film, and paintings categories. 
Games are always a large aesthetic driver, and the most obvious influence I look towards is in the stylistic choices of games by Supergiant. 

|![](https://i.pinimg.com/originals/9e/e3/8a/9ee38a13c2f6dbbeb20d1995365e6d82.jpg)|![](https://scientificgamer.com/blog/wp-content/uploads/2014/05/transistor_snapshots.jpg)|![](https://i.ytimg.com/vi/lRk5avJlKes/maxresdefault.jpg)|
|---|---|---|

I gravitate a lot to works that use volumetric style (or fake volumetric style) lighting, because it adds a sense of depths, solidity, and often warmth to a space. To me, the lighting is very often about the mood, almost more than the functionality. 

Film wise, my  tastes have always leaned into the science fiction and fantasy worlds. I'm often drawn to my favorite works here too, time and time again. 
|![](https://static.wikia.nocookie.net/starwars/images/7/71/Lukevaderesb.png/revision/latest?cb=20201017142105)|![](https://specials-images.forbesimg.com/imageserve/5dfe2fbd25ab5d0007cefda8/960x0.jpg?fit=scale)|
|---|---|
![](https://hips.hearstapps.com/hmg-prod.s3.amazonaws.com/images/star-wars-the-rise-of-skywalker-dagger-of-mortis-1571762442.png)

|![](https://atolkienistperspective.files.wordpress.com/2015/02/hobbits-hiding-from-nazgul.jpg)|![](https://www.nyfa.edu/student-resources/wp-content/uploads/2015/04/16773_the_lord_of_the_rings.jpg)|
|---|---|

High contrast, with an emphasis on the surreal, and ephemeral emotions, these works also have nostalgia attached to it. Many of these are references for a pastiche, in an attempt to capture these fleeting, yet impactful emotional highlights. Oftentimes, the storyboards also serve as references, with their initial blocked in lighting, and the descriptive notes about noteworthy elements in each composition. 

In the realm of paintings, my influence is mostly from the Rococo genre of theatrical, ornamental style paintings. The Swing comes to mind as being particularly influential, with it's bright lighting, whimsical nature, and bold, yet soft and gentle colour choices. 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/43/Joean_Honor%C3%A9_Fragonard_-_The_Swing.jpg/800px-Joean_Honor%C3%A9_Fragonard_-_The_Swing.jpg)

**Final check-in - how's it been going?  Any unforeseen challenges or smooth sailing or what?**

I have had some issues in moving things from CSG into proper models, but most of that ended up just being more of a hurdle in time consumption. 
Additionally, while there is some difficulty in having the team all work in one scene, this has worked decently smoothly on account of us all have different schedules for getting work done. It only makes it difficult in catching up with one another's work outside of class times. 

Otherwise, the final has been smooth sailing for our team! This project was an ambitious endeavour, but we are making slow and steady progress towards the finish line. We've started more with out key objects/spaces, and then will continue to work our way into the rest of the level. 

# Week 9 Devlog #

**1. Was there a particular revision Corey did that you found relatable or could serve you in your own work?**

The third pass  on Corey's work was the one that stood out to me most. Specifically, the element that stood out most was the bed, and the sheets that were changed. He mentioned in the article that _"I would get feedback and no matter how much I changed, you can’t make a piece of crap look good. The previous blankets were awful for a variety of reasons. The folds made no sense, the scale was off, the textures were atrocious, and there was no color cohesion or layering between what a bed is composed of."_ And while I agree, I think even the pop of colour on the new sheets stood out as highly effective. The bright white and stripped print stood out from the dark room much more than the maroon. Even the small changes make a huge difference in the work. 

Even in my days of traditional art, I had trouble utilizing a full range of values. Either most of the work was too dark or too light if I were to stick with black or white. The extremes, with some in the middle, are what makes this work pop, and create visual excitement in the scene as it is no longer flat. 

The layout was very much the same, structurally. The visuals of the scene strongly affected how the space felt inside, even when all the walls are the same. I think it felt a lot like considering real interior design, where dark cupboards and dark counters in a kitchen will make it feel smaller than lighter coloured decor. Context also matters, though - sometimes, having a room feel smaller can feel cozier, and bright colours can sometimes feel sterile. And in very small rooms, bright colours might actually make it feel boxy and weirdly small because you see the very edges of the room.There's a lot of writing about color psychology and I think that's a very relevant consideration in any level (both for learned game knowledge, like red being bad, or general color psychology). It might be interesting to see where they conflict, at times!

[https://www.researchgate.net/publication/333928432_Effects_of_color_in_interior_design](https://www.researchgate.net/publication/333928432_Effects_of_color_in_interior_design)

**2. Now that you've settled on your final project, what aspects are you looking forward to most?  What is causing you the most concern?**

The thing that is causing me the most concern is first that the modelling of our few unique props will take a while (the building, our objective contraption, and the waterfall bridge around the sand). I think spending too much time on these will hinder us making progress on the level as a whole. 

I am also worried about set dressing, first for lack of time, and second, for my lack of skill in that regard. I've relieved both Beau and Jude have a plethora of ideas we could use to fill certain spaces. Some of the spaces had been harder to brainstorm for, even for our asset list. 

I'm excited to add in that last bit of gameplay to our level though! And the tiny bit of lighting we have added makes a world of difference from the flat blockout - I'm excited to see just how much more adding light adds depth to the scene. Additionally, despite my concerns about the building taking time, even as our hero prop, that is for the interior of the structure. I think the exterior of the structure will be done in a much more timely manner, allowing for playtesting of the outside of the level much faster. 

# Week 8 Devlog (Week 7 was the midterm, so I've skipped that number!)

**1. What specific techniques mentioned in the video stood out for you as particularly impressive?**

I was amazed seeing just how many 'chunks' the environment is broken down into. Many of the spaces in the games mentioned during the video felt wholly organic to me, as a player going through them. I wouldn't have been able to guess many of these pieces tiled anymore - even if I did have a hunch that many of the 'gaps' were covered by odds and ends (something I find myself doing to hide strange geometry, at times)!

Particularly, the compartmentalization of different components, and coming down to something more and more granular was very impressive, since it allowed for so much variety with most of the effort frontloaded for the work. 

**2. Would you see yourself using the 'Bethesda' workflow for your own level design  practice?  Why or why not?**

I think Bethesda's workflow works exceptionally well for projects of very large scales. In much of my personal work, I find myself not needing to craft such gigantic spaces, and the spaces I have made up until now have all been fairly unique with set pieces (something that is doable purely because they are small scale projects). For these small scale projects, I think Bethesda's workflow has a lot of overhead for very little reward if most pieces are being used only once or twice in the entirety of the game. On larger projects, or even projects that are small but with many repeated parts, then I would see myself using the concept of kits. 

The thing I found most useful to use in my own process on smaller games was their iterative process. Getting a blockout done quickly as possible, and into a playable state, and not letting artwork be the bottleneck is something I have struggled with in the past. As a design and art student, the visuals cement a lot of the environment for me, and I get a bit too fixated on perfection. 

**3. Switching gears to your own final, why did you pick the project you're doing?  What interests you about it, and what do you hope to learn through the process?**

I chose to stick with my own project for the final. To me, carrying this through to the end will help cement the process in my mind. I also struggle greatly with environmental storytelling, and making a space feel like it is 'lived in'. I've paired with Beau, and Jude on this final, and they have already helped greatly in fleshing this into not just a series of spaces, but into a world with logic and flow, and meaning in the pieces selected so far. I fall hook line and sinker for fantasy spaces, and with the two of them, we came up with a great concept to meld two architectural styles into the same space to craft a story between the two areas. Rather than rely on potentially colonialist narratives, the collectables are being shifted to something restorative in nature. 

While I have a little bit of experience in lighting, this is a skill I want to refine further, along with being able to place props so they have meaning. I am a bit more confident in my modelling and texturing skills, but it will be nice to be able to brush them up on a cohesive environment, rather than on one off pieces. 

# Week 6 Devlog

**Did any examples from the book make you consider new ways of thinking about proportion and scale in your mid-term?**
**Now that you have at least one playtest under your belt, what's your next goal for this mid-term?**

The portion around human scale was one of the most interesting sections of the reading for me. Specifically, the line that said "While something that is monumental in scale makes us feel small in comparison, a space that is intimate in scale describes an environment in which we feel comfortable, in control, or important." The monumental scale is something I did not nail down in my first playtest, and that I am attempting in my current iteration. This is in part based on the great feedback I received from Chris that my main building did feel small. It lacked the grandeur that was present in many of the cathedrals and churches in Italy (and specifically the one that I was referencing), in part due to this smaller size. Considering these proportions with the human in place, I intend to continue to upscale my main building, so it looms above the player's eye level. This 'monumental' feeling is something I want to be able to convey to the player, as the building (which is in part in ruins) should feel like a monument! A grand, looming testament to time past. 

The second, relational portion to the scale of the player is "in addition to the elements that we use in a building, the dimensions of the human body also affect the volume of space we require for movement, activity, and rest." As I am using a grappling hook in my level, some of the side rooms were tight, and required careful maneuvering that did not reflect a grappling hook's more fluid motion, nor did it feel as freeing (or as large a leap) to scale gaps with it. Increasing the building size will add some more room for maneuvering for the player, but also will emphasize the gaps. 

It did make me wonder - incidentally - whether the player's own height will influence their perception of objects in the game based on this. I personally am 5'2, and never consider being a separate height in games without a reference (like another character that I know for a fact is 6'). It makes me wonder if someone who is taller (or shorter) than I would experience this space differently than I do, considering they only have their player's virtual scale to go off from. 

Additionally, where my main structure was lacking, was in the relational scale. The scale of the environment was about equal to the size of the building... which made it feel small just in comparison. I didn't consider until reading this chapter the difference between visual and mechanical scale. The mechanical scale - described as "the size or proportion of something relative to an accepted standard of measurement" is impossible to discern on the approach to the building, both in the spiral around the cliffside, and the direct approach from the city. This means my building relies entirely on visual scale before the player has reached it. The size of the cliffs, but also the size of the inclines leading up to it, had reduced the visual scale of the building due to not providing a strong contrast. Scaling down the size of the cliff, while also increasing the size of the building, will improve the visual scale during the approach, so the player still is presented with a sense of grandeur before reaching the building. 

Unrelated to the discussion of scale and proportion, I do intend to continue to make my current level feel more tactile by increasing the juice on a few of the mechanics, and making sure they provide appropriate player feedback. This is my current goal, along with making those scale changes that came out of watching playtests. Lastly, I would like to make this webGL compatible, but I am not entirely certain I can ensure the raycasting works better to make my blockmesh more accessible to play. 

# Week 5 Devlog

**1.How do you feel about Ueda's approach to architecture in level design, taking into account the other examples we've looked at so far?  (Naughty Dog, Witness, Half Life, Bruder Klaus Chapel, etc)**

Ueda's approach I much prefer to hear about. There is a story behind the buildings that I find entrancing to hear about. Conceptually, however, I would find it much more difficult to integrate Ueda's approach into my level design toolkit. Conceptually it is easier to apply the Naughty Dog methodologies - they have certain techniques used to guide the player, and make an experience. Ueda is making a space first, and then adding the experience into that existing space. Personally it would be more difficult to not have a structured goal in mind first, and I would struggle making such a large, fully explorable space feel lived in, and avoid the mentioned fetch quests. 

Architecturally, I think Ueda looks at the big picture as well. So much of his work has a strong contrast between the organic, and the manmade, with a heavy emphasis on how things become run down and crumble over time. This ancient, lost feeling is a distinct difference from things such as the aquatic center - which is modern and new - and the Klaus Chapel - which is intended to be ethereal, and a monolith of its own. Ueda's work has a feeling of reclamation by the land, and the landscape plays just as big a part as the buildings themselves. 

As for the interior designs, I can appreciate the crisp, clean interiors of the Witness, and Ueda's slow crumble into decay as well. Both have captures a profound sense of longing and loneliness, with how expansive the space is and how few (to no) people are seen among them. It is an escape from the bustle of a city, or even a suburb, where people are escapable. But rather than be untouched, it is what is left behind in each area that hints at what might have been, leaving a yearning to see each space in its glory once more. 

**2.What do you feel are the biggest challenges for you on this mid-term right now?**

One big challenge on my midterm is making the mechanics working smoothly. The raycast is a little bit janky in the WebGL build, as compared to a desktop build, which makes playtesting and getting feedback a little more difficult. 

My second biggest challenge is the scale: I don't want the level to feel like a slog to walk through, however, I feel having the main building be framed on the mountain is an important view in the approach. This unfortunately increases the walk time, and thus I think the walk will need to be more interesting in the future. 

On the topic of scale, the building scale itself is a large challenge for me. Right now it looks fairly large on the exterior, but ends up feeling quite tight on the interior, which I am not certain supports a mysterious theme. 

# Week 4 Devlog

**1. Which space are you going to be the subject for your midterm? What draws you to that space?**

For my midterm project, I am inspired by two spaces. The first space, which is an inspiration for the approach and exit, is the area surrounding [the Sanctuary of Santa Maria Dell'isola](http://www.santuariosantamariadellisolatropea.it/it/) in Tropea, Calabria (in Southern Italy). 

View towards the town      |  View Towards the Ocean
:-------------------------:|:-------------------------:
![](https://i.pinimg.com/originals/60/31/99/6031998ecf8e7a480f76c510fce01c9f.jpg)   |  ![](https://www.italianways.com/wp-content/uploads/2017/01/santa-maria-isola-4.jpg)

I am drawn to the vastly varying elevations within this space, and the way that this outcropping of rock sits separate from the main town, a stark contrast against the flat waterline of the ocean before it. There is also an interesting, semi-secluded rock formation behind the cliff face, looking out onto the ocean that makes for an interesting loop around scenic view, should the player enter or exit this area. It is interesting from every angle, and approaching the building itself requires the player to descend to this flatter, less tense space, and then ascend back upwards into an area with more edges and energy. 

Since I cannot find an interior view of this space, and I am not familiar with the building interior as I am with the surrounding town, my second inspiration is the [San Simeone Piccolo](https://en.wikipedia.org/wiki/San_Simeone_Piccolo) in Venice, Italy.   

Exterior     | Floorplan and Cross-section
:-------------------------:|:-------------------------:
![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/San_Simeone_Piccolo_%28Venice%29.jpg/800px-San_Simeone_Piccolo_%28Venice%29.jpg)   |  ![](https://www.wga.hu/support/plans/s/scalfaro/simeone.gif)
 
It is still Italian architecture, and I wanted to keep the geography similar enough between the coastal inspiration and the architectural inspiration. The tall spire atop a tall mountain, surrounded by flat sand seemed like the perfect weenie to view from the vista of the town. The interior feels large with the domed roof as well. It leaves plenty of verticality for the player to scale up and down, especially if the ceiling was changed for exposed rafters. Additionally, the interior space is quite open, and branches into a few side rooms for the player to explore on the ground level as well. 

**2.What mechanics will you use?**

I intend to use the destroyable terrain, grappling hook, and the lock and key mechanic! 
The grappling hook is what is being taught to the player, and the other two mechanics are already known. 

**3.This week's reading offers a treasure trove of inspiring architectural techniques to facilitate movement through space.  Which examples and techniques presented in the book might you consider using for your midterm project?**

The segment about the approach is what got me thinking about transitioning from an outdoor space, to an indoor one, and back to an outdoor one. The current level plan I have drawn was intended to guide the player to a vista, where they then will make a spiral approach to the weenie main building, getting a full view of it before entering inside. With the inspiration of the original building, it may make the most sense to consider a combination of the recessed and the projected entrance, in line with the original architecture. Internally however, most of the entrances will be flush, with the use of embellishment to draw attention to where they are (or, where they used to be). Experience wise, it is a goal to create this air of mystery - to have this lone building set upon it's natural pedestal, and to have the  player ponder it on their winding approach until they finally get to enter and explore the presented space. 

As for the types of space the player is journeying through, I wanted to ensure it stayed fresh to the player as they progressed. My intention was to have them go from an open outdoor space, to an enclosed building, that transitions to being open on one side on the second floor so the player is able to partly scope out where they intend to go as they progress. 

Additionally, there are small rewards intended for lingering, or exploring outside the designated line, though the first  true collectable is likely to be picked up if the player continues their direct entry into the building (which would be beneficial, as it would encourage the player to try and find the more easily missed collectable. 

Most of all I am interested in using the transition between the proposed styles of space, more than focusing on just one for the entire level. 


***


# Week 3 Devlog

**1. Are there any architectural techniques or stylistic approaches used in Bruder Klaus Chapel, or the Hadid's London Aquatic Center, that you might consider applying to your own work?  If not, then what other spaces inspire you?**

In the London Aquatic center, the architectural piece that I can see myself using in my own work are the individual podiums that were pointed out. Having individual vistas for the player to look out from feels like it would be a great place to have as observational points (for a weenie), but also just to provide the player with different vantage points to see both their journey, pathway, and out into the larger world that they would likely be venturing into. Something I need to consider further however is the materiality, which was brought up here. It comes more intuitively to consider what is inside the space, rather than what it is made of, but there are lots of different ways a space can be affected by how it's made. Walls can be defined as walls, no matter their material, but they would give off a different atmospheric quality if it were made of brick, versus if it were made of sheet metal.  

Of the chapel space, the fact that it stands out in the middle of a field is what is the most striking bit to me. You can see trees lining the edge of the photograph, but the chapel is alone, standing tall like a monolith. It has its own space to breath, rather than be shrouded in the environment around it. The idea of having breathable space for some important structures makes them more powerful in the space, but also makes the journey there more focused. It isn't something to stumble across (and thus wouldn't likely suit a secret hideout, in the current context, as it feels much more open), but as something to deliberately head towards. I am personally a bit uncomfortable with the narrow holes that allow in slivers of light - while Hosking describes this as being an inviting, seemingly infinite space with an air of mystery, I see it as feeling much more claustrophobic. They're narrow enough to give just the smallest glimpse, which feels very restrictive (both inside and outside of the chapel). I think this highlights that different spaces have different emotional resonance for people who view it, just as other forms of artwork may affect their viewer. I did, however, see the mystery and ambiguity, and the notion of 'less is more' is something I would consider using in spaces to entice the player to come see more of. 

One additional inspiration for me in design is (generally) architecture that transitions seamlessly from 'indoor' to outdoor space. It isn't as feasible in Canada (with the weather), but I recall on a visit to Italy the lovely visual juxtaposition between arches and green space. ![](https://lh3.googleusercontent.com/pw/ACtC-3d2A5Yb8z4NLe-op_l643GFdVrWL2HnTvVtMN_EgvQ9SG0iCmXSJ9x33UAD8QAuY1UxZHBg4nqEJAtHm4nqUxVdrDh-HlGR2kfLId8I4vIuH_lLS0O1i_lpVJbdBEeOKsKz6pvbrHrwz95i1nkjztH1aQ=w962-h542-no)
It feels very inviting to have this simple transition into walkways, and then that further transition into truly indoor spaces that felt like a gradient of space more than two distinctly separate spaces (a building and the outdoors). 


***


**2. Find a picture on the internet of a space, structure, an interior of a real-world room. It needs to be architecturally distinct, that you feel has potential as a gameplay space.**

![](https://images.unsplash.com/photo-1556718537-5bbbe0ca0b67?ixid=MXwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHw%3D&ixlib=rb-1.2.1&auto=format&fit=crop&w=967&q=80)

1. Creeping around on the rafters to avoid detection from anyone below - stealth gameplay that encourages the player to drop down at the right moment to take out unsuspecting enemies, and to eavesdrop. _Line of sight and noise based stealth_

2. The player can collect and compare papers from the table (and elsewhere) to unravel a mystery. _Logic and cryptic style puzzles._

3. The player can climb up and down from the windows and from furniture. _Platforming and climbing using footholds._
# Week 2 Devlog

**1. Which tips did you find most useful in the video and how would you see yourself using these tips in your own practice?**

One tip I found particularly useful was the jump test - seeing where the player may try and jump up, and marking it as a spot to cover up, or make look further inaccessible seems like an excellent playtest method (in both 2D and 3D games)! I think this would extend to other movement controls as well, like potentially a dash-style ability. Certainly it is frustrating as a player to think certain ledges are the intended path when they are not (but equally as frustrating is having a grabbable section not look like it's something to interact with). 

Additionally, I find myself often being drawn to using volumetric style lighting, and so the section on lighting really resonated with me. Even though it is heavier on processing power, I believe light is such a good way to guide players in a level (and I thin additionally, they can give a player or playtester a sense of the atmosphere of the level even before all the art is in the game. Is is heavily in shadow and darkness? Blindingly bright? Patches of warm light? Or something more cold and sterile? All of these act as both good blockout and good vibe additions. 

One tip I found myself unintentionally using the entire time, even before watching the video, was framing and composition, which may be because I come from an arts and design background. I also despise my camera being stolen in games that otherwise have free movement, so I found myself quite heavily considering what the player would see from many points of view, and tried to guide them to the best spots with the layout. 

**2. Were there any tips or techniques that personally didn't resonate with you, or you felt yourself wanting to try differently from how Naughty Dog used them?**

The movement technique didn't personally resonate with me, but I am also not as well versed in animation. It seems less directly impactful in projects that may have fewer iterations on the testing level, and if I was to forgo any of the points mentioned, it would be this one. I would be more likely to consider repetitive motions, rather than  a one of motion that a player has the chance to miss. It felt like it had the least payoff out of all the tips, and it is something I personally  notice less when I'm playing as well. 


***


# Week One Devlog

**1.After seeing the video, do you personally feel more drawn to the more traditional approach of engaging in architecture pre-Wittkover? Or are you more interested in in how Wittkover abstracted everything in Alberti's projects?**

After hearing both points of view in the video, I am more drawn to the traditional approach of architecture. I appreciate Whittkover's point of view, and I enjoy his fourth topic of proportions and the geometric ideal. However, I find myself still preferring to know the cultural context of the structures being presented. Additionally, I disagree with architecture being a purely mathematical and scientific pursuit. I think there is benefit to the geometric study of the buildings. Removing 'ornament' from a building can provide insight to the layout, and to study the interconnection of various spaces and forms. However, removing internal 'ornamental' elements, like columns, and removing detail in the distillation process I think negates the ability to consider the flow of the space, and how people are likely to navigate through it. This especially stood out in the Villa Cornavo diagram, where many of the interior structures that would guide a person through the space are removed in Wittkover's diagram.

**2.Can you think of a building where you live near or visited where its appearance is at odds with its purpose? Where the architectural form clashes with its use? Feel free to riff a bit here. Picture would be nice but optional.**

Toronto is a bit of a mishmash of architectural styles as a whole. I always considered Casa Loma to be a historic example of clashing form and purpose. It was originally intended to be a home, first and foremost, for its creator, and his family. The architecture itself is beautiful, and encompasses a gothic style, however, it is the scale of the architecture that was the downfall for its original intended purpose. It was the crushing debt of building to such a scale that I believe is where the clash lies, as not all the rooms were finished, and the owner had to give up the building as he was unable to cover the costs as private residence. In the building's lifetime after being a private dwelling, it went on to be a luxury hotel at one point, and then was operated more successfully as a tourist attraction for many years afterwards, as a museum, and during Halloween, as a haunted house. 

More reading about the history can be found here: https://casaloma.ca/history/

Overall, the unfinished building has always seemed confused as to what purpose it serves. It was so difficult to find a proper use for the building, that historically it was almost demolished altogether ( https://attractionsontario.ca/attraction-listings/casa-loma/ ) Even in recent years, there is some debate about its worth keeping, and whether or not it should be demolished (as in this article from The Star https://www.thestar.com/news/gta/2011/05/22/why_are_we_trying_to_save_casa_loma_when_we_could_just_tear_it_down.html )

Less historically, portables were the worst buildings for classes to be run in. They were functional in the sense that all the students could fit, but they lacked the necessities to make it a suitably useable building all year round for classes. Oftentimes it was stiflingly hot as summer drew near, and frigidly cold in the winter (to the point of needing coats during class) due to thin walls and poor heating in the construction. Aesthetically they were terrible to look at, and often clashed with the main school building's sturdier looking architecture. Additionally, the dimensions of the portable often ended in suboptimal desk layouts inside, which meant structuring a class space was all the more difficult. 

