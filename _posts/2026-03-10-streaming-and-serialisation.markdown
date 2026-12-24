---
layout: post
title:  "Streaming & serialisation for Unreal open worlds"
date:   2026-12-24
categories: unreal serialisation worldpartition
author: Jonathan Moallem
author-link: http://jonjondev.com
social_links:
    - { platform: Bluesky, user_url: "https://bsky.app/profile/jonjondev.com", icon_class: "fab fa-bluesky" }
    - { platform: Mastodon, user_url: "https://aus.social/@jonjon", icon_class: "fab fa-mastodon" }
    - { platform: LinkedIn, user_url: "https://www.linkedin.com/in/jonjondev", icon_class: "fab fa-linkedin-in" }
image: /assets/img/streaming-and-serialisation/link_preview.png
description: Having worked with Unreal Engine's World Partition systems on a multi-platform, open-world title, I've put together the learnings and hidden pitfalls encountered along the way.
at_post_uri: "at://did:plc:pnjutx4jmndm3y52p22wxkfi/app.bsky.feed.post/3n5evjazahc2o"
---

[gcap-recording]: https://www.youtube.com/watch?v=seuzab73J2g
[gcap-slides]: https://jonjondev.com/documents/GCAP25StreamingAndSerialisation.pdf
[caps-github]: https://github.com/CapsCollective

