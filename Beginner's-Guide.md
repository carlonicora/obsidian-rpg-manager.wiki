# RPG-Manager Beginner's Guide

## A Tome of the Reader Appears

### About this Guide
Welcome to the RPG Manager Getting Started Guide for Beginners. Do not let the beginner language for you, this guide is for new users of the plugin as much as it is for those who have been using it since day one. This is guide to read up on not only see how to adjust a campaign you have created, but to see how to use a new feature that is added to the plugin.

We will be using the setting, situation, and characters of the *Lord of the Rings: The Fellowship of the Ring* (Peter Jackson's Film Version) as our main example in this guide. If we're lucky, we may make it into *The Two Towers*. :) When possible, we will throw in other analogies, humor, or situations, to better explain a concept and how it may tie into your unique campaign.

If you wish to have a copy of the Lord of the Rings Vault, you can find it at the **[Obsidian-RPG-Manager-LOTR-Vault](https://github.com/sigrunixia/Obsidian-RPG-Manager-LOTR-Vault)** repository.

#### The Sorting Tree

First, let's sort you into one of four groups so you can know what to skip and what to pay close attention to in the guide.

> ![Enchon-Intro](https://user-images.githubusercontent.com/68425372/203872427-ffecf720-3591-4e7f-9868-75be2ef05638.png)
>
> Oh you may not think I am pretty…. Err, wrong Universe. Ahem  
> A-lalla-lalla What can the Ents do for you? Little Readers

**R1**: I am **Brand New** and I **Do Not Need** To Import Data!  
**Ent**: Ta-runa. You are Little Orc. No? Oh. You are **#Seed** 🌱.

**R2**: I **Need To Import** an **In-Progress Campaign**!  
**Ent**: You are **#Tree** 🌲.

**R3**: I **Need To Import** a **Completed Campaign** (and perhaps **In-Progress** too…)  
**Ent**: ***The Ent is very certain this one is an Orc disguised as a Reader.***

> *"Not even three minutes in and you are already disturbing the peace." The voice of the librarian drones from above. "Roll for deception check." A pair of dice materialize in R3's hands.*

**R3**: Do I just…?

>*"Throw them anywhere. I haven't all day."*
>
> ***DC 15*** **Deception Check** : 1d20+2 -> 15+2 -> **17**  
>
>*The dice disappear.*

**Ent**: Hmmm…You are **#Herb** 🌿.  
**R3**: *`Cool. I totally fooled that tree. Toasty campfire tonight.`*

**R4**: I'm Just **Here To Browse**.  
**Ent**: HARUMPH! I knew you were "Little Orcs." You are **#Cactus** 🌵.

> The Ent disappears with a pop.

**R3**: "Thanks a lot, Cactmulch. There goes my campfire…"

#### What You Will Learn

This guide will teach you step-by-step how to do the following:

1. How to create a new Campaign from Start to Ready-to-Play
2. How to create a Campaign that is already **In-Progress**
3. How to create a Campaign that was **Completed** prior
4. How to create **Player-Characters**, **Non-Player Characters**, **Factions**, and other world-filling fun
5. How to show the **Relationships** between all of the above
6. How to edit all of the above
7. Other useful tools and quality of life knick-knacks to get your storytelling on


#### Important Callouts

Due to this guide addressing three use cases (No Import, In-Progress, Completed), you will notice some pages contain a small blurb or callout that looks like the following:

>🌲 **Tree**: Do not proceed to the next step yet. Go back, and repeat steps 1 through 2 for each location you want to add. When completed, you may move onto the next step.
>
> 🌱 **Seed**: We suggest skipping this section for now and coming back when you are ready to add more things.

Please read these carefully as they were added to save you time, maximize your understanding, and get you playing faster.

### RPG-Manager Settings

>![Moshing-Twix](https://user-images.githubusercontent.com/68425372/203873158-aac8d93a-ba73-468e-a109-a4ec7b86af03.jpg)
> 
> *You all arrive with a squelch as your party drops into an active heavy-metal concert. The nearby moshing milmultinupedes cease briefly to look at you with their numerous eyes.*
>
>"**Zignalgyx Twiiiiiiiiiiiizzzz!!!!!!!!!**"
>
> *At the chittering scream, the moshing resumes with fervor.*

At this point in time in this guide, we are only going to adjust one thing in the RPG Manager (RPGM) settings: where the plugin looks for images for when we add images to our campaign.

#### Access the Settings

Open **Obsidian Settings**.

Scroll down using the scrollbar to the right.

Click on RPG Manager.

![Image-Folder-Unselected](https://user-images.githubusercontent.com/68425372/203873408-ce34752b-8c4d-4051-b819-5b8d32e516a1.png)

If you completed a fresh install, this is usually what your settings screen will look like. You are now ready to begin customizing your settings. 

> For the Beginner's Guide, the only mandatory setting is Selecting your Images Folder.

#### Setting your Images Folder.

What you will need to do is select the Images Folder dropdown, and select which folder you want the plugin to key images for.

![Image-Folder-Selected](https://user-images.githubusercontent.com/68425372/203873616-21336116-d9fa-421b-830b-b7f13b717d28.png)

The plugin will perform a recursive search on the subfolders, which means it will search subsubfolders, subsubsubfolders, and so on until there are no files and folders left to search.

Once the image folder has been selected, it has been saved in the settings, and you may safely exit the settings and return to the vault.

> "*Ah. So that is what happened to the last ones who read this tome. Come along now.*"
>
> The drop of a bucket of popcorn, and the party disappears from the moshing milmultinupedes.

### The Brief Introduction to Terminology

> The party returns to a library not unlike the one they came from. Before them, a book lays open. A nearby mirror shimmers, and becomes a doorway to the prior section.

RPG Manager uses a **Hierarchy** to separate and organize the details of a campaign plot. This organization system takes familiar features from theatre, film, and writing, and divides it up into digestible parts. 

The structure is fixed and cannot be customized.

#### The Hierarchy

> **Campaign** > **Adventures** > **Acts** > **Scenes**

A **Campaign** is an overarching plot which does not involve the player characters directly.

> There can be only one Campaign per Campaign. There can be many Campaigns per vault.

An **Adventure** is self-contained story arcs that intersect the campaign's main plot.

>There can be multiple adventures in a campaign. You might equate them to a season in a television show.

An **Act** is a further branching of an adventure and provides a more organized way to manage the adventure's arc. Apart form being a logical branch of an adventure, an act has its own plot that supports the campaign's overarching plot.

> There can be multiple acts in an adventure. These would be the episodes in the season of the television show.

A **Scene** is the smallest element in the plotting phase, and identifies a moment in a game in which the player characters are required to do something. Consider, for example, a combat, or meeting a non-player character, or climbing a wall to reach something they need: these are all examples of scenes.

> There can be multiple scenes in an act. These would be equivalent to long moments of dialogue or action between transitions or commercial breaks in an episode of a television show.

A **Session** is the in-real-life game session you and your players will play. It technically is not a part of the hierarchy of plotting, but is used to help connect external game notes to in character, in-game events. It also acts as a container for grouping what Scenes happen in a session.

### The Elements

Where the **Hierarchy** and Sessions contain the plotting organization structure and overall story, the **Elements** contain the individuals, places, occasions, and other Worldbuilding items that help the campaign come to life.

A **Character** is a **Player Character** or Non-Player Character, but it most commonly refers to the Player Character. A Player Character is the character of a **Player** and sometimes a **Game Master**. 

A **Non-Player Character** is an **NPC** and is usually controlled by the **Game Master** (GM).

A **Game Master** is the storyteller of the game and is sometimes referred to as the **Dungeon Master** (DM).

A **Faction** is a group of Player Characters and/or Non-Player Characters.

A **Location** is a place where storytelling elements of the game happen or are referenced. 

A **Subplot** is a storyline which runs inside the main campaign, with a specific objective that may or may not be directly related to the overall plot of the campaign.

A **Clue** is an joining Element which is meant to signify two seemingly unrelated Elements are tied to one another.

An **Event** is a period of time that records something that happened or will happen during the course of the Campaign.

A piece of **Music**  is an Element that sets the tone for a specific moment in a campaign, usually a scene.

## Turn the Page

> *The librarian head appears from the runes inscribed on the door before them. With a gnarled, luminescent sucker, it points towards a rainbow door behind them.*
>
> **Tree**: "That was not there-"
>
>"*Of course it was not. This is your final chance to leave. Forward or backwards. It matters not to me.*" *He's gone into the wall of symbols without so much as a backwards glance.*
>
> Each page will include forwards and backwards navigation from here on, but our dear Zaden does not know that. Now, Readers of our Tome, when you are ready to create your campaign, proceed to the next section**.