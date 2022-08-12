# [CppCon 2018: Stoyan Nikolov “OOP Is Dead, Long Live Data-oriented Design”](https://youtu.be/yy8jQgmhbAU)

Showing a real-world production system made with data-oriented design, comparing it with object-oriented programming.

Can a browser engine be successful with data-oriented design?
Yes

The frame rate is not so great.
And the exact number is around 13, 15-ish frames per second.

![](f557127a5de9b3db9471a686a602afd5.gif)

Let's see what we did.
We got around 50 frames.

![](27e6b93c3acded6e9ec8bffdfbc70da7.gif)

How that was implemented
The idea for today will be to design a specific system, to look at a design made with object-oriented programming,
then to redo it with data-oriented design and see the difference between those two.

![inheritance hierarchy](what-is-so-wrong-with-oop.png)

Diamond inheritance and whatever.

![](oop-data-with-operations.png)

In the end, you end up with those giant objects with a lot of unrelated data in them
that you poke in different parts of your software.

Enemy

- data about its physics
- data about it's AI
- data about it's rendering
- and so on

Every time you access object for instance to draw it, you're actually polluting your cache and getting a lot of data from the other stuff
that you're not using right now.

Object-oriented programming has the feature of hiding the state in many places.
All these Booleans, all these hidden ifs in your methods that in the end increase substantially the complexity of your code.

![](data-oriented-design.png)

Separate the data according to its usage.

![](data-oriented-design-the-gist.png)

We try to use data where necessary without polluting our caches and trying to keep our logic simpler.
We embrace the data, we don't try to hide it.
We avoid hidden usage.
We try to avoid virtual calls.

It promotes domain knowledge.
You cannot separate well your data and build a good system if you don't know that data, 
if you don't know the problem that you're solving and the system you're designing.

Let's design a system for animations from the browser engines

- transformations
- moving text
- opacity

![](animation-definition.png)

Basics:

- textual definition
- key frames
- duration of the animation

We can modify different types of properties and this have a real impact on our design.
We'll have to interpolate different types of C++ structures or objects or whatever.
We can have numbers, colors, transformations, and so on.

This definition is not static.
We want to allow the user at runtime to modify the animations.

Let's try OOP

There is a class called Animation

![](class-called-animation.png)

It inherits six other non-trivial classes.

Most common operation, which is ticking or updating an animation, that is from time and the definition
to generate the new value for this frame of the property that we're changing,
the new color, or the new position of our elements.

![](code-of-chromium.png)

There is the method called ```ServiceAnimations```.
It takes the current time and it calls update on every animation pointer that is in our collection of animations needing update.

Reason for iterating over another temporary vector 
in this call stack, but also probably in other call stacks, they are deleting from the original vector.
So we have some unclear lifetime semantics.
It is very difficult for us now to know when those animations get created and most importantly when they get deleted. 

Update method

!()[update-method.png]

Hidden state: if there is no timeline, which is some pointer, whatever, they return false.
So the animation do nothing in some condition, but we're already paying a big cost just for this if
because the animations are all located on the heap, so we're just touching that field just to see if it's set or not and we are paying for a cache miss.
And we might be having a lot of branch miss predictions as well, because if we have a good mix of active and incative animations, the branch predictor will probably get confused
so we're paying some performance cost and we're exponentially the states and the complexity of our system.

If we have this content, which is another condition, what we do?

![](the-keyframe-effect.png)

We delegate, actually, the animation to another class, which is held in the declaration of our animation as a member.

16:00

You can think of this member type as a shared pointer.
So, we are again paying the cost of a possible cache miss.

This ```AnimationEffectReadOnly``` is actually the definition of our animation.

Next up, we're going to update our value

!()[update-our-value.png]

In some cases, the animations have to call an event. Happens.
So, if there is an event delegate, we'll call an event condition,
and here we have brought coupling between our animation system and the event system.
Moreover, we have no idea what the on event condition will actually do, so it might call JavaScript, which will destroy all the whole data that we have in our caches,
it'll have to load all the call data for the JavaScript, execute whatever it's doing,
and they you'll have to reload all the data thay we just threw away.
So, a possible very heavy performance heap.
There are probably also some instruction cache misses because we don't know where this code is going in our giant source.

