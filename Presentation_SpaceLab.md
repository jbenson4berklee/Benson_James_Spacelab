Spacelab Presentation Doc
By: James Benson
-------------------------
Goal: Talk about the Spacelab code for 8 minutes and know enough to answer questions for 2 minutes

In order to do this, I first listened to the piece (both code and actual song) a couple of times while researching who made the code

Introduction: Who?

Kraftwerk - German electronic band formed in the 1970s making electronic music (this is a cover of their song)
Album - The Man-Machine (Remastered)
Code - created by David Siah (the person who commited it to Github, idk who unless him made it)


After listening and learning about it, I needed to put my thoughts and research into two sections

- Aesthetic Critique
- Code Critique

-------------------------
Aesthetic Critique

Listening to Spacelab, I knew off the bat that this was going to feel very retro-spacey (almost like old Star Trek movies/shows from last week)
My thoughts on the Aesthetic will break off into two topics

- Looks/Feel
- Musicality

Looks/Feel

While this piece is a cover, it still fits the theme of future back in the day like Kraftwerk was trying to do with their music
What's better is that using Supercollider like an instrument for their song is almost the same as the band pushing electric instruments into the norm with their music

Musicality

The piece follows the form of the original song to the letter, which is really cool to see how close they got
Part of me wished they did something more in terms of style or instrumentation to add a bit of supercollider goodness to it
All of the instruments, however, were very similar (if not identical to) the ones used in the actual song (that's impressive)
This is because they were the first to use these analog synthesizers and drum machines in music

-------------------------
Code Critique

While I'm not a "master coder" there are some critiques that I make on the code
Things I know are 
- SynthDef and amount of Ugens in each defined synth
- Different waves and them being added to the server
- All of the arrays and numbers changing how the instruments sound/play
My thoughts on the Coding will break off into three topics

- Pros

Code follows all the forms of the song originally made
Code is organized throughout with comments at section heads
Code labels everything in numerical order and group to find easier
Added start and free instead of shortcuts when playing music

- Cons

Code takes multiple sections to load in order to start the song
Code follows the song without any vocals (which can be played through recording or wavs)
*hard to be negative when it sounds so close to the piece

- Overall Learning

I added this section just so I can take away something while looking at the code (since there is a lot I don't understand)
The main thing that I looked into and found interesting was how they were getting multiple sounds to play
This was because of the parallelizing event patterns (Ppar, Ptpar, etc.) and parallel sequences to embed values in a list (Pseq)
Also uses Pbind to grab instruments into patterns to be called in for events later (better for calling in sections)

============================
Citations:

- https://en.wikipedia.org/wiki/Kraftwerk 
- https://doc.sccode.org/Tutorials/A-Practical-Guide/PG_06d_Parallel_Patterns.html 
- https://github.com/rdwrome/347sp26/blob/main/04.140DUE%26analysisHOWTO/spacelab.scd 