As 2026 lurches into its final days, I realise that it would be over a year ago now that I was down in Melbourne, nervously delivering a talk on [Unreal Engine's World Partition](https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine) system at [GCAP (Games Connect Asia Pacific)](https://gcap.com.au) for a modest crowd of friends, peers, and otherwise lost conference attendees.

The stated purpose of the presentation, and the impetus of its writing had come from my own prior experience in working with the technology whilst developing an unannounced and since-cancelled open-world action title over the previous almost two years while working at [Gameloft Brisbane](https://www.gameloft.com/gameloft-studios/brisbane). I had found there was little information out in the open on working with World Partition; something that I very much wished had been the case when I started working on the project.

There is of course now a recording of the presentation I delivered (linked below), but given that I myself really dislike trawling through video content for information and that the video had not originally been made public, I thought it reasonable to provide a text treatment to hopefully aide those like myself (keeping in mind that the translation from talk to blog post is very definitely clunky, so I'd still recommend the talk as the clearer source of information).

<iframe class="video-embed" src="https://www.youtube.com/embed/seuzab73J2g?si=cHN5tiLg5b5GkX51" frameborder="0" allowfullscreen></iframe>
*Video link [here][gcap-recording] and you can download the slides from the presentation directly [here][gcap-slides]!*

One thing I maybe don't do the best job of explaining in the intro of the talk is why it's titled "streaming and serialisation". While the two concepts can be a concern in other kinds of games, they become load-bearing pillars for all planning and eventually, issues, in open-world games.

When we began the project back in early 2023, I didn't know anything about how to put together an open-world game and it was also a new problem for the studio. Luckily at the time Epic had just released [Unreal Engine 5](https://www.unrealengine.com) and it came with this big, blockbuster feature which was World Partition. As it turns out, that was exactly what we needed at that time.

There is so much incredible functionality in there, but to this day, the problem is that there's just not a lot of documentation and not a lot of information online about how to use it beyond the hundreds of getting started guides or surface level editor explainers. Making an open-world game is about so much more than just making sure a character can run around a massive world performantly and that's still something the user has to bring to the table, with tools, extensions and processes. Part of what I want to do here is make sure all of that information, the things that I would have wanted to know when I started out with it, is all in one place for those who come after. 

Contrary to popular belief, and like a lot of the Unreal Engine 5 hype, it's not an all-in-one solution and it's not magic, but there's a lot of people on the internet who want you to think so:

![Some examples of the misinformation out there](/blog/assets/img/streaming-and-serialisation/intro_misinformation.png)

The original talk was two things, which this blog post will mimic:
1. a high-level overview of World Partition's tools; and
2. a description of the systems and concerns we had in development related to streaming and serialisation.

It wasn't a how-to-get-started or a step-by-step guide with code snippets. Neither was it about asset streaming, to-disk serialisation, or even a deep dive on engine functionality.

You see, there is one level of information you're going to need about World Partition on what I would say is a "good day" when a designer is asking you why their quest isn't showing up. There is a *whole other level* of information you will need to
know on a "bad day" and that information is transient at best. This is one of the most volatile parts of the engine and it receives major refactors every single time there is an update, making even the talk outdated as I was writing it at the time.

## What Are Unreal's World Partition Systems?

### One File Per-Actor (OFPA)

First off, we have their solution for multi-user editing, One File Per-Actor (OFPA), which is referred to elsewhere in the engine as "external actors". When you're working on an open-world title, you likely have multiple editing users in the world at the same time and you can't have them constantly fighting with each other to checkout the whole map file.

If you've worked with classic Unreal levels, you'll know that you have a map, and then you have some actors inside of it. Works fine if you don't need to share the checkouts, but not so much if you need multiple team members editing at the same time.

Now if you've worked with sub-levelling solutions or [World Composition](https://dev.epicgames.com/documentation/unreal-engine/world-composition-in-unreal-engine?lang=en-US) in past versions of Unreal Engine, you'll have a map with other maps referenced into it. This gives you the ability to checkout individual sublevel map files, which provides the opportunity to have as many users working across the world simultaneously as there are sublevels. It's better, but still not as distributed as it could be.

One file per actor turns the whole dynamic of levels and actors on its head and asks "what if the actors reference the map?" So each actor, as the name goes, is itself now a file. With this, users can now checkout individual actors as needed.

![A diagram demonstrating the differences between map data structures](/blog/assets/img/streaming-and-serialisation/ofpa_diagram.png)
*The above diagram demonstrates the difference between simple maps, sublevelled maps, and external actor maps (in order from left to right)*

#### Anatomy of an External Actor File

As the actors now reference the map they're a part of, they will exist on disk in specific locations as determined by a simple set of rules. While the map files may continue to look the same from the outside, their actor and object content will now be stored in folders that sit under the `/Game/Content/` directory of the project.

At this point there is a separation between the concept of "actors" and "objects", where actors make up the majority of map contents, objects refer to any non-actor data usually stored in the map file, such as folders or other metadata. Actors will go into the subfolder of `/__ExternalActors__/`, and objects will go into `/__ExternalObjects__/`. These two folders are shared across all external actor levels in the project and is the same across all projects.

Then the files will be separated out by the path to the maps they belong to, using the path from the base of `/Game/Content/`. For instance, a map at `/Levels/Main/L_Main.uasset` will have its external actor files nested under `/Levels/Main/L_Main/`. It's useful to note that once external actor map files are moved around as some files can end up getting left behind at their original pathing while others get moved.

Finally we have the hashed actor file path (`/0/0C/ZNNHNWCBB9FG9K4BCQBQ4G.uasset` for example), which is a unique ID that's optimised for lookup from the editor, generated on actor creation and nearly impossible to collide with other users. Don't bother trying to read into it. It doesn't seem to mean anything from what I've found.

![Some examples of filepaths for an OFPA level](/blog/assets/img/streaming-and-serialisation/ofpa_anatomy.png)

#### Managing External Actors

In managing these potentially hundreds of thousands of files, Unreal provides some pretty useful editor controls and info. If you're connected to your source control, it will provide the same plus, tick, exclamation mark, and question mark icons you'd be used to in Unreal to indicate file status. If you're happy to work within the Unreal editor for the most part, there's a pretty good view inside of the builtin VCS tool that provides actor paths, names, types and status for ease of use. For changes affecting tens of files, it's often useful to sort out your changelists from here to get the most info possible.

If you're keen on working directly from your VCS terminal or GUI program, it's definitely not going to look as nice and it's going to be a little bit difficult to manage, though it's more information than we used to have. We used to just know you edited a map. Now we know you edited four actors in a map, but we won't know which ones specifically. It's workable. It's how I work with external actors daily, but I'm also not making changes to hundreds of actors at a time.

Good tip for you, if you do a lot of VCS outside of Unreal or you come across an external actor file path in a log somewhere, you can paste that last part of the hashed actor path extension into the outliner, and it should get you a filter down to the actor you're looking for.

![Some examples of the misinformation out there](/blog/assets/img/streaming-and-serialisation/ofpa_managing.png)
*The above images demonstrate the comparison between different views on the same set of external actor changes from the builtin Unreal VCS tool and P4V*

#### Workflow Considerations When Working With OFPA

As far as a summary of the feature as a whole, I'd say that your big wins are in reducing checkout collisions with higher granularity of changelists and fairly competent in-editor VCS support. This does all come at a cost in that if you do end up getting any checkout collisions it becomes a bit of a bargain down to the actor file of who gets what files and this can be painful when actors reference each other across the world. Additionally you have to be ok with using the in-editor workflows for a lot of the change management, especially if you need to get history on specific actors as the changelists and individual actor files will read as pure nonsense in an external VCS tool.

![A list of pros and cons for working with external actors](/blog/assets/img/streaming-and-serialisation/ofpa_considerations.png)
*The above provides a handy little pros and cons list from the presentation*

#### A Tool For Actor Lookup

As a bonus suggestion, I would recommend putting together some kind of tool for yourself if you do enjoy using those external VCS programs just to be able to pull up information about an actor without opening up the full editor. At the time of the project we had one of our tech artists put together a really cool tool that allows you to just paste in logs in order to highlight actors in the editor for you. I also put together a [short script](https://dev.epicgames.com/community/snippets/bRRr/unreal-engine-find-ofpa-external-actor-by-filepath) I could run in PowerShell when Unreal was not already open to pull up additional info about a given external actor file.

![The external actor lookup tool in action](/blog/assets/img/streaming-and-serialisation/ofpa_tool.png)
*The above image shows that lookup tool in action, looking up the requested OFPA actor by filepath*

### Grids

Getting into the meat of World Partition, we have the concept of grids - its core streaming currency. Grids define how the world is divvied up the into chunks that are loaded in and out of existence as you're navigating the world. You can have one or many of these grids and they do not necessarily need to be the same shape and size. When you're working to set up your grids, you want to be thinking about:
- the desired content density in any one of the cells they define;
- the available memory on your target device;
- your world layout in terms of vantage points, length of sight-lines, etc.; and
- maximum theoretical player movement speed.

It's important to consider these things together as they help identify realistic content density, layout, and functionality constraints that you will need to work to or balance the tradeoffs for. Questions like "how many cells worth of content running/visible is needed?", "how tolerant are we to seeing chunks getting streamed out?", and "how much do we want to influence player movement through the world?" are all important discussions to have at the head of a project.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/grids.gif" alt="World Partition grids in motion" width="70%"/>
</div>

#### Streaming Generation

Once these streaming grids are defined, the world undergoes a process called "streaming generation". It builds up an offline structure that it can use to determine what's coming in and out of streaming based on various conditions with an emphasis on fast lookup. If we're to look at an example of how this would work in practice, you might imagine having various actors placed around an open world map which streaming generation attempts to bucket based on the cells that they exist within as demonstrated below:

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/grids_streaming_generation.png" alt="A diagram demonstrating streaming generation" width="50%"/>
</div>
*Note that in the above diagram that all actors sharing grid cells are grouped together under three separate groups*

#### Runtime Grid Streaming Rules

Having bucketed our actors via streaming generation, the level streaming system that is built into Unreal can then be leveraged to allow us to bring them in and out of existence as "level streamings". This leverages the same state names of "unloaded", "loaded" and instead of "visible" it's "activated" (really it's the same thing). So if a grid cell is in a loaded or activated state, then the actors tied to the relevant "level streaming" are loaded or activated depending on the state of the grid cell.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/grids_streaming_rules1.png" alt="A diagram demonstrating streaming rules" width="50%"/>
</div>
*Note that in the above diagram that all actors of each generated streaming group are transitioned through streaming states together (red meaning "unloaded", orange meaning "loaded" and green meaning "activated")*

Please do note that the cells' contents are not exactly strict grids and can be a bit looser in definition for various spatial lookup reasons. For simplicity I make them appear perfect-ish in the diagrams across this article.

![A debug display of a live streaming grid](/blog/assets/img/streaming-and-serialisation/grids_streaming_rules2.png)

#### Dehydrating Actors for Streaming

What's happening under the hood during this process is that we're dehydrating the actors into, a World Partition "actor
descriptor" and "descriptor instance". It's not a ton of information per-actor, but it's enough information to know what the default object is supposed to look like. You can see the kind of information held in these data types below to confirm it's just the default object; it's not storing extra state at runtime for you:

![A screenshot of the data used by actor dehydration](/blog/assets/img/streaming-and-serialisation/grids_dehydrating.png)

#### Grids & Actor Streaming Configuration

Grids can be configured via the map's world settings, which expose the ability to add extra grids and modify their properties. The zeroth element in the grids array is your default grid. You'll also find some very helpful debug visualisation options. On each actor itself you then also have a couple of World Partition options including:
- the runtime grid property, which is the name of the grid (I don't know why it's free text. It really shouldn't be. Map check will tell you if you've typed it in incorrectly but why did they do this?); and
- the spatially loaded checkbox, which I would recommend keeping checked unless you really need to turn it off because
any references that go in and out of that actor will to start to create a big ball of persistently loaded actors in your world. It essentially tells streaming generation to just bump the actor it up to the persistent world so it's always loaded.

![Visualisation of grid configuration debug tools](/blog/assets/img/streaming-and-serialisation/grids_configure.png)

#### Streaming Sources

The rules that guide the cells streaming in or transitioning through the different states is determined by streaming sources. World Partition allows us to configure an actor that registers itself with the system as a streaming source provider (it doesn't have to be an actor, it could just as well be a `UObject`). That actor then provides a loading range (among other properties) to help determine which cells are going to be set to which states based on the transform it returns.

Commonly one would delegate the player as a streaming source provider, so we can imagine a scenario in which we've got a player in the world bringing various cells into view for streaming activation based on distance (as in the below diagram).

If we want to be smart about it, and let's say we know that the player is always moving forward, and that they're going to be moving at a high speed, we can additionally put a hemisphere shape on the front. As a result we can have these cells loading ahead of time, so as we arrive at a location that was in front of us, the cells will already be loaded and are available to be brought up for activation immediately.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/streamingsource.png" alt="A diagram demonstrating streaming sources" width="50%"/>
</div>
*Note that in the above diagram that cells are loaded via the streaming shapes (shown by the dotted outlines)*

As mentioned, the streaming sources don't have to just go onto the player and you can have as many of these as you want in the world. Putting them on arbitrary actors and loading far away locations can be very very helpful when you're warming up an impending teleport or you've got a far away sequence that you're cutting to, just to make sure everything's already loaded when you get there.

#### Configuring Streaming Sources

While you can configure your streaming sources manually, you can also just work with what's provided to you in World Partition out of the box, where the player controller is by default a streaming source using the actor's eyes of whatever your currently possessed pawn is. Alternatively you can leverage the World Partition streaming source component which actually gives you a little bit more control and you can register them yourself.

![A World Partition grid being debug displayed in editor](/blog/assets/img/streaming-and-serialisation/streamingsource_configure.png)

#### Tips For Working With Grids

When working with grids, the most important thing to keep in mind is that actors are not going to persist when they've streamed out completely. You can see this clearly if you force the game or editor to do garbage collection every frame. When actors are streaming in and out, they stream in and out with their original cell.

If you've got an actor that is in cell #1 and then you pick it up and take it to cell #2, after-which cell #1 streams out, then the actor is streamed out as well. If you need to, you can prevent it from streaming out by doing some renames and that will detach it from the grid cell and reattach it to the persistent level. If then later you come back to cell #1 with the actor and cell #1 is loaded back in, a copy of that object will be spawned. To tackle this, you may need to add some kind of spawner system or add a monitor to streaming in order to manage the lifetime of this object and avoid spawning duplicates.

I'd also note that you should keep your actor bounds to a minimum, because the larger they become, the higher the likelihood we get into grid promotion, which is where actors are put into into more and more persistent states as the bounds of its level streaming grows.

In addition you should also consider:
- making use of the inbuilt 2D/3D visualisation for debugging;
- using “block on slow streaming” to pinpoint streaming problems;
- leveraging sub-World Partitions for complex multi-world-in-world setups;
- using the World Partition Editor & Bookmarks to help with navigating; and
- noting that foliage & landscape auto-partitions with streaming proxies (don't delete them).

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/streamingsource_tips.gif" alt="A gif showing the World Partition grid debug display flying through the world" width="47%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/streamingsource_tips1.tiff" alt="An image showing the World Partition 3D grid debug display" width="45%"/>
    <br><br>
</div>

I'll add in here that during the Q&A after the talk, one audience member asked me about dealing with and debugging dropped frames from streaming. While I mentioned some of the debugging techniques (such as enabling blocked streaming to catch problematic cases), I said that we left it up to the streaming system to handle. I missed out on mentioning that it follows more or less the same rules as actor spawning hitches, in that you should look at the refrences on the actor, the complexity of the geometry being registered with the physics system and any heavy startup logic for potential causes - again, it's not magic.

### Data Layers

The other lever that we have available to us via World Partition is data layers, although "layer" is a bit of a misnomer as it's maybe better understood as a filter. The important thing to remember is that these cannot influence the actor state into being loaded or activated if the actual cell itself isn't in a loaded or activated state.

If we were to imagine putting data layers on two actors (demonstrated below), one tagged with both data layers #1 and #2, and one tagged with just data layer #1, and we set data layer #1 to activated, we'd see both of them come in as activated. If only data layer #2 is active, then only the actor tagged with data layer #2 is active. If both data layers are activated, both actors would stream in, and then if neither is activated both would be streamed out.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/datalayers_rules.png" alt="A diagram demonstrating data layer rules" width="80%"/>
</div>
*Note that in the above diagram that only actors tagged with data layers are affected by them*

Keep in mind that if the grid cell is not activated, none of the actors tagged with data layers are active, and it doesn't matter which data layer. The condition is by default an OR. You can switch this to AND as a world setting if you'd like, but I do find the default of OR a bit more useful.

#### Data Layers & Streaming Generation

It's useful to take a look now into how data layers interact with streaming generation, as they do not have a 1:1 relationship with regard to cells and layers. Actors are spatially positioned to cells, and those actors tagged to grids (which we can have many of), and can also be tagged with data layers. If we return to that original example where we bucketed our actors based on grid cell, we'll find that the tagging of an actor to a different grid cell or data layer creates a separate level streaming as so:

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/datalayers_streaming_generation_rules.png" alt="A diagram demonstrating streaming sources" width="80%"/>
</div>

The effective runtime cost of streaming is proportional to the number of streaming levels whenever the system is doing a lookup. As a result, the theoretical maximum cost would be `cells * grids * data layers`, or or more accurately, `grid cells * data layers`. This is only, however, per-unique combination of grid/cell/layers actually used in the world, so if it doesn't exist for a particular cell or for a particular data layer grid combination, it's not going to be generated.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/datalayers_streaming_generation_rules3.png" alt="A diagram demonstrating the dimensionality of streaming generation" width="60%"/>
</div>
*The above diagram represents each concept of grids, cells, and data layers as a dimension in streaming generation*

#### Configuring Data Layers

Data layers are assets that you create within your project and then you can tag them to actors. You can tag them with as many layers as you want. You will define your registered data layers via the world data layers actor that exists in World Partition levels. It stores details about which data layers are in use, how they should behave and what their default states are. To actually interface with it, however, you need to go through the data layers outliner window.

Data layers can be defined as assets to be either runtime or editor layers. In the data layers outliner, they can be placed hierarchically, in which case they're going to min to the parent's effective state. So if the parent is set to unloaded, all of its children can't go beyond unloaded (to loaded and then activated). If the parent is set to activated, the children can decide their own state.

I would recommend enabling `bUseExternalPackageData` on the data layers outliner to reduce checkout collisions when working with data layers on a larger team, and also note that you can use external layers to selectively include content with game feature plugins.

### Hierarchical Level of Detail (HLODs)

The HLOD system in Unreal allows us to generate proxy meshes that can be swapped out at further distances depending on the rules that we set up for them. If the world streams out a whole bunch of content far away from the player such as perhaps a large building or canyon-side that you should be able to see from a distance, we can use HLODs to automatically generate proxy meshes for these spaces so they are not empty or missing.

![An image showing off HLOD functionality in editor](/blog/assets/img/streaming-and-serialisation/hlods.png)

If you have a whole bunch of static meshes in the world and the system (or you, if you've manually grouped these under an HLOD), can turn them all into instanced static meshes. Cranking it up, it could then turn them into one big atlassed mesh. It could then simplify them geometrically, or it could even decimate the hell out of them. This is really useful for making sure that your far-off geometry is still visible and if you're happy for it to simplify down your silhouettes, you can get some really great results for a fraction of the performance cost.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/hlods_explanation.png" alt="A diagram demonstrating HLOD functionality" width="90%"/>
</div>
*The above diagrams show possible steps the HLOD system could take in optimising groups of meshes*

### Level Instances

Level Instances are Unreal's version of a prefab essentially. It's like a sublevel where you can edit them in-situ and it greys-out the rest of the world for clarity. You can then modify them and then as soon as you hit commit, it applies the changes to all instances across the world.

To create one of these, you can select a number of actors in your world, and turn them into a level instance asset via the context menu. It then separates them out from the map puts them into an instanced level that then can get instanced back into the original map.

It should be noted that level instances are unpacked at PIE or cook time into individual actors in the world (i.e. it doesn't keep any knowledge of the instanced map file).

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/levelinstance.png" alt="An image of a level instance being edited" width="65%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/levelinstance_explanation.png" alt="A diagram demonstrating level instance data ownership" width="25%"/>
</div>
*The above diagram illustrates the data ownership of level instances during editor time*

### Packed Level Actors

Similarly we have packed level actors, which look the same, but serve quite a different function. Unlike the level instances, they create a Blueprint that sits next to the level instance file. What's actually going on is we've gone through more or less the same process as the level instances, but instead it's going to take the actors that sit inside of it and pull out all the static meshes, turning them into instanced static meshes. The Blueprint with the instanced meshes is then fed back into the level.

The reason why these are useful is that you can go back into that instanced level whenever you want to non-destructively edit all the actors in there. On edit, it then updates the packed Blueprint via a script trigger. Be careful with these because the bounds actually affect the streaming as it's one single actor, so don't use it for very large setups, or any actors with script or VFX attached (they will be stripped out). They are very useful for dense setups of geometry, especially if you're using it many times over the world.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/packed_level_actor.png" alt="An image of a packed level actor being edited" width="60%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/packed_level_actor_explanation.png" alt="A diagram demonstrating packed level actor data ownership" width="30%"/>
</div>
*The above diagram illustrates the data ownership of packed level actors during editor time*

### Runtime Cell Transformers

Moving on to the tools, we have runtime cell transformers, which provide a way to apply non-destructive transforms on cells as we go through streaming generation. The basic example provided by Epic is the transformer ISM which runs through and look at each of the actors within a cell that is having streaming generation applied to it, working out which ones it can turn into instanced static meshes. The beauty of these is that as soon as you return to your editor, none of these transformations are actually applied. You do not need to manually kick it off as it does this on-the-fly for PIE sessions or during cook time for builds.

![Configuration for a runtime cell transformer](/blog/assets/img/streaming-and-serialisation/runtime_cell_transformers.png)

### World Partition Builders

If you want to go for a bit of a heavier-weight solution, we have the World Partition builders, which are commandlets that can be run from the build menu and they will allow you to do whatever you want to read or modify the world. Keep in mind that any changes are actually applied back to the editor world if you do make any modifications during its run. The HLOD builder is actually one of these, functioning similarly to how you would build navigation; you just hit the build menu button, and it runs the script.
The nice part about these is that they are World Partition aware, so you can do work on a per-streaming level basis as it goes through the map and it won't consume massive amounts of memory to keep the whole world loaded.

![The Unreal editor build menu](/blog/assets/img/streaming-and-serialisation/world_partition_builders.png)

### Smart Objects

Smart Objects in Unreal are not actually part of World Partition, but I thought it was interesting to mention them because they have a great feature when working in World Partition levels. They are a part of the AI system in the engine and are components that define slots with associated definitions that agents can claim and receive arbitrary data from or even be controlled by. In a World Partition level, if you query the smart object subsystem, you can receive information about unloaded slots! This is incredibly useful, and you can hijack this behaviour for all sorts of things where you might need information on unloaded actors.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/smart_objects.tiff" alt="An image of a bench marked up as a smart object" width="45%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/smart_objects_explanation.png" alt="A diagram explaining smart objects" width="54%"/>
</div>

## Streaming Systems for Game State Management

Moving on to the systems that we actually used in building out our open world, we should set a baseline of what features we might want to incorporate. If we're to look at a "typical" open world with a whole bunch of open worldy type features here are some of the features I might expect of a "John Open World":
- Non-linear progression
- Main quest-line with lasting world effects
- Side quests with player ability to drop-in/drop-out
- Interactive map with point of interest markers
- Party system for companion NPCs
- Scheduled world changes
- Time-of-day mechanics

In fact, these are all features that we wanted to support for our game that we had to cater to.

![An image of an open world game](/blog/assets/img/streaming-and-serialisation/john_openworld.tiff)

### Evaluating Gameplay Requirements

Going into production, we needed to figure out what our gameplay requirements were, and what features of World Partition we could we leverage to make it happen. Thinking about the dimensionality of World Partition features we mentioned before, we have the cells, the grids, the data layers, and HLODs that we can consider as part of this process.

I put together a compatibility table between different systems that we wanted to support with regard to the usage of data layers, outlining what was going to be usable with and what and where we can get the most bang for buck. As you can see in the table below, lighting works with everything, so that was fine to be handled via data layers. The main takeaway from this exercise for me was that either interiors and locality loading or quests and scheduling could leverage data layers without interfering with each other's state. Given the ease of use and flexibility in allowing designers to use data layers to mark up quests and scheduling, it was decided that would be how data layers are used along with lighting configuration.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/datalayer_feature_compatibility_matrix.png" alt="A table describing the data layer compatability matrix" width="65%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/worldpartition_feature_combinatorics.png" alt="A diagram illustrating the dimensionality of World Partition features" width="30%"/>
</div>
*The above table explains feature compatibility with regard to control via data layers*

### Grids As Interiors, Exteriors, & Performance Settings

The next decision made was using grids for interiors, exteriors and performance settings. To support this, we added an extension to World Partition with the multi-streaming source component which allowed us to have multiple sources from the single location so that we could manage more configuration and more potential setups for the interiors and exterior handling.

I mentioned earlier about having lots of grids or lots of data layers and expanding the amount of complexity in the world being a cost. It turns out using it for interiors was fine, and having tons of interiors is okay because it's all in the same local space so you're only adding that dimension in a vertical manner. As mentioned, it frees up data layers to be used for all sorts of other world control systems.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/grid_interiors.png" alt="An image showing multiple world partition grids" width="65%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/grid_interiors_test.png" alt="An image showing a test for interior and exterior grids" width="30%"/>
</div>
*The above images show the usage of smaller interior, to larger exterior grids for the open world*

### Data Layers As Schedules, Quests, & World States

Data layers were used for schedules, quests and world states. The OR behaviour made these reasonably compatible and in general, data layers are a very powerful tool to provide designers with to be able to section off bits off content that are relevant to a particular quest or world state.

The extension we added to this was the "data layer group" concept which allowed us to provide a hierarchical specification of inherited groups. You could, for example provide an ID that you can reference for "Tuesday Morning", which would be a macro for the data layers of "Tuesday", "Morning", "Tuesday Morning", "Weekday", and "Daytime" without having to save all those states explicitly. This prevented state corruption errors and was a handy way to talk about schedules for the designers. The downside to this is you can't specify a negative state if you're using data layers in this way (due to the OR condition default).

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/datalayer_schedule_instances.png" alt="An example of the hierarchical setup for a data layer group" width="50%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/datalayer_schedule_data.png" alt="A diagram explaining the data structure of a data layer group" width="30%"/>
    <br><br>
    <img src="/blog/assets/img/streaming-and-serialisation/datalayer_schedule_config.png" alt="Markup for schedule data layer groups in editor" width="100%"/>
</div>
*The above images show the markup and data structure for schedules and configuration*

### World Partition Spawners

Another key system we added, we called World Partition spawners. It's just an actor that spawns another actor, but in doing so it give us the ability to have some more configuration options that we can place on each of these that are specific to our game. Partly this was to help alleviate the issue I described earlier where an object was tied to its owning streaming level and could spawn multiple copies if renamed and re-activated, but it also gave us the ability to do more complex queries and rules for spawning beyond data layers per-spawner. We could mark the spawners up with world references and instance data to fill the spawning actor before it began play.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/world_partition_spawners_examples.png" alt="World Partition spawners displaying previews" width="65%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/world_partition_spawners_details.png" alt="World Partition spawner details configuration" width="30%"/>
</div>
*The above images show the World Partition spawners displaying previews for each actor they spawn along with some of the details configurable via their spawn conditions*

We also added an alternative way to configure the world partition spawners, by having an editor-only configuration actor that we could serialise to and then
re-hydrate the state from on the way back out using the actor's property serialisation. This was far more convenient for exposing details, but meant that properties that we did not expect to be exposed on a per-instance basis were editable and had to be modified with care.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/world_partition_spawners_custom.png" alt="Demonstration of World Partition spawner direct actor-configuration option" width="100%"/>
</div>
*The above image shows the editor-only configuration actor version of the spawners in action*

### Open & Closed Schedules

To help manage game state, we built a schedule management system, which had this idea of open and closed schedules in the game. This mapped roughly to the ideas of having free-roam quests, side quests and main quests. The way this worked is you had additive schedules, which are self explanatory, standard schedules, which keep all the additives active in the background, and then solo schedules, which mask additives out.

Given a standard schedule of "Monday morning" we could add any number of side quests without issues - doesn't matter, it's Monday morning with a bunch of side quests. We could remove one. We could even go to "Monday afternoon" and it keeps all previously active side quests active. Then we can even go to adding a world state, noting that world states are specifically tagged as persistent, which is important when we're going to a solo schedule (where we don't want to mask out world states, but hide everything else). A good example of this would be if a factory gets blown-up at some point in your game, and we want to make sure that's still represented somewhere and we have that information in the world (the blown-up factory). On top of all this we finally added the concept of temporary additive schedules. Our designers found this useful to be able to break up their solo quests into stages and they could add or remove content from the world using those same tools without affecting the schedules outside of the quest. So if you went back to the standard schedule, your original additives would be preserved and they would be back in the wild, i.e. we're back to "Monday afternoon".

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/custom_tooling_quest_controller.png" alt="Quest controller custom tool panel" width="50%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/schedules.gif" alt="An animation demonstrating the schedule system" width="40%"/>
</div>
*The above animation demonstrates how the schedule system could manage world state and additive schedules on top of defined base states*

### Custom Markup & Tooling Workflows

We added a number of tools to aide in building out the open world for the content teams to work with and to debug those content issues on the code side. We had the runtime streaming grid actor colouration view, which applied a colouration on each actor in the world based on the runtime grid it was part of. As we were utilising separate grids to manage building interior and exterior spaces, it helped identify actors tagged to the incorrect grid. Every so often I would fly through the world and just notice at a glance any very obvious markup issues for objects that are not in the right interior/exterior grids.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/custom_tooling_grid_colouration.png" alt="Runtime streaming grid actor colouration" width="100%"/>
</div>
*The above image demonstrates the runtime streaming grid actor colouration, where actors tagged to interior spaces are coloured in green, notice the one interior object highlighted in pink to indicate exterior grid ownership (possibly an error)*

We also had character appointment spawners which are sort of like the World Partition spawners just a little bit smarter about how the schedules worked to make sure that characters were showing up in the right place with the right dialogue and so on. Lighting previews utils in the editor were added so that you could visualise what that quest is going to look like as you clicked through all your quests, side quests and world state. Most importantly we added this fun preview tool, the schedule controller, which allowed you to jump through all the schedules and turn on and off all the layers in the outliner. You can even click on the actors and get a sense of what their schedule is via the lit up controls and mess with the world states and additive layers to preview the effect of multiple schedules colliding in-game.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/custom_tooling_schedule_picker.gif" alt="The schedule controller tool in action as a gif" width="100%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/custom_tooling_schedule_picker.png" alt="The schedule controller tool in action" width="100%"/>
</div>
*The above images demonstrate the schedule controller tool for managing and previewing world states in action*

### The Level Streaming Watch

Another tool that we added that was massively useful across development was the level streaming watch. It's a `UObject` that wraps  a check to ask if we've finished streaming, and you can ask for whether you finished streaming on the World Partition system as a whole for all streaming sources, or you can ask specifically for a particular streaming source. There's really nothing to it, but it's incredibly handy for when you're doing world startup and you want to know whether you're good to go or you're doing teleportations, interior exterior transitions or you've got airlocks between different segments and you need to make sure the your character is not going to fall off the edge into nothingness before releasing them into the next space.

### Designing a Marker System

If we were to think about a theoretical marker system, we could try and apply the World Partition features as well as some of the concepts we've just seen to make it work.

#### The Naive Solution

If we had a whole bunch of actors in the world and we tag them up with marker components and we want to know where they are, we could have them all persistently loaded in the world at all times. It works. Definitely not good, but it technically works.

#### The Data Layers Solution

Being a little smarter about it, we could try and use data layers. Generating another actor that sits with each of these actors that is the marker moving around with them in editor and then just as we load the world, we load this data layer, cache off all the positions and then turn off that data layer never to be seen again. The nice part about this approach is that as you move things around, you immediately get feedback in PIE. You don't need to do any other baking. It will always just work as-is. It is a little fiddly though, moving the marker actors alongside their owners everywhere, and it does increase your actor count dramatically.

#### The Runtime Cell Transformer Solution

If we wanted to go a little smarter than even that, we could try and use runtime cell transformers maybe. The main issue with using the runtime transformers for caching is that in PIE, streaming generation is only done around the player itself, so you're only going to be caching things that are nearby as you move around the world and you're not going to get the far off markers in the cache until you cook.

#### The World Partition Builder Solution

If we were to use the World Partition builders, we could run through each of the cells caching off all of the markers somewhere. For us, it was a subsystem. We could have that data available to us by the time we hit runtime. The only issue with this is that you are going to need to re-bake all your markers every so often. It's like the nav-mesh, as I said. AND IT TURN OUT that's actually what smart objects do.

If you're designing something similar with cached off data, I'd have a read through it because there's some fun stuff they're doing in there to make that process a little bit less painful. In general, that kind of approach does work. However, we can even be smarter with this and have the markers update the cache whenever they're live in memory.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/marker_system.gif" alt="An animation demonstrating the theoretical marker systems described" width="60%"/>
</div>
*The above animation demonstrates the transformations in order of the steps described above in designing the marker system*

#### Handling Cross-Grid Navigation

If we also want to know how the markers would be able to differentiate and navigate between interiors and exteriors, we could have all of our markers marked up to the grid they're associated with, then use a virtual grid mapping (ID to ID). With this in place, we can now expose a kind of delegate marker on entries and exits that exist to guide us between the different grids, at which point it's pretty trivial to work out how we get from one to the other.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/cross_grid_navigation.png" alt="A diagram demonstrating the proposed method of handling cross-grid navigation" width="70%"/>
</div>
*The above diagram illustrates the proposed structure of a marker system handling cross-grid navigation via delegate markers*

## Serialisation Systems for Game State Persistence

#### Condensing World & Streaming State Representation

We found that it was ideal to be condensing your world state and streaming representation in order to operate on discrete states that encompass a whole bunch of sub-states that are compatible, avoiding the collision of incompatible states. We also needed to design the actor state lifetimes to support reload scenarios in the case that new state was pushed to them as effective world state was invalidated.

Some states in the game will be specific to some actors in the world, we encouraged tagging these up so that we could run through the save file later and ignore them in certain scenarios. Saving them off to some readable and modifiable representation is seriously useful for ignoring actors that don't need to be considered under invalid scenarios. As a benefit you can, 1) debug live quest states easily; and 2) fabricate scenarios in the case you need to test something specific. You can do this in a text-based format, or you can do this via editor debug menu, it doesn't really matter as long as you have that kind of control available to you.

![An image showing the airlock of checkpoint/respawn setups](/blog/assets/img/streaming-and-serialisation/condensing_state_representation.png)

#### Capturing Live State & Save Game Concerns

With the world state representation condensed in this way, the next issue to combat would be in capturing the the live states in the game. The best way to manage this is to be building functionality for the game such that the actors derive their own state based on the world state by inference. For example, if we consider a door that can be open or closed based on game state, instead of having the door own an open/closed state, have the door open when under a certain set of conditions (such as quest progress). That way you know when this quest is active, that door is open and don't need to investigate what may have actually flipped it back off unexpectedly. Managing actor state this way avoids abusing data layers where you have maybe a door streaming in that's always open on a data layer. Don't do that.

Building out the game this way makes taking a snapshot at any time relatively safe, assuming that all your triggers and state within
a particular stretch of the game are serialised. The only thing you would need to do is to make sure that the save points and the state changes are clear and controlled, such as making sure you're not in the middle of a teleport while you're saving the game (which may lead to state corruption).

I'd class the managing of open world state conflicts as a pretty difficult problem, and I didn't find a good, automated way to deal with this issue. The main way we found to combat this is to just to be very communicative across the team on the state of quest and functionality development. Have up-to-date documentation about on what quests are happening where as well as what effects they possibly have to avoid any overlaps or conflicts.

![An image showing a number of doors](/blog/assets/img/streaming-and-serialisation/live_state.png)

#### Intermediate State Caching

I said this a number of times during development, but *actors just kind of ruin everything*. The traditional way of working with them is that you can just modify their state and maybe you save that off somewhere if you want. Under World Partition, they're being streamed in and out of memory all the time and as I said, they don't retain information by default, so you're going to have to
come up with a solution for yourself.

What we came up with was the intermediate state caching approach, where we had a serialisable actor state component that we could put on an actor. Whenever we went into a save scenario or some property was changing on an actor, we were able to run through it's properties, leveraging the save game flag to find anything requiring save, to add it to the serialised properties and push that to a centralised cache somewhere. 

The actors should be built such that if the cache receives updates, then the actor can reconfigure itself as that happens. The nice part of this being that you can do unloaded lookups and you can even do unloaded changes to actors. Let's say you had that
door with an open/closed state, you could then make the door open from the other side of the world, without having quest state available. To support this, special handling was needed with the World Partition spawners, where the spawners use the ID of the actor they spawn, but they delegate back to the object that they're spawning if they are already spawned. This can be handled in batch so you can just look for when the engine's streaming a level in or out, and just hook into those actor spawning events.

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/intermediate_state_caching_diagram.png" alt="A diagram demonstrating the serialisable actor cache" width="25%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/intermediate_state_caching_code.png" alt="A screenshot of an actor's source with a SaveGame flag set to a property" width="50%"/>
    <img src="/blog/assets/img/streaming-and-serialisation/intermediate_state_caching_details.png" alt="A screenshot of an actor's Blueprint with a SaveGame flag set to a property" width="22%"/>
</div>
*The above diagram explains the relationship of actors with persistence components to the serialisable actor cache*

#### Level Streaming Persistence Plugin

So it turns out Epic has done exactly the above as a plugin with the [Level Streaming Persistence plugin](https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/LevelStreamingPersistence). The good news for us is that it was very similar to
what we ended up doing. It's a little bit clunkier and is and still experimental as of 5.6., so I'm sure it's going to get better.

The main issue I found when I was working with it, is that you need to add a full path to your actor with the path to the property that you wanted to save inside of the engine `.ini` file for it and restart your editor each time. Not all that convenient. The other thing we supported in our version of persistence was replacing the actor destroyed state, which this does not currently support, but it does provide the ability to mark properties as public, so you can do unloaded modification of properties in the actor.

If you are needing to do something like this and you're not wanting to use this plugin, I do recommend still reading it. There's a lot of good information in there and you can just steal a lot of useful strategies directly from Epic.

![The Level Streaming Persistence Plugin](/blog/assets/img/streaming-and-serialisation/level_streaming_persistence_plugin.png)

## Summary

To summarise the broader points of the talk and what I want to impart on anyone planning on working with World Partition (or systems like it) going forward:
- World partition is a suite of many tools, and keeping in mind of all the tools that are available to you is key to making informed decisions on usage.
- Be aware of the dimensionality that you have available and evaluate how you're going to use that space ahead of time; don't just start chucking data layers on actors or tagging them to grids without an understanding how how the system us going to work in the long term.
- Limit the possibility space of game state. Managing the state of an open world can be kind of complex, so do yourself a favour and create assumptions, then stick to those assumptions. Your QA team will thank you and you will thank you later on.
- Approach all systems and features with a plan for persistence early in development, evaluating the effect of streaming on any functionality that you introduce before you introduce it. Hopefully this means that you won't have to realise it in real time!

<div align="center">
    <img src="/blog/assets/img/streaming-and-serialisation/summary.png" alt="An image of the World Partition Valley of the Ancients demo overlayed with the maths thinking meme" width="100%"/>
</div>