We want to be able to interpolate different C++ types because our animation could be on a color, number, whatever.
In classic object-oriented programming we want the method that is different depending on the type that we want to interpolate
and they have different sizes.
Virtual functions and abstract class.

There is a class ```Interpolation``` which is abstract and it is inherited for every possible type that can be interpolated
and the virual ```Interpolate``` method does the magic.

![](virtual-functions.png)

This type of dynamic type erasure in C++ is verty costly to do.
You have the cost of allocating all those interpolations.
In our example earlier that's 6000 animation so 6000 of those and you have the very likely cache miss
when you call the virtual and a very likely instruction cache miss depending on the types of properties
you're animating.

Dynamic type erasure - data and instruction cache misses

Finally, we have calculated the new value, the interpolation did its magic. We have to apply that new value to the properties, to the objects that are being animated, and again we do it in a very straightforward manner. We have a member variable target, which is the element that will receive the new value.

![](apply-the-new-value.png)

19:30

And again, we bring some coupling between the systems because now our animation system,
whose only job was to calculate new values according to time, knows about the document object model,
about the styling system, so that it can call the appropriate method (```SetNeedsAnimationStyleRecalc```) of the element.

![](SetNeedsStyleRecalc.png)

20:30

So we were doing simple animations, now we're walking up the DOM tree.
We're again changing the context of our program.

Recap

To do our animation, 

- we've used more than six non-trivial classes, 
- the objects contain smart pointers to the other systems, they are coupled with the other systems,
- for the interpolation we use abstract classes

Let's try data-oriented design

# Комментарии (сначала старые)

- DOD seems to address low cohesion problems. i.e. bad OOD
   - … Object Oriented and "Data Oriented" aren't even conflicting ideas. OOP/OOD doesn't mean virtual functions and massive inheritance hierarchies. … Hopefully we can integrate these ideas without repeating the 90s.
- A better title for this talk would be "how picking good abstractions improves performance". Nothing died here.
   - data-driven is still OOP but without encapsulating the behaviors. I don't believe encapsulating behaviors to a class is NOT required by OOP design. It's all about ABSTRACTIONS. 
   - data-driven using OOP paradigms from the language, but data-driven can also be implemented without OOP paradimgs.
   - I think OOP is dying. That's mostly because it never works very well for real world problems.  It works well for big companies that want to couple you to their frameworks.  Some of the other killers are mutability, ridiculous concurrency mechanisms, STL, unit testing, and now ECS.  The main cause of death is failure to scale to very large designs, and the coupling between derived and base classes which unit testing sniffs out (something about bananas and jungles).  This performance problem which ECS solves is definitely not the worst offense of OOP.
   - OOP is quickly running out of defining features.   First, inheritance was found to be mostly harmful.  Then encapsulation.   Of the big three, there's what?  A significantly weakened form of polymorphism? 
- Mike Acton changed the industry
   - programmers just didn't realize how memory could affects performance.
   - Cache locality is a reoccurring topic in C++ conferences, like in "std::vector vs std::map".
   - … I'd be very interested to see the L2 cache miss rates on your projects
   - I watched Caseys Handmade Hero project for quite a while and he seems to be progressing very slowly. … A lot of his bugs would also have been prevented by proper C++ and not his "C with function overloading".
