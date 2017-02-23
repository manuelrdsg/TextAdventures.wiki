#Dev Diary - 27th October, 2016

***

First of all, let us introduce ourselves. As you could read on the home page of the wiki we are an small group of Students from UCA (Universidad de Cádiz) who are doing this modest game as a project for a subject called DSS(Software System's Design).

###What we want to do?

Well... That's a good question, our main idea is to do a text adventure strongly inspired by Zork and other text adventures. The main idea is that you, as the player, have to travel a maze and fight a monster in each room util you find the exit of it. 

###What we have done until now?

We have some kind of sketch of a class diagram with the clasess of the game, functionality, methods and class variables of each one.

###What we will do to the next update?

We will port that sketch to formal UML and on that process we will partially correct the desing of the classes. And also we will add a few more requirements as soon as we delimit some game design aspects.


To conclude, **remember that this is a development diary, don't take everything that is write here as a fact. We would change the most things written here.** See you on the next update!

#Dev Diary - 9th November, 2016

***

Hello world! It's been a week since the last (and the first) update. Well,in design terms this week has been decisive, because we realised of how important the main loop of the game is. To shed some light on the topic, the structure of the main loop is the following:

1. Seek for player position on the map
2. Obtain room information
3. Show options
4. Read player input
5. Process action
6. If(PlayerDead)-> GAME OVER
   else Go to **1**

##What have we done?

In addition to the aforementioned, we have thought about design principles, and we realised that our design do not accomplish **SRP** (Single Responsability Principle) principle. *What does it means?* Well... The "Game" class had more than an unique responsability so we have refactored the class structucture and we have changed a few names, added some classes and changed responsabilities and methods. Take a look of it **[here](https://github.com/manuelrdsg/TextAdventures/wiki/Classes)**. Changing that we realised of we accomplished the other principles, **ISP**(Interface Segregation Principle), **OCP**(Open-Closed Principle), **LSP**(Liskov Substitution Principle), **DIP**(Dependenci Inversion Principle).

1. **ISP**: We accomplished ISP, because of interfaces like **OutputHandler**, client could use any of it children classes either-or.
2. **OCP**: We accomplished OCP, because of classes like **Action** are opened to extensions but closed to modifications
3. **LSP**: We accomplished LSP

Also, focusing on design we have added a new page to the wiki with Uses Cases and its description. You could take a look of it **[here](https://github.com/manuelrdsg/TextAdventures/wiki/Uses-Cases)**.

In addition to changing the design we thought about adding a main menu with several functions. (New Game, Continue Game and Exit). For more information, take a look to the use cases page and requirements page.

To conclude, **remember that this is a development diary, don't take everything that is write here as a fact. We would change the most things written here.** See you on the next update!

#Dev Diary - 1st December, 2016
***

Hey! Welcome to the third update! I'm almost getting used to do this posts. It's been a few weeks since the last update and a lot of things change in this time. Now we are focused on the construction of the system or in other words the **implementation**.

##What have we done?

Well, first of all and the most important thing is to check the classes diagram **[here](https://github.com/manuelrdsg/TextAdventures/wiki/UML)**. The classes diagram have changed a lot since the last update.

At this moment, the packages **es.uca.output**, **es.uca.player**, **es.uca.item** are implemented. We will implement the rest of the package for the next update, anyway we will talk about that later.

We add another type of item **ArmorItem** that will reflect the armor that the player could have. This armors items will be pickable on the rooms.

We **update** the pictures and descriptions od every class in the wiki page. Go check it **[here](https://github.com/manuelrdsg/TextAdventures/wiki/Classes)**.

Also, now, you could **load any map** that you want from an XML file! Imagine that you are boored of the default maps, now, you could create your own map an load it from an XML file.

##What we will do for the next updates?

Well, currently we are working in mocking the classes, to make **unitary tests**. And also in some **DB system** to store the game(Map).

As aforementioned, we will implement the remaining packages for the next updates.

As every week we are still developing the **GUI** for console output, this will not be available until almost the last update. :(

Also, we are working on a **turn-based BattleSystem** with diferent types of behaviours for enemies.


To conclude, **remember that this is a development diary, don't take everything that is write here as a fact. We would change the most things written here.** See you on the next update!


# Dev Diary - 18th December, 2016 - The Pattern Update
***

Ahoy! I'ts been almost three weeks, I'm almost getting used to do one update every three weeks! Like the other times a lot of things have changed during this time, but we will talk about that later. This is the first update with name because is the first "playable" version of the game. Currently is a console game, whitout any GUI or even buttons, all the actions are readed by the comand line. We are going to change that for the nexts updates. Having said that let's go to have some action!

##What have we done? (Spoiler: design patterns)

####Patterns

Yes, if you havent noticed before we add some design patterns to our design and code. Usign this patterns we could have better organization in our code. **Wich patterns have we add?** Well... one of each category. Let me extend that, there are three categories of design patterns, all of them were proposed by Enrich Gamma one of the thinking heads behind this.

- Structural Partterns: those who simplify the relations between classes. In this category we add one **Decorator**

	- Why? We added differnt types of potions (recoveryItems), the Decorator will help us soon when we implement the posibility of combine them to generate better potions. This is the UML associated to this pattern in our diagram:


![](https://github.com/manuelrdsg/TextAdventures/blob/master/pics/Decorator.png)

- Creational Patterns: those who deal with the creation of the objects. In this category we add one **factory method**

	- Why? Well, we added diferents behaviours for enemies and we wanted that each enemy was created with a random behavior. So we added three diferent "factory methods" (one per behaviour) and we call one them randomly when an *Enemy* is instanciated. This is the UML associated to this pattern in our diagram:

	![](https://github.com/manuelrdsg/TextAdventures/blob/master/pics/FactoryMethod.png)


- Behavioural patterns: those who deal with the comunication of the objects. In this category we add some **Strategies**

	- Why? As aforementioned we added diferent behaviours for enemies, **Strategy** let us select the enemy behaviour on running time. So that's why we added it. This is the UML associated to this pattern in our diagram:

	![](https://github.com/manuelrdsg/TextAdventures/blob/master/pics/Strategy.png)


####Other changes

- Fixed battle system, the enemies attacks will no longuer heal you.
- Fixed enemy healing on battle
- Added diferents behaviours for enemies:
	- **Agressive**: Aways attack.
	- **Healer**: Always heal himself. (Be careful with them!)
	- **Random**: Attacks or heals himself randomly.
- Added some colours to ConsoleOutput.
- Added a boss room: It's the toughest enemy in the game, you have to beat him to win the game, so prepare yourself!
- Fixed map loading from XML.
- Fixed XML file: Enemies will now have a weapon.
- Added "Run Away" option to battle menu: this option let you run away battle.
- Life and name of the enemy is now visible on battle.
- Life and name of the player is now visible on battle.
- Armor now have duration. Once you broke it you will have to throw it away(Not implemented yet).
- Added one test class that let's you try the game.
- Added different kinds of potions: SimplePotion(Tradicionl Potion or RecoveryItem), SuperPotion, HyperPotion

##What we will do?

I have talk about that in other updates, but with the next update we want to add an interface(Probably using **Swing**), related with that is the addition of buttons and event programming to deal with them. Also it's time to do some test so we will add unit tests to our program (Probably with **JUnit**). We have planned to move the data to some database (Probably **mySQL**)(and probably using **Hibernate**), because save the data in an XML is not the best way to do it ;). **Aspects** and **contracts** are also future projects.


So that was our four update, as you can see is plenty of changes. To conclude, as always, **remember that this is a development diary, don't take everything that is write here as a fact. We would change the most things written here.** See you on the next update!

# Dev Diary - 30th January , 2017 - The Pattern Update Returns
***

Hey! It's been around a month since the last update, hope you all have a good christmas! This is the last update we will do in a while so it is fully charged of changes. The game is still playable like in the last update. We have some good and bad news, but we will talk about that later. This update is called "The pattern update" for good reasons, like the last update we have also added one new pattern that bring one new functionality.

###What have we done?

####Pattern

We added a new Behavioural Pattern, as we said these patterns are those who deal with the communication of the objects.

The pattern we have added is one **Template Method**, that allow us to add a *ColorBlind mode* to do the game more accesible for those who are colorblinded 

- Why? The screen presentations algorithm follows an specific order (first player info, next room info...) **Template Method** allows us to change the specific implementation of any of these algorithms without changing that execution order. 

![](https://github.com/manuelrdsg/TextAdventures/blob/master/pics/TemplateMethod.png)


####Other Changes


- Fixed battle system, now the battles are a little bit more fair
- Added one new xml example map
- The combination system now works! :) You could combine one or more potions of your inventory to make HyperPotions or Superpotions. (This was implemented wih the Decorator on the last update)
- Added ColorBlind mode.
- Changed colours on console output
- Fixed Boss room.

####What we will do?

On the last update we said that we want to move the game to Swing. And add an interface. We are thinking on moving the game to libGDX that is a free software multimedia java framework that could allow us to launch an android, web and desktop version of TextAdventures.

So that was our five and last update on a while, as you can see is plenty of changes. To conclude, as always, **remember that this is a development diary, don't take everything that is write here as a fact. We would change the most things written here.** See you on the next update!