- Why is it not called cache-oriented programming?
   - That's a good point - this was more about how to design code to operate to the particulars of CPU caches. To the extent this is advantageous to do it is kind of indicative that modern CPU architecture is not be well served by our general purpose programming languages. Seems like what our programming languages do and what is most optimal for CPUs just becomes a wider and wider gulf
   - It is like database design.  Large disk latency means you need to make things fetch in the next needed data as sequentially as possible.  Moore's law hasn't kept up for memory latency and it is more and more like disk over time (though the latency is pretty constant except in NUMA).
   - Because not every machine has a cache, you use the same design scheme as you would have when programming an Atari, data oriented design, all programming, is about transforming a set of data into another set of data, and it says that's what we should be focusing on instead of pretending we can plan how a system should be structured best before actually testing it, in oop you preplan the structure you have, dod you test the simplest implementation and let the system tell you how best it wants its data laid out, it says if the first thing you need to do is add 2 + 3 it says dont pre suppose the problem by creating a class that handles any possible case for the left and any possible case for the right, you just add 2 + 3 and then see how your system handles it and you move on to the next problem you need to solve being as efficient as you can be by just solving the problem in front of you, letting the data you get back from your system guide you in your design. It's much more than the cache, it's very reactionary instead of putting your ideas of how a system should be made, at the forefront, its constant testing letting the machine tell you what it's like best. You're thinking about what the gpu likes how long things take from disk you use that on how to structure and layout your data.
   - Because cache orientation is an effect or data orientation.
   - Because cache optimizations aren't the only optimizations that are easier to do for code written this way. Vectorization, SIMD and multithreading are all easier to add to DODified code as well. And if the CPU doesn't add AVX instructions for whatever reason, then adding them by hand with compiler pragmas or intrinsics is still possible (the same can't be said for OOP code). Also, DOD is not just about memory performance (faster+fewer memory acceses), it could also be about memory efficiency (using less memory). You could have a program that keeps cache misses to the absolute minimum, but now your program uses up 50 gigabytes of ram if you eliminate all unecessary buffer resizing (because copying std::vector every frame undoes all of our highly sought after performance gains). You could do some buffer recycling to decrease the memory consumption to 25 megabytes with resizes never happening more than once in a blue moon, but now your program has 2,000 extra cache misses every frame.
   - Because it is not only the cache, it is also the branch predictor etc. , they all get affected by the core OOP principles
- … With OOP it generally will dynamically handle all the data types, allocation, and things automatically which makes it far easier, but that does not mean that at times, replacing classes with Structs and making your own data handling ways, linking it all that way is not somehow worse. There are plenty of examples of programming with "data oriented design" as the textbook writers call it I guess, and it has aged well. I find less people actually do it that way, simply because it's harder and they like to believe they are "Great" when they are "Not so great", since OOP lets them do things automatically quite easily. It is a waste of time to manage memory and optimize everything when you can just spam things into a place like Java that automatically manages and sometimes hogs memory, than make a whole memory allocation class yourself, and make it all work manually, but generally you'll shave off every bit of performance that way. …
- In HPC data oriented design is the norm, it comes from the way people used to write programs in FORTRAN where not even structs were available.
   - Exactly, it's all about locality, and the same is true for embedded systems which get crazy heterogeneous but have biannual hardware release cycles instead of 4-5 years in HPC. It's like HPC with attention deficite disorder. "Look! A new instruction set! Pack it to the other seven SoC components! Add another on-chip interconnect! Use MPI to offload from Cortex to M4!" Those idiosyncratic EVMs are perfect for evaluating hardware abstraction, though!
- Is it necessary to master OOP to go to DoD?
   - This is still a kind of OOP.  It's just making different choices about how to divide the objects -- grouping things based on their usage and making duplicate copies of "shared" data where necessary rather than actually sharing it -- vs. grouping things by related logical concept irrespective of usage. "Classic OOP" just works, but it doesn't scale as well to large datasets or complex multithreaded usage.  This sort of design is better suited for that, but requires more external infrastructure to ensure that inputs and outputs are correctly propagated between the systems and that all the multiple copies of the data are updated as needed.
   - This is essentially the same as database design. What he calls "existence-based predication" the database types call the "first normal form". Since writing and interfacing with databases is one of the key things OOP was designed for it seems hard to see these concepts as adversarial.
- … “Designing your codebase with cache in mind” or “Cache friendly design”  or “Know your machine” would have been more appropriate. …
- … We know we pay for that use, but is not the performance problem there, he used templates, composition, not use IF statements in the Tick call, etc, etc, so, is a design, strategy, a way of coding to maximize performance. …
   - One of the main principle of OOP is to keep data&behavior together with collection of such objects. Both will lead to no efficient scenario for your computer.
- 6:20, it's not hard to understand: the same code from the base classes are used by different derived classes. It's the very rule of D.R.Y.: Do not Repeat Yourself. Reusable code, just like a lib. 
  6:55, you can send to a f() only a part of the inheritance of that class. Won't this solve the issue? 
  20:30, are you saying that whenever I call a base class, from a derived one, I'm missing a cache?!
   - And about the 1st: it's clear that derived classes reuse code from base classes (but this should not be the only reason to derive, see Liskov substitution principle). What he shows later is that the animation class in the original design is doing too many things - just because it can, since it has that much inherited code as you seem to like. The DoD version ended up much cleaner, doing a more specialized thing at a time, more efficiently, and leaving other tasks to other separate classes in a pipeline shortening the call stack (like updating the DOM, rendering, etc). He was still DRY, and no inheritance was necessary.
- … The argument that code is easier if it's in one place is very very old and it reminds me about the time when we were trying to switch our paradigm from "Spaghetti Code". We don't write such code anymore exactly because we learned to divide our code and use proper abstractions, separation and isolation. With DoD we can end up with a completely unmaintainable code. Once I had a chance to work with a particle system where struct Partice had more than 30 fields and a huge chunk of code used it. Fixing bugs was a disaster adding new features was a disaster but it was exactly DoD.
   - You can make garbage code in every paradigm. Ignorant people who program by accident and/or cargo cult are always going to end up with bad results. OOP isn't immune to this, or even very good at guaranteeing good results "by default". Taxonomies are entirely viewpoint dependent, and they are subject to change over time. Defining them statically tends to solidify them in your program. Designing all your abstraction in an ad-hoc fashion, before you even have a grasp on the entire program's data flow, will guarantee your code will be hard to follow and hard to maintain. Abstraction-first is absolutely the wrong way, and typically leads to encoding YAGNI-violating abstractions everywhere. Then there's the problem of refactoring them once your requirements (immediately) change... 
   On the other side of the coin, nothing about data-oriented programming precludes you from splitting up your code into logical units and separating unrelated code. Modules and namespaces and functions exist, and are isomorphic to classes and member functions. If you want a "this" pointers, just pass it as the first argument to the function and name the parameter "this" or "self". If you really, really want that "dot" method call syntax, uhhhh.... invent a language that isn't C/C++, or make a macro, lol. It isn't an abstract limitation of the paradigm is my point.
   - But let's stop attacking stupid strawmen/anecdotes of the worst possible version of each other's paradigm, and get to the root problem instead.
     Splitting that 30 field struct would almost assuredly be a good idea here. If most fields aren't used for every particle in every iteration, then you don't want to be loading all the unused junk into cache. Neither OOP or data-oriented programming save us from the refactoring pain, either. OOP gives us some tools - moving members around the class hierarchy, various composition/pointer based abstraction patterns, this pointers, but they're of limited use and there's large classes of data structure shuffling that isn't made easy with only those tools.
     A better tool would be some sort of "struct hierarchy typedef". The "this" pointer + inheritance is kind of like an anonymous-only version of this feature. Something like "using end_color = particle.end_pattern.color;" to alias all the fields of "particle.end_pattern.color.r ...color.g ...color.b" to "end_color.r end_color.g end_color.b". You could also support anonymous (unnamed) access, with just "using particle.end_pattern.color;", and then just use "r" "g" "b" directly, as if you had inherited from color. (anonymous access to r, g, b is not a great idea with this particular example, but the point is to show that it is a generalization of the inheritance+"this" concept). Let it be used in every possible scope - define it inside a module, namespace, struct, class, function, member function, for loop, if statement, anonymous curly-brace block, etc. Then you could arbitrarily compose structures the way you wanted them in memory, and be able to shuffle them to your heart's content, but minimize the number of changes you had to make to existing code in order to do that shuffling. You just add or edit the correctly scoped "using" declarations, and all your code would suddenly compile again.
     Another very good thing would be unifying "->" and ".", so that you only had to use one or the other and it would work for both fields and pointers. The explicitness is slightly nice, sometimes, but it makes it so all our code breaks whenever we switch between fields and pointers. Array and pointer access is already unified in a similar way, so I think we have some proof that melding like this can have at least some merit.
     Both of these changes could improve both OOP and data-oriented code.
   - … I think the main-point of DOD ist that you should think about the data flow in your application, before building your abstractions. You still get abstractions (maybe using OOP) but they might be different. As shown in the talk, they still have abstractions for different parts of their animation component. However, they decided to not have an abstraction for the Animation itself, because it would not fit nicely. They only provide it as an interface for other components.
- If you want data oriented programming, why the are you using C++? Just use C, and you'll be data-oriented like never before!
  It's quite funny how he talks about cache misses all the time... you don't want cache misses? Stop using pointers everywhere and allocate everything on the stack!
   - Because... the stack is made of magic and therefore no cache misses? What are you even talking about?
   - It looks like you don't understand how cache misses happen and how they're related to heap allocated objects. I wrote emulators for CPUs and emulated MMUs, so let me explain that to you. A cache hit happens when the memory page is loaded to the CPU cache, and when an address is loaded and it's found in the cached pages using a process called page-walk, where you check the TLB (Transaction Lookaside Buffer) to see if your address is already in the cache, or basically if an integer multiple of the page size (called VPN, virtual page number) or a block (depending on the architecture) is in the cache. If it's not, it walks to the second, and then the third levels of the cache, and then after failure, goes to memory and does a full lookup in the pages allocated there to find the physical address. If you allocate your whole object on the stack, your compiler will be able to fit all that in one memory page (because it's easier for it) or even one block, meaning that a single lookup will always get a hit as long as you're dealing with the same object in your program on LRU basis (Least Recently Used). On the other hand, If you allocate pointers, then the system may allocate them outside the page that is made for your object, which means that dereferencing a pointer will probably lead to a cache miss, even if the object's page in question is loaded in the cache, because it's not on that memory page of the object. So, I know what I'm talking about, and it's better to be respectful. No need for such condescending language.
   - First, modern caches work by cache lines. Page size is not relevant, a cache line is much smaller than a page. But more importantly, it does not make any difference whether the data is on the stack or the heap. The cache does not care. If you have a lot of data on the stack, accessing it causes cache misses just like accessing it from the heap. It's not going to be magically in the cache just because it's in the stack. It's all just memory.
   - Having all the data on the stack will just reduce the amount fracturing in your data. This is because the likelihood of getting a hit is proportional to how contiguous your data is. Remember that your CPU loads data in chunks. Of course if your object is 5 MB is size, then this is different. The smaller it's and the more contiguous it's, the more likely you'll get a cache hit every time you do a load. Throwing pointers everywhere doesn't help. You can't say "it's all memory" because you're fracturing your data when you use pointers.
   - Cache misses have nothing to do with whether the data are on stack or heap, but rather how far away from each other they are. You can easily have a cache miss on the stack by passing a pointer to stack variable as function argument through many functions and then accessing the variable in some deeply nested one. Also, you can also nearly eliminate cache misses on the heap by having all your dynamically allocated data organized in a continuous array or large compact struct with substructs, etc. You probably wanted to talk about passing data by value vs passing by reference(pointers), that's what matters.
- Is a good one-sentence summary “Architect your code to avoid branching and pointer chasing in your hot loops”?
   - good but incomplete. That's a good fit about code, but alongside you should also "architect your data to be read and written in consecutive blocks of memory (as much as reasonably possible)". You can do your code summary even with OOP design of data (all data belonging to object encapsulated in the same class/struct), but that will still hurt performance if you use thousands of such objects and you don't rearrange the data per their use pattern.
- DoD talks reeeeeaaaaallllly provoke OO-friendly audiences.
   - I've been working in OO my entire professional career and am pretty curious about DOD, but my bar to entry right now is trying to think about what I currently do and what it would look like in DOD